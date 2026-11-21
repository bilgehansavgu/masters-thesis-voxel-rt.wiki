# Measuring

This page explains how the thesis gets numbers that it can trust: how we know the tracers are correct, how we time them, and how we count the work of each ray.

Thesis chapter: evaluation (method).

**On this page:** [Correctness checks](#correctness-checks) · [Timestamp query](#timestamp-query) · [Benchmark protocol](#benchmark-protocol) · [Benchmark runner](#benchmark-runner) · [Work counters](#work-counters) · [Ray inspector](#ray-inspector) · [Decisions](#decisions)

## Correctness checks

A speed comparison has no value if one tracer gives wrong answers. These checks run with `ctest` and live in [`tests/`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/tree/main/Renderer/tests).

**Tests:**

- **Agreement test** (`all tracers agree on the box field`): the same 307,200 rays from five camera positions go through every tracer that finds hits. The [hits](Ray-Tracing-Basics#hit) must match: both miss, or both hit at the same distance within a relative tolerance of 1e-4 and on the same face. At most 1 ray in 10,000 may differ (a ray that grazes an edge can round differently), and at most 1 in 1,000 may hit a different primitive at the same distance (two touching surfaces: both answers are correct). The rule is written once, in [`HitComparison.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/core/include/thesis/core/HitComparison.h), and the fixed-view comparison of the window uses it too. Code: [`TestAgreement.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestAgreement.cpp).
- **Known-answer test** (`tracers return hand-computed hits`): nine rays whose answers were computed by hand, including rays along an axis and rays limited by `tMin` or `tMax`. This finds bugs that all tracers share, because they all use the same primitive test.
- **Layout test** (`shared structs have the same layout in C++ and in every shader`): Ray, Hit, RayWork, RayLogEntry, Aabb, the BVH node and the two structs of the brick buffers exist in C++ and in Slang. The shader compiler reports the offset of each field; the test compares them with C++ `offsetof`. Code: [`TestShaderLayouts.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestShaderLayouts.cpp).
- **Binding range test**: the scene rejects primitive data outside bindings 9 to 15.
- **Core tests**: median, registry, box field, camera. Code: [`TestCore.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestCore.cpp).
- **Voxelizer tests**: a flat square gives one layer of voxels. A flood fill around a voxelized sphere does not reach its inside, so the surface has no holes. The voxels do not depend on the brick size. Regrouping into another brick size keeps every voxel and its normal. The voxel file returns the model that was saved. Code: [`TestVoxel.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestVoxel.cpp). See [Voxelization](The-2012-Format#voxelization).
- **Encoding round trip**: for every encoding and several models, the decoded voxels equal the input, and two runs give the same bytes. The [min/max mipmap](The-2012-Format#minmax-mipmap) of each brick equals a count over its columns. Code: [`TestEncodings.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestEncodings.cpp). See [Encoding socket](Renderer-Architecture#encoding-socket).
- **Agreement on an encoded model**: the tracers also agree on a voxelized sphere in every encoding. This tests the search structures. It cannot test the [brick test](The-2012-Format#brick-test), because every tracer runs the same brick test. The next three tests do that.
- **Cube-by-cube test** (`tracers find the voxel that a test of every voxel cube finds`): C++ code on the CPU tests each ray against the cube of every filled voxel. Each tracer must return the same distance, brick, face and normal, for every encoding. Four models, 12,288 rays from each of four or five viewpoints. The test also compares the four encodings with each other, with the same tolerances ([decision](#decision-encodings-compared-with-a-tolerance)). Code: [`TestBrickTracing.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestBrickTracing.cpp), [`CubeByCubeTracer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/CubeByCubeTracer.cpp). See [the decision](#decision-cube-by-cube-check).
- **Known answers inside a brick** (`tracers return hand-computed hits inside a brick`): 17 rays with hand-computed answers on a brick with four voxels. They include rays along an axis, a ray that starts inside the box of the brick, rays limited by `tMin` or `tMax`, and a ray through the gap between two runs. The test runs with the primary axis along x, y and z.
- **Counting variant** (`the counting variant finds the same hits and counts the work`): the shader that fills the [work counters](#work-counters) returns the same hits as the timed shader, and its counts are possible values. An encoding with a mipmap reads mipmap cells and visits fewer cells than the same layout without one.
- **Ray log** (`the ray log of a ray agrees with its work counters and its hit`): for three rays, every tracer and every encoding, the steps in the [ray log](#ray-inspector) add up to the work counters of that ray, and the log ends with the hit of the hit list.
- **Normal decoding** (`the shader decodes every packed normal like the C++ code`): the shader decodes all 65,536 packed normals, and each result equals the result of the C++ code. Code: [`TestNormals.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestNormals.cpp).
- **Search structure tests**: the grid of the grid tracer lists each primitive in every cell that its box touches; with the hint of an encoding, in one cell. The octree gives the primitives of the grid for every cell, and stores a large, mostly empty grid in little memory. The BVH holds every primitive once, inside the boxes of its nodes. Code: [`TestSearchStructures.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestSearchStructures.cpp).
- **Window self test** (`thesis_renderer --self-test`, not part of `ctest`): uses every control of the window once (each view, each encoding, each brick size, each tracer, "Measure all", the ray inspector), then closes. Run it with `--validation`.
- **`format_check`**: fails if the code does not follow `.clang-format`.

The GPU tests run with the Vulkan validation layer on and fail on any message from it.

**Checks without a test:**

- **Shader self-check at start-up.** When a kernel is created, it compares the shader's layout report with what the C++ side provides. A missing binding, a wrong type or a wrong push-constant size stops the program with a clear message.
- **Binding slots are written once**, in [`Bindings.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shared/include/thesis/shared/Bindings.h), which both C++ and Slang include.
- **Warnings are errors** in project code.

These checks found a real bug on their first run: [The AABB layout bug](Lessons#the-aabb-layout-bug).

## Timestamp query

A timestamp query makes the GPU write its own clock value into memory when it reaches a point in the command list. The difference of two timestamps is the GPU time of the work between them.

A CPU clock would also count the time to record and submit commands, and the time the CPU waits. Timestamps count only the GPU work. All tracer times in this thesis are timestamp differences.

Code: [`GpuTimer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/gpu/GpuTimer.cpp).

## Benchmark protocol

The benchmark (`thesis_renderer.exe --benchmark`) follows a fixed method, so that numbers from different days can be compared. Code: [`Benchmark.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/Benchmark.cpp).

1. **GPU time only.** Each step is measured with timestamp queries.
2. **Warm-up until the clock and the time are stable.** An idle laptop GPU runs at about 210 MHz and needs seconds to reach about 2,520 MHz. The driver also runs a new shader slower for its first seconds ([Lessons](Lessons#the-driver-replaces-a-new-shader)). The warm-up runs for at least `--warmup` seconds (default 10), until the GPU clock is stable within 1 % for 4 readings and the median trace times of the last 3 orbits agree within 2 %, at most `--warmup-max` seconds (default 30). It ends at the end of an orbit. The results file says if both settled (`warmup.trace_settled`) and keeps the median of each warm-up orbit. The system state is recorded after the warm-up ([decision](#decision-warm-up-of-at-least-10-seconds)).
3. **Median of repeats.** The camera makes `--repeats` full orbits (default 5) of 240 frames each. The orbit starts at yaw 35 and pitch 30 degrees, at the distance that shows the whole scene. The option `--camera <yaw> <pitch> <factor>` changes the start and the distance, and the results file records it. The reported value is the median of the repeat medians, so one slow frame does not move it. The GPU clock is recorded after each repeat.
4. **Everything recorded.** Each results file (`results/<time>_<tracer>_<encoding>.json`) stores the GPU, driver, clocks, temperature, power draw and limit, charger state, Windows power plan and mode, memory use, the build configuration, the git commit, every frame time, and what the driver made of the timed shader, for example its register count (`run.prepare.shader_statistics`) ([decision](#decision-results-name-their-commit)).
5. **Validation off.** The `--validation` flag is for correctness only; it slows the GPU.
6. **A baseline, not a floor to subtract.** The null tracer measures the cost of moving rays and hits through memory ([decision](#decision-null-tracer-as-floor)). The thesis number is the raw trace time. The time above the null tracer is a hint only: the GPU reads memory and searches at the same time, so the difference is not the cost of the search. Never divide two "above null" times.
7. **Work counted after the timing.** After the timed repeats of a tracer, the benchmark runs the counting variant of its shader from 8 points of the orbit. The results file gets the work counters: the share of rays that hit, the structure steps, bricks, mipmap cells, cells and runs for each ray, and the rays by the largest mipmap square that they skipped. This pass is not timed.

**Rules for thesis numbers:**

- Laptop plugged in.
- Same Windows power mode for all runs.
- No other programs running. Close every program that uses the GPU, for example Unreal Engine, web browsers, Discord and Steam. `nvidia-smi` lists them. In the first step 3 run, Unreal Engine was open, and the same case measured 1.05 ms, 1.39 ms and 1.22 ms on three runs.
- Clean build (the results file must not say "dirty").

**Spread.** Read the spread between repeats in the results file before you use a number. In step 2 the first repeats of the first tracer were slow on Lucy 8192, with a settled GPU clock, and the spread reached 60 %. The cause was the driver ([Lessons](Lessons#the-driver-replaces-a-new-shader)). With the warm-up of step 3 the spread is about 1 %.

## Benchmark runner

The benchmark runner is a script that runs the benchmark for each case of a plan and writes one table. A case is one model, one encoding, one brick size and one camera orbit; the benchmark runs every tracer on it. Code: [`run_benchmarks.py`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/scripts/run_benchmarks.py), plan of step 3: [`ablation_step3.json`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/scripts/ablation_step3.json).

- It puts the results files of one run into one folder, `results/<time>_<plan>/`, with the case in each file name, and a log of each case.
- It runs a tracer again when the spread between its repeats is above 3 %, at most 3 times. A file with a high spread goes to the subfolder `rejected`. The table marks a row that is still above 3 % after all attempts.
- It writes `table.md` and `table.csv` from the results files. The table names the commit and the GPU. Every number in it comes from a results file; the script measures nothing itself. A tracer that refuses a scene gets a row with its reason.

```bash
python scripts/run_benchmarks.py scripts/ablation_step3.json
python scripts/run_benchmarks.py --table-only results/<folder>
```

The options of the script come before the plan file. Everything after the plan goes to the benchmark. A plan may list `ray_orders` (default: rows only); the ray orders of one case run one after the other, and the table has a ray order column.

## Ray order

The ray order says where the ray of each pixel sits in the ray list. The GPU traces 32 neighbouring rays of the list together, as one [warp](GPU-and-Hardware-RT#how-a-gpu-runs-a-program). With `rows` (the default) these are 32 pixels of one row; with `tiles` they are a tile of 8 x 4 pixels. The image is the same either way; only the speed can change, because rays of a tile go to more similar places and read more similar memory.

It is a setting of the workload, not of a tracer: every tracer gets the same list. `--ray-order rows|tiles`, the Rays section of the window, and the results file (`ray_order`) all name it. The rule is written once, in [`RayOrder.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shared/include/thesis/shared/RayOrder.h), and [`TestRayOrder.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestRayOrder.cpp) checks that every pixel has exactly one ray.

A first run (2026-11-20, GPU idle, not yet a thesis run) showed that the order changes the hardware-to-software ratio: from the close camera, tiles were faster for every tracer, much more for the software tracers than for the hardware tracer on Lucy 8192. Which order the thesis uses is open; the clean rerun of step 3 ([`rerun_step3.json`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/scripts/rerun_step3.json)) waits for that choice.

## Work counters

The work counters count what one ray causes inside a tracer. A time says how long a frame took. The counters say why.

| Counter | What it counts |
|---|---|
| Structure steps | The cells or nodes of the tracer's own search structure that the ray read: grid cells, octree node words, BVH nodes ([Software tracers](Software-Tracers)). 0 for the hardware tracer: the GPU does not report the nodes of its BVH. |
| Primitive tests | The primitives that the ray was tested against. For a voxel model, these are bricks. |
| Mipmap cells | The cells of [min/max mipmaps](The-2012-Format#minmax-mipmap) that the ray read. 0 for an encoding without mipmap. |
| Mipmap skips | Of those, the cells whose square the ray passed by, so the walk skipped it. |
| Skipped levels | One bit for each mipmap level: set if the walk skipped a square of that level. |
| Cells | The cells of [primary grids](The-2012-Format#primary-grid) that the ray visited. |
| Runs | The [runs](The-2012-Format#run) that the ray was tested against. |
| Cell kind at the hit | [Height cell](The-2012-Format#height-cell), pointer cell with one run, or pointer cell with several runs. |

**The counting variant.** The build compiles each tracer shader twice. The timed variant has no counters: the counter struct is empty and each call does nothing. The counting variant is compiled with `THESIS_COUNT_WORK` and writes 32 bytes of counters for each ray (`RayWork`). For one chosen ray it also writes the [ray log](#ray-inspector). It finds the same hits, and a test makes sure of that. It is slower, so it is never timed.

Code: [`work.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/work.slang), `ITracer::traceCounting` in [`Tracer.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracing/include/thesis/tracing/Tracer.h).

**Where the counters show up:**

- In the window, the views 6 to 12 show the work of each ray as colors: cells (6), bricks (7), runs (8), the cell kind at the hit (9), structure steps (0), mipmap cells (−) and the largest mipmap square skipped (=). View 9 uses the colors of figure 7 in [Reichl et al. 2012](Related-Work#reichl-et-al-2012): green for one voxel in the column, blue for one run, red for several runs.
- With a work view on, the panel also shows the average work of a ray in the frame on screen, for all rays and for the rays that hit, and the largest value. It reads the counters of the last frame about once a second. The benchmark uses the same code for its results files (`RayWorkSummary`).
- The benchmark runs the counting variant from 8 points of the orbit, after the timed repeats. The results file holds the means for all rays and for the rays with a hit, the largest values, the number of hits for each cell kind, and the rays by the largest mipmap square that they skipped.

![Cells visited by each ray on Lucy at 2048 voxels: blue is few, red is 64](images/step2-cells-visited.png)

**Rejected option:** counters in the timed shader. Each counter is a register and an addition in the innermost loop, and it changes the time that the thesis measures.

**What the hardware tracer cannot count:** the nodes of its BVH. The GPU walks them in fixed-function hardware and does not report them. Its structure steps stay 0. The other counters start at the primitives that the GPU hands to the shader, so they are comparable.

## Ray inspector

The ray inspector shows every step of one ray, in the order in which the tracer took it. A right click on the image of the window picks the ray of that pixel. Esc lets it go.

The panel lists the steps: the cells or nodes of the search structure, each primitive that the ray was tested against, and inside each brick the mipmap squares (with their lowest and highest voxel, and whether the ray skipped them), the cells (with their kind) and the runs (with whether the ray meets them), then the voxel that was hit and the result. Each step has the distance `t` at which it begins. A check box keeps only the hits and the skipped squares. "Copy as text" puts the list on the clipboard. Above the list, the panel adds up the steps: the work counters of this one ray.

The **Inspector** of the window turns the same log into a short walk in plain words: the ray, the search (the grid cells, octree cubes or BVH boxes that the ray visited, drawn on the model; for the hardware tracer only the bricks that the GPU handed to the brick test), the brick, the columns inside it, and the voxel that was hit. **Show the search structure** draws a horizontal cut through the structure of the tracer. Each tracer describes its own structure as plain shapes (`ITracer::diagram`), made with the same builder as its structure on the GPU, and the window only draws them. A test checks that the diagram describes every structure step that the work counters count. Code: [`RayLesson.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/RayLesson.cpp), [`StructureView.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/StructureView.cpp), [`StructureDiagram.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracing/include/thesis/tracing/StructureDiagram.h).

**Fixed-view comparison.** The Compare view tab of the Measurements window (or `--compare-skipping` on the command line) runs the benchmark protocol twice at one camera: skipping off and on, or two tracers. Both runs trace one frozen buffer of camera rays; the second run checks that its rays are byte for byte the rays of the first. The hits are compared with the rule of the agreement test. Both results files land in one folder, and the second one has a `hit_comparison` object.

The same list without a window:

```bash
thesis_renderer.exe --model ../Models/lucy-2048.voxels --encoding brick2012_inline_mip --tracer software_octree --screenshot ray.png --inspect 960 540
```

Part of the output (octree tracer, the brick that holds the hit):

```
octree cell (19, 32, 12)
  test primitive 3372
    mipmap level 4: square of 16x16 cells from (16, 16), voxels 0 to 11 -> may hit, one level down  (t = 959.713)
    mipmap level 3: square of 8x8 cells from (16, 24), voxels 1 to 6 -> may hit, one level down  (t = 959.713)
    mipmap level 2: square of 4x4 cells from (20, 28), voxels 2 to 5 -> may hit, one level down  (t = 959.713)
    mipmap level 1: square of 2x2 cells from (20, 30), voxels 2 to 3 -> may hit, one level down  (t = 959.713)
    cell (21, 31): one voxel at height 3  (t = 959.713)
    hit: voxel at height 3 of cell (21, 31), face +z  (t = 960.375)
  primitive 3372 is the closest hit so far  (t = 960.375)
result: hit on primitive 3372, face +z  (t = 960.375)
```

A primitive test with no step below it is a brick whose box around its filled voxels the ray misses.

**How it works.** The ray log is a buffer of 4,096 entries of 8 words (binding 16). The CPU writes the index of the chosen ray into the first entry before the frame. In the counting variant, each ray compares its index with it once; only the chosen ray writes its steps, at most 4,095. After the frame the log is copied to memory that the CPU can read. The meaning of each entry is written once, in [`RayLog.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shared/include/thesis/shared/RayLog.h). Code: [`work.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/work.slang), [`RayLog.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracing/RayLog.cpp), [`RayLogText.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/RayLogText.cpp). A test checks that the log agrees with the work counters of the ray and ends with its hit ([Correctness checks](#correctness-checks)). See [the decision](#decision-ray-log-in-the-counting-variant).

The inspector runs the counting variant, so the table of the tracers gets no time while it is on.

## Reproducing a frame

Every setting of an experiment can be switched in the window, and the window can write the command that reproduces what it shows. So a picture or a number seen in the window can be made again without the window, and a reader of the thesis can run the same command.

- The **status bar** always shows model, encoding settings, brick size, ray order, camera, tracer, view and trace time.
- The **Command** tab of the Measurements window copies two commands. *Screenshot* writes the frame on screen to `frame.png`, with the exact camera (`--exact-camera`), the view and its colour scale or light. *Benchmark* measures the scene with the [benchmark protocol](#benchmark-protocol): an orbit when the camera stands at a camera preset of the plan, else a fixed view at this camera.
- The window and the command line read the same options with one parser ([`CommandLine.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/CommandLine.cpp)), and one function turns the window state into options ([`WindowCommand.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/WindowCommand.cpp)). Floats are written so that they read back as the same float.
- **The check:** `--self-test` uses every switch of the window once, then sets a frame far from the defaults (split layout with mipmap, bricks of 8, tiles, close camera, a software tracer, a work view), writes its screenshot command, reads it back, renders it, and compares it with the window's frame pixel by pixel. Exit code 3 if one pixel differs. On 2026-11-21: 0 of 2,073,600 pixels.

Limit: the light is written in degrees, and degrees to radians and back can change the last bit, so a frame with a moved light may differ in a few pixels. The check uses the default light.

## Decisions

### Decision: null tracer as floor

Status: accepted · Date: 2026-11-10

**Context.** Each tracer reads every ray from GPU memory and writes every hit back. That memory traffic costs time even if the search is free. Without a measure of it, a tracer's time mixes search cost with memory cost.

**Decision.** Add a `null` tracer that reads each ray and writes "no hit". It reports `findsHits() == false`, so the correctness checks skip it, but the benchmark measures it. The benchmark prints each tracer's time above the null time.

**Rejected:**

- *Subtract a computed memory cost* (bytes divided by bandwidth). The real cost depends on caches and access patterns, so a computed value is not reliable.
- *No baseline.* Then a small search cost cannot be seen at all.

**Consequences.** The first result shows why this matters: on the box field, the hardware tracer is only 0.003 ms above the floor, so step 0 measures memory traffic, not search ([Results: step 0](Results#step-0-box-field)).

**Revised 2026-11-20: raw trace time is the thesis number.** At 1920 x 1080 the null tracer moves 99.5 MB per frame (32 bytes per ray, 16 per hit) in 0.451 ms, about 221 GB/s, close to the 256 GB/s peak of the laptop GPU: it is a memory bandwidth test. A GPU overlaps memory traffic of some threads with the search of others, so "time above null" is not the cost of the search, and the ratio of two small above-null times is fragile (Lucy 2048, standard orbit: null 0.451 ms, hardware 0.487 ms, difference 0.037 ms). The null tracer stays as a baseline that shows how much of a time is ray and hit traffic; the window shows "above baseline" as a hint only.

### Decision: results name their commit

Status: accepted · Date: 2026-11-13

**Context.** Each claim in the thesis needs a number that can be traced back to the exact code that produced it.

**Decision:**

- At build time, [`GitInfo.cmake`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/cmake/GitInfo.cmake) writes the current git commit and a "dirty" flag into a header. Each results file stores both.
- The dirty check looks only at files inside `Renderer/`. The repository root also holds other files; a change there must not mark results as dirty.
- Results files are not in git yet (`Renderer/results/` is ignored). Thesis-grade results are added on purpose when they exist, and each one gets a section on the page [Results](Results).

**Rejected:**

- *Version numbers by hand.* They are easy to forget.
- *Commit all results files.* Most runs are experiments, and the step 0 files name no commit.

**Consequences.** A number taken from a dirty build cannot go into the thesis. The step 0 numbers are from before git and are for orientation only.

### Decision: cube-by-cube check

Status: accepted · Date: 2026-11-16

**Context.** The agreement test compares the tracers with each other. All tracers run the same brick test. If the brick test is wrong, all tracers are wrong in the same way, and the agreement test passes.

**Decision.** A test compares the tracers with an answer that shares no code with them. For each ray, C++ code on the CPU tests the ray against the cube of every filled voxel of the model, one after the other, in double precision. It uses no encoding, no DDA and no search structure. Each tracer must return the same distance, the same brick, the same face and the normal of the same voxel, for every encoding. The code is in the test folder only. It runs on small models, because its cost is rays × voxels. Rays with hand-computed answers on four voxels add a second, independent answer.

**Rejected:**

- *Only the agreement test.* It cannot find a bug that all tracers share.
- *Only hand-computed rays.* A person can compute a few tens of rays. That does not reach every case of a walk through thousands of cells.
- *A CPU copy of the brick test.* A copy has the same logic, so it can have the same bug.

**Consequences:**

- The thesis can state that the brick test is correct against an independent method, not only that the tracers agree.
- This is not a CPU renderer. It is not built into the program and it produces no numbers for the thesis.
- The models of the test are small: a sphere at 64 voxels and synthetic voxel patterns.

**First result.** On 2026-11-16 the test ran 208,896 rays for each tracer and each encoding, on four models from four or five viewpoints. Every ray gave the same hit as the CPU test: no ray differed in hit or miss, distance, brick, face or normal.

### Decision: warm-up of at least 10 seconds

Status: accepted · Date: 2026-11-16

**Context.** In step 2 the spread between repeats reached 60 %. Experiments on Lucy 8192 ([Lessons](Lessons#the-driver-replaces-a-new-shader)) showed two slow phases at the start of a tracer: about 0.6 s at a lower power state of the GPU, and about 5 s in which the driver runs a new shader slower, up to 1.8 times for the grid tracer. The second phase has a steady speed, so a test for "the time is stable" cannot tell it from the real speed. The old warm-up (at least 3 s, until the clock is stable) ended inside it.

**Decision.** The warm-up runs at least 10 s. After that it waits until the GPU clock is stable and the median trace times of the last 3 orbits agree within 2 %, at most 30 s. It ends at the end of an orbit. The results file keeps the median of each warm-up orbit, the clock after each repeat, and whether the trace time settled. The window marks a time from a shader that ran for less than 7 s, and "Measure all" lets a new shader run 7 s first.

**Rejected:**

- *A stable trace time alone.* The slow phase of a new shader is stable for seconds.
- *A fixed number of warm-up frames.* The slow phase lasts a time, not a number of frames: 5 s at 1920 × 1080 and at 640 × 360 alike.
- *Run each shader once at the start of the program.* A second pipeline from the same shader is fast at once, so this would work for the benchmark. It hides the effect instead of measuring past it, and it does not help a tracer that is switched on later.

**Consequences:**

- The spread between repeats went from up to 60 % to about 1 % (0.3 to 1.3 % on Lucy 8192, close orbit, all tracers).
- Each tracer of each case costs at least 10 s more. The ablation of step 3 takes about an hour.
- A tracer that still changes after 30 s is marked "settled: NO", and the runner runs it again.

### Decision: ray log in the counting variant

Status: accepted · Date: 2026-11-17

**Context.** The work counters say how much a ray did, not what it did. To explain a time, and to show the walk in the thesis, we need the steps of one ray: which nodes, which bricks, which mipmap squares, which cells.

**Decision.** The counting variant of each tracer shader writes the steps of one chosen ray to a ray log ([Ray inspector](#ray-inspector)). The same calls that count the work write the steps, so the log and the counters cannot disagree, and a test checks that they agree. The timed variant does not change: the calls do nothing there.

**Rejected:**

- *A CPU copy of the walk that prints its steps.* It would show what the copy does, not what the GPU code did, and a copy can differ from the original ([cube-by-cube decision](#decision-cube-by-cube-check)).
- *A debugger on the shader* (RenderDoc, Nsight). It shows one shader invocation at a time, it is slow to set up for a given pixel, and it gives no list that can go into the thesis.
- *A log for every ray.* 2 million rays with up to hundreds of steps each do not fit into memory.

**Consequences:**

- Every ray of the counting variant compares its index with the chosen one. The counting variant is not timed, so this costs no measured time.
- The hardware tracer cannot log the nodes of its BVH; its log starts at the primitives.
- A ray with more than 4,095 steps loses the rest; the panel says how many.

### Decision: encodings compared with a tolerance

Status: accepted · Date: 2026-11-17

**Context.** The walk with a mipmap visits the same cells with the same distances as the walk without one, except the skipped cells. So the plan was that the cube-by-cube test compares the four encodings bit for bit. In the Debug build the test failed: 1 to 4 rays of 12,288 differed, and which rays changed from run to run. With no CPU work between the traces, all encodings agreed bit for bit. The rays that failed hit the same face of the same voxel, at distances that differ by about 1 part in 100,000. They run almost parallel to that face.

**Decision.** The encodings are compared with each other like each tracer is compared with the cube-by-cube answer: relative tolerance 1e-4 for the distance, and at most 0.1 % of the rays may differ.

**Why it happens.** Each encoding is its own shader program. The driver replaces a program by a faster one some seconds after its first use ([Lessons](Lessons#the-driver-replaces-a-new-shader)), and the two programs can round in the last bit differently. A ray almost parallel to a face turns that last bit into a larger difference of its distance. In the Debug build the cube-by-cube test on the CPU is slow, so the traces of the encodings fall on both sides of the switch.

**Rejected:**

- *Bit for bit, with a warm-up of each shader before the test.* It makes the test slow, and it depends on a timing of the driver that nobody documents.
- *Remove the comparison of the encodings.* Each encoding is still compared with the cube-by-cube answer, but the comparison of the encodings is the check that the mipmap changes nothing.

**Consequences:**

- The test can no longer show that the mipmap walk is exact to the last bit on the GPU. The hand-computed rays inside a brick still check exact answers for every encoding, and the counting test checks that the mipmap encodings visit fewer cells.
- The comment "bit for bit" in `brick2012.slang` was corrected.
