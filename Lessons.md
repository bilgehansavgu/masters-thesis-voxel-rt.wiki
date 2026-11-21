# Lessons

This page holds the bugs and surprises that taught us something, newest first. Each lesson says what happened, the cause, the fix, and what we learned.

Thesis chapter: implementation, discussion.

## A check that passes for the wrong reason

Date: 2026-11-21.

**What happened.** The window self-test renders its own frame again from the command that "Copy as command" writes and compares the two pixel by pixel ([Reproducing a frame](Measuring#reproducing-a-frame)). The first version passed with 0 differing pixels. But the tracer of that frame was the null tracer: it writes a miss for every ray, so both images were empty background, and nearly every mistake in the command would still pass.

**Fix.** The check now picks a tracer that finds hits and counts work, and sets every other setting away from its default (split layout with mipmap, bricks of 8, tiles, close camera, a work view). It still passes with 0 differing pixels.

**Lesson.** Before trusting a green check, look at what it compared. A check on an empty or default case proves little; set the case far from the defaults, so that a wrong value shows.

## The mipmap did not make the walk faster

Date: 2026-11-17. The times below come from a laptop with other programs open. They show a direction, not thesis numbers. A clean run must confirm them.

### What we expected

The [min/max mipmap](The-2012-Format#minmax-mipmap) lets the walk inside a brick skip a square of cells in one step. The walk skips a square when the ray passes above or below every voxel in it. With the mipmap, a ray that hits visits about 2 cells. Without it, the same ray visits about 16 cells. So we expected the trace to be faster with the mipmap.

### What we measured

From close up, the trace is 10 to 15 % slower with the mipmap. We measured Lucy at 8192 voxels with the close camera, twice, each pair back to back. Unreal Engine was closed for these runs.

| Tracer | Without mipmap | With mipmap |
|---|---|---|
| hardware | 1.145 ms, 1.113 ms | 1.282 ms, 1.229 ms |
| software_octree | 1.741 ms, 1.749 ms | 2.012 ms, 1.957 ms |

The work counters show that the mipmap does what it must do. On average, a ray takes 2.7 steps with the mipmap (2.2 mipmap cells and 0.5 cells) and 4.1 steps without it (4.1 cells). So the mipmap walk takes fewer steps, but each step costs more time.

### What we checked

We checked four possible causes, one after the other.

1. The calls that write the [ray log](Measuring#ray-inspector). We compiled the timed shader with and without them. Both versions have the same instructions. Our version has one shift instruction less. So the calls are not the cause.
2. Wrong hits. All tests pass, and every encoding gives the same hits within the tolerance of the tests ([Correctness checks](Measuring#correctness-checks)). So the walk is correct.
3. Registers. A register is a storage place inside the GPU for one value of one thread. The GPU has a fixed number of registers. When each thread uses more of them, fewer threads run at the same time. Then the GPU has fewer other threads to run while one thread waits for memory. The table shows the registers per thread that the driver reports. The octree shader uses 64 registers with and without the mipmap, and it is still slower. So registers are not the whole cause.
4. The rules of the walk. We tried changes in copies of the shader: fewer mipmap levels, less climbing to large squares after a step, and a lower start level when a ray enters a brick. No change made the walk faster than the walk without the mipmap.

| Shader | Registers without mipmap | Registers with mipmap |
|---|---|---|
| hardware | 72 | 80 |
| software_grid | 64 | 72 |
| software_octree | 64 | 64 |
| software_bvh | 63 | 64 |

| Largest square of the walk (Lucy 8192, close camera) | hardware | software_octree |
|---|---|---|
| 2 × 2 cells | 1.529 ms | 2.279 ms |
| 4 × 4 cells | 1.149 ms | 1.906 ms |
| 8 × 8 cells | 1.170 ms | 1.896 ms |
| 16 × 16 cells (the encoding as built) | 1.193 ms | 1.936 ms |
| No mipmap | 1.128 ms | 1.736 ms |

### The most likely cause

The cause is most likely the time that the GPU waits for memory. This explanation is not proven.

- A cache line is the block of 128 bytes that the GPU loads from memory at once. In the inline layout, the 32 cells of one row of a brick of 32 fill one cache line. The walk without the mipmap often reads the next cell from a line that the GPU already loaded.
- Each level of the mipmap is in another part of the mipmap buffer. When a ray enters a brick, the walk reads level 4, then level 3, then level 2, then level 1, then the cell. Each read needs the result of the read before it. So the GPU cannot start these reads at the same time, and each read can wait for memory.
- On Lucy the walk without the mipmap has little to skip. The walk starts at the box around the filled voxels of the brick, not at the box of the whole brick. Inside that box a ray crosses only about 8 cells of each brick.

To prove this, we need a profiler that shows where a Vulkan shader waits. Nsight Graphics can do this. Nsight Compute is installed, but it works only for CUDA programs.

### From far away, the mipmap is faster

The camera distance changes the result. From the far camera (the distance that shows the whole model), the mipmap makes the trace about 20 % faster. These runs are from 2026-11-17 too. Another program used the GPU, and two of eight runs were disturbed, so the table shows only the undisturbed runs.

| Tracer (Lucy 8192, far camera) | Without mipmap | With mipmap |
|---|---|---|
| hardware | 0.975 ms | 0.767 ms, 0.736 ms |
| software_octree | 1.165 ms, 1.112 ms | 0.950 ms |

The work of a ray that hits is the same as from close up: about 16 cells without the mipmap, about 9 mipmap cells and 2 cells with it. So the distance changes the cost of a step, not the number of steps.

The most likely reason is the cache. A cache is a small, fast memory on the GPU that keeps data that was read recently. From close up, a brick covers many pixels, so many rays next to each other walk through the same cells. The first ray loads the cells into the cache, and the next rays read them from there. Then a step through the cells costs little, and the extra mipmap reads cost more than they save. From far away, a brick covers few pixels, so rays next to each other read different bricks. Almost every read waits for memory, and the walk with fewer reads wins. This is not measured yet: Nsight Graphics can show how often a read finds its data in the cache.

A camera that moves between far and close would give the average of both cases and hide this. So the ablation measures each distance on its own. A plot of the speedup of the mipmap against the camera distance shows where the mipmap starts to pay off.

### What changed

- Each results file now records the registers of the timed shader and other numbers from the driver (`run.prepare.shader_statistics`, commit `12d992c`). The benchmark prints the register count.
- The mipmap walk did not change. No variant that we tried was faster.

### What is open

- A clean run of the step 3 ablation, with no other programs open, must confirm the times.
- Nsight Graphics can show where the shader waits.
- Two changes can make the mipmap faster: store the mipmap of a brick next to its cells, and read the coarse levels of a brick only once. We did not try them yet.
- The mipmap can help on models where rays cross wide empty parts of a brick. Lucy is a thin surface, so it has few such parts.
- More camera distances in the ablation (for example 0.35, 0.5, 0.75, 1.0 and 1.5 times the distance that shows the whole model) can show where the mipmap starts to be faster.

### Lesson

- Fewer steps do not mean less time on a GPU. A step that waits for memory can cost more than several steps that read memory the GPU already loaded.
- The work counters say how many steps a ray takes. They do not say how long each step takes. To find the cost of a step, measure it: compile a variant of the shader and time it against the original.

## The driver replaces a new shader

Date: 2026-11-16 and 2026-11-17

**What happened.** Two things, one day apart.

1. In step 2 the first repeats of a tracer were slow on Lucy 8192: the spread between repeats reached 60 % ([Results: step 2](Results#step-2-first-image-and-first-timing-of-lucy)).
2. In step 3 the cube-by-cube test failed in the Debug build only: 1 to 4 rays of 12,288 had another hit in one encoding than in the others. Which rays and which encodings changed from run to run. The Release build passed.

**Cause.** About 5 s after a shader is used for the first time in a process, the driver replaces its program by a faster one. Experiments on Lucy 8192, close orbit:

- The grid tracer runs at about 5.6 ms, then at 3.17 ms for good. The change comes after about 5 s of wall time, at 1920 × 1080 and at 640 × 360 alike. It is not the order of the tracers, not the start of the process, and not the memory of the tracer.
- The GPU clock (2,520 MHz), the memory clock (8,001 MHz) and the power state (P0) are the same before and after. The power draw is higher in the slow phase (about 92 W) than after it (75 to 80 W). The process uses almost no CPU time.
- A second pipeline from the same shader in the same process is fast from its first frame.
- The effect is 1.8 times for the grid shader on Lucy 8192, 1.12 times on Lucy 2048, about 2 % for the hardware tracer, and not visible for the octree and the BVH tracer.
- The two programs round some distances differently in the last bit. A ray that runs almost parallel to a voxel face turns that into a distance difference of about 1 part in 100,000, or a hit on the neighbouring voxel. With no pause between the traces, all encodings agree bit for bit. In the Debug build the CPU checks between the traces are slow, so some encodings run on the old program and some on the new one.

The replacement cannot be seen from outside the driver. That it is a second compile of the program is the most likely explanation, not a proven one. One experiment does not fit it simply: a tracer that traced the same rays right after its creation and again 8 s later gave the same hits both times. So which runs get which program is not fully understood.

**Fix.** The benchmark warms up for at least 10 s ([decision](Measuring#decision-warm-up-of-at-least-10-seconds)). The window marks a time from a shader that ran for less than 7 s. The test compares the encodings with a tolerance ([decision](Measuring#decision-encodings-compared-with-a-tolerance)).

**Lesson:**

- A GPU time is not stable just because the clock is stable. Measure past the first seconds of each shader, and keep the spread between repeats in every results file.
- The same shader can give results that differ in the last bit, depending on when it runs. A test that compares two GPU results bit for bit can fail without any bug in the code.
- A test that fails only in the Debug build can be a timing effect, not a difference of the C++ code: the shaders were the same files in both builds.

## The AABB layout bug

Date: 2026-11-10

**What happened.** On its first run, the agreement test ([Correctness checks](Measuring#correctness-checks)) showed that the hardware tracer saw only part of the scene.

**Cause.** The box list stored each [AABB](Ray-Tracing-Basics#aabb-and-slab-test) as `float3 min, pad, float3 max, pad` (32 bytes). The Vulkan BVH builder reads `VkAabbPositionsKHR`: six packed floats (`minX, minY, minZ, maxX, maxY, maxZ`, 24 bytes). So the builder read wrong corners for most boxes ([BLAS and TLAS](GPU-and-Hardware-RT#blas-and-tlas)).

**Fix.** The AABB is now six packed floats, then padding. A `static_assert` ties the C++ `core::Aabb` to `VkAabbPositionsKHR`, and the layout test compares the C++ and Slang field offsets.

**Lesson:**

- Data that crosses between C++, shaders and the driver needs a check of its byte layout at build time, not only a test of the results.
- Without the agreement test, the first benchmark numbers would have been wrong, and nobody would have known.

## Include order and clang-format

Date: 2026-11-10

**What happened.** After `.clang-format` was added, sorting the includes broke the build.

**Cause.** Some headers depend on other headers that come first: `TracyVulkan.hpp` needs `vulkan.h` before it, and `powrprof.h` needs `windows.h` before it. clang-format sorts includes alphabetically inside a block, so it moved them into the wrong order.

**Fix.** Put the dependent header in its own include block (an empty line between blocks), with a comment that says why. clang-format sorts only inside a block.

**Lesson.** An automatic formatter can change the meaning of C++ code when headers depend on order. Keep such includes in separate blocks and explain why. The test `format_check` ([Correctness checks](Measuring#correctness-checks)) enforces the format.
