# Measuring

This page explains how the thesis gets numbers that it can trust: how we know the tracers are correct, how we time them, and how we count the work of each ray.

Thesis chapter: evaluation (method).

**On this page:** [Correctness checks](#correctness-checks) · [Timestamp query](#timestamp-query) · [Benchmark protocol](#benchmark-protocol) · [Work counters](#work-counters) · [Decisions](#decisions)

## Correctness checks

A speed comparison has no value if one tracer gives wrong answers. These checks run with `ctest` and live in [`tests/`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/tree/main/Renderer/tests).

**Tests:**

- **Agreement test** (`all tracers agree on the box field`): the same 307,200 rays from five camera positions go through every tracer that finds hits. The [hits](Ray-Tracing-Basics#hit) must match: same primitive, same distance, same face. Code: [`TestAgreement.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestAgreement.cpp).
- **Known-answer test** (`tracers return hand-computed hits`): nine rays whose answers were computed by hand, including rays along an axis and rays limited by `tMin` or `tMax`. This finds bugs that all tracers share, because they all use the same primitive test.
- **Layout test** (`shared structs have the same layout in C++ and in every shader`): Ray, Hit, RayWork, Aabb and the two structs of the brick buffers exist in C++ and in Slang. The shader compiler reports the offset of each field; the test compares them with C++ `offsetof`. Code: [`TestShaderLayouts.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestShaderLayouts.cpp).
- **Binding range test**: the scene rejects primitive data outside bindings 9 to 15.
- **Core tests**: median, registry, box field, camera. Code: [`TestCore.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestCore.cpp).
- **Voxelizer tests**: a flat square gives one layer of voxels. A flood fill around a voxelized sphere does not reach its inside, so the surface has no holes. The voxels do not depend on the brick size. The voxel file returns the model that was saved. Code: [`TestVoxel.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestVoxel.cpp). See [Voxelization](The-2012-Format#voxelization).
- **Encoding round trip**: for every encoding and several models, the decoded voxels equal the input, and two runs give the same bytes. Code: [`TestEncodings.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestEncodings.cpp). See [Encoding socket](Renderer-Architecture#encoding-socket).
- **Agreement on an encoded model**: the tracers also agree on a voxelized sphere in every encoding. This tests the search structures. It cannot test the [brick test](The-2012-Format#brick-test), because every tracer runs the same brick test. The next three tests do that.
- **Cube-by-cube test** (`tracers find the voxel that a test of every voxel cube finds`): C++ code on the CPU tests each ray against the cube of every filled voxel. Each tracer must return the same distance, brick, face and normal, for every encoding. Four models, 12,288 rays from each of four or five viewpoints. The test also makes sure that both encodings give the same hits. Code: [`TestBrickTracing.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestBrickTracing.cpp), [`CubeByCubeTracer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/CubeByCubeTracer.cpp). See [the decision](#decision-cube-by-cube-check).
- **Known answers inside a brick** (`tracers return hand-computed hits inside a brick`): 17 rays with hand-computed answers on a brick with four voxels. They include rays along an axis, a ray that starts inside the box of the brick, rays limited by `tMin` or `tMax`, and a ray through the gap between two runs. The test runs with the primary axis along x, y and z.
- **Counting variant** (`the counting variant finds the same hits and counts the work`): the shader that fills the [work counters](#work-counters) returns the same hits as the timed shader, and its counts are possible values.
- **Normal decoding** (`the shader decodes every packed normal like the C++ code`): the shader decodes all 65,536 packed normals, and each result equals the result of the C++ code. Code: [`TestNormals.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestNormals.cpp).
- **Grid tests**: the grid of the software tracer lists each primitive in every cell that its box touches. With the hint of an encoding, it lists each primitive in one cell. Code: [`TestUniformGrid.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestUniformGrid.cpp).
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
2. **Warm-up until the clock is stable.** An idle laptop GPU runs at about 210 MHz and needs seconds to reach about 2,520 MHz. The warm-up runs for at least `--warmup` seconds (default 3) and until the GPU clock is stable within 1% for 4 readings, at most `--warmup-max` seconds (default 20). The results say if the clock settled. The system state is recorded after the warm-up.
3. **Median of repeats.** The camera makes `--repeats` full orbits (default 5) of 240 frames each. The orbit starts at yaw 35 and pitch 30 degrees, at the distance that shows the whole scene. The option `--camera <yaw> <pitch> <factor>` changes the start and the distance, and the results file records it. The reported value is the median of the repeat medians, so one slow frame does not move it. The GPU clock is recorded after each repeat.
4. **Everything recorded.** Each results file (`results/<time>_<tracer>_<encoding>.json`) stores the GPU, driver, clocks, temperature, power draw and limit, charger state, Windows power plan and mode, memory use, the build configuration, the git commit, and every frame time ([decision](#decision-results-name-their-commit)).
5. **Validation off.** The `--validation` flag is for correctness only; it slows the GPU.
6. **A floor to subtract.** The null tracer measures the cost of moving rays and hits through memory ([decision](#decision-null-tracer-as-floor)). The benchmark prints each tracer's time above this floor.
7. **Work counted after the timing.** After the timed repeats of a tracer, the benchmark runs the counting variant of its shader from 8 points of the orbit. The results file gets the work counters: the share of rays that hit, and the bricks, cells and runs for each ray. This pass is not timed.

**Rules for thesis numbers:**

- Laptop plugged in.
- Same Windows power mode for all runs.
- No other programs running.
- Clean build (the results file must not say "dirty").

**Known problem.** On Lucy at 8192 voxels, the first one or two repeats of the first tracer were slower than the later repeats, with a settled GPU clock ([Results: step 2](Results#step-2-first-image-and-first-timing-of-lucy)). The cause is not known yet. Until it is, read the spread between repeats in the results file before you use a number.

## Work counters

The work counters count what one ray causes inside a tracer. A time says how long a frame took. The counters say why.

| Counter | What it counts |
|---|---|
| Primitive tests | The primitives that the ray was tested against. For a voxel model, these are bricks. |
| Cells | The cells of [primary grids](The-2012-Format#primary-grid) that the ray visited. |
| Runs | The [runs](The-2012-Format#run) that the ray was tested against. |
| Cell kind at the hit | [Height cell](The-2012-Format#height-cell), pointer cell with one run, or pointer cell with several runs. |

**The counting variant.** The build compiles each tracer shader twice. The timed variant has no counters: the counter struct is empty and each call does nothing. The counting variant is compiled with `THESIS_COUNT_WORK` and writes 16 bytes of counters for each ray. It finds the same hits, and a test makes sure of that. It is slower, so it is never timed.

Code: [`work.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/work.slang), `ITracer::traceCounting` in [`Tracer.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracing/include/thesis/tracing/Tracer.h).

**Where the counters show up:**

- In the window, the views 6 to 9 show one counter each as colors. View 9 uses the colors of figure 7 in [Reichl et al. 2012](Related-Work#reichl-et-al-2012): green for one voxel in the column, blue for one run, red for several runs.
- The benchmark runs the counting variant from 8 points of the orbit, after the timed repeats. The results file holds the means for all rays and for the rays with a hit, the largest values, and the number of hits for each cell kind.

![Cells visited by each ray on Lucy at 2048 voxels: blue is few, red is 64](images/step2-cells-visited.png)

**Rejected option:** counters in the timed shader. Each counter is a register and an addition in the innermost loop, and it changes the time that the thesis measures.

**Not counted (step 2):** the steps of the tracer through its own structure: grid cells in the software tracer, BVH nodes in the hardware tracer. The hardware does not report its node visits, so the two tracers could not be compared on that number. Step 3 adds a counter "structure steps" for the software tracers ([Octree design](Software-Tracers#decision-octree-design)).

## Decisions

### Decision: null tracer as floor

Status: accepted · Date: 2026-11-10

**Context.** Each tracer reads every ray from GPU memory and writes every hit back. That memory traffic costs time even if the search is free. Without a measure of it, a tracer's time mixes search cost with memory cost.

**Decision.** Add a `null` tracer that reads each ray and writes "no hit". It reports `findsHits() == false`, so the correctness checks skip it, but the benchmark measures it. The benchmark prints each tracer's time above the null time.

**Rejected:**

- *Subtract a computed memory cost* (bytes divided by bandwidth). The real cost depends on caches and access patterns, so a computed value is not reliable.
- *No baseline.* Then a small search cost cannot be seen at all.

**Consequences.** The first result shows why this matters: on the box field, the hardware tracer is only 0.003 ms above the floor, so step 0 measures memory traffic, not search ([Results: step 0](Results#step-0-box-field)).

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
