# Roadmap

The work goes in steps. Each step ends with a result that you can see or measure, and each step needs the result of the step before it.

## The pipeline

```
Once for each model (offline):
  triangle mesh file -> voxelizer -> voxel file

When a model is loaded, and when the encoding is switched:
  voxel file -> encoding (2012 format, two layouts) -> buffers on the GPU

For each frame:
  camera rays -> tracer (hardware or software) -> hits -> shading -> image
```

See [Renderer overview](Renderer-Architecture) for the frame part, which exists today.

## Step 0: test bench (done)

A Vulkan program that traces plain boxes in place of voxel [bricks](The-2012-Format#brick). It has three [tracers](Renderer-Architecture#tracers), a window, a [benchmark](Measuring#benchmark-protocol), and [correctness checks](Measuring#correctness-checks). Result: [Step 0: box field](Results#step-0-box-field).

## Step 1: build the voxel data (done, Dragon missing)

Why: the program had no voxel data. The 2012 format is the subject of the thesis, so it comes first.

What exists:
- The tool `thesis_model` reads a triangle mesh and writes a voxel file ([Voxelization](The-2012-Format#voxelization), [decision on the file](The-2012-Format#decision-voxel-file-not-brick-file)).
- The [encoding socket](Renderer-Architecture#encoding-socket) with the 2012 format in two bit layouts: attributes next to the heights, and attributes in their own buffer ([Decision: brick layouts](The-2012-Format#decision-two-bit-layouts)).
- A test for every encoding: the decoded voxels equal the input.
- The renderer loads a voxel file, shows the bricks as boxes, and switches the encoding in the window.

Result: [Step 1: memory of the encoded Lucy](Results#step-1-memory-of-the-encoded-lucy).

Open: the Dragon model is not on the disk, so the comparison with the 30 MB of the paper is not done. The image shows bricks, not voxels, until step 2.

## Step 2: trace a ray inside a brick (done)

Why: this step gives the first image of a real model, and the first comparison that means something, because each ray now does real work.

What exists:
- The [brick test](The-2012-Format#brick-test): the ray walks the [primary grid](The-2012-Format#primary-grid) with a [DDA](Ray-Tracing-Basics#uniform-grid-and-dda) and tests the [height cells](The-2012-Format#height-cell) and [runs](The-2012-Format#run). It is written once for both bit layouts.
- The stored normal reaches the image. Each ray reads it once ([decision](The-2012-Format#decision-normal-read-once-per-ray)).
- The software tracer has a [uniform grid](Ray-Tracing-Basics#uniform-grid-and-dda) over the boxes of the bricks ([decision](Software-Tracers#decision-grid-from-boxes)).
- Tests that compare the tracers with an independent CPU method and with hand-computed rays ([decision](Measuring#decision-cube-by-cube-check)).
- [Work counters](Measuring#work-counters): how many bricks, cells and runs a ray needs.

Result: [Step 2: first image and first timing of Lucy](Results#step-2-first-image-and-first-timing-of-lucy). Both tracers show the same image. The hardware tracer is 2 to 5 times faster above the floor, because the plain grid of the software tracer steps through empty space.

Open: the numbers are from uncommitted code and from a laptop with other programs open. They must be measured again.

## Step 3: make each tracer as fast as possible

Why: a comparison is fair only if each side is at its best.

What:
- Inside a brick: the ray uses the [min/max mipmaps](The-2012-Format#minmax-mipmap) to skip empty regions.
- Software tracers: an octree and a BVH of our own next to the plain grid ([Software tracers](Software-Tracers)).
- Hardware tracer: different box sizes, for example one box for each brick or many smaller boxes.
- ~~Second hardware tracer: a ray tracing pipeline with intersection shaders.~~ Moved to step 5 ([decision](GPU-and-Hardware-RT#decision-pipeline-tracer-in-step-5)).

Done when: a table shows the effect of each change alone (an ablation).

What was built (commit `12d992c`):
- The min/max mipmap as two more encodings, `brick2012_inline_mip` and `brick2012_split_mip`, with one walk for all four encodings ([decision](The-2012-Format#decision-mipmap-as-two-more-encodings)).
- The tracers `software_grid`, `software_octree` and `software_bvh` ([Software tracers](Software-Tracers)).
- Other box sizes as other brick sizes: 8, 16 and 32 voxels ([decision](The-2012-Format#decision-brick-size-is-the-box-size)).
- A warm-up of at least 10 s: the spread between repeats went from up to 60 % to about 1 % ([decision](Measuring#decision-warm-up-of-at-least-10-seconds)).
- Views of the work of each ray, live averages, and the [ray inspector](Measuring#ray-inspector), which lists every step of one ray.
- The [benchmark runner](Measuring#benchmark-runner), which runs the whole ablation and writes one table.

Result: open. The first ablation run of 2026-11-17 had Unreal Engine open, so its times are not thesis numbers. A clean run must follow. The first measurements show that the mipmap makes the walk slower on Lucy ([Lessons](Lessons#the-mipmap-did-not-make-the-walk-faster)).

## Step 4: level of detail

Why: far parts of a model cover few pixels, so full detail there costs time and adds nothing to the image.

What: see [Level of detail](The-2012-Format#level-of-detail). The software tracer can select a level for each ray. The [BVH](Ray-Tracing-Basics#bvh) of the hardware tracer holds a fixed set of boxes, so that tracer needs a different method.

Done when: a plot shows speed and image error against the distance to the camera.

## Step 5: other rays and other formats

Why: camera rays are orderly, because neighbor rays go almost the same way. Shadow rays and ambient occlusion rays go in scattered directions and stress a search structure in a different way. The thesis also needs one newer voxel format as a baseline.

What:
- Ray generators for shadow rays (from a surface point toward the light) and ambient occlusion rays (short rays that measure how open a point is).
- One other voxel format as the baseline. The choice depends on the papers that the professor meant. That is an open question for the professor.
- A ray tracing pipeline tracer, and an OptiX tracer if the professor wants OptiX numbers ([decision](GPU-and-Hardware-RT#decision-pipeline-tracer-in-step-5)).

Done when: speed numbers exist for both ray types, and memory and speed numbers exist for the baseline format.

## Step 6: final measurements

Why: each claim in the thesis needs a number from one fixed method on one machine.

What: run each combination of tracer, format, model, and ray type on the RTX 4070 laptop under the [benchmark protocol](Measuring#benchmark-protocol).

Done when: a results file exists for each claim in the thesis.

## To do now

1. ~~Commit step 2.~~ Done on 2026-11-16: commit `529dbfd`. The numbers of the [step 2 result page](Results#step-2-first-image-and-first-timing-of-lucy) must still be measured again from committed code, with no other program open.
2. ~~Find out why the first repeats of the first tracer are slow on Lucy 8192.~~ Done: the driver runs a new shader slower for about 5 s ([Lessons](Lessons#the-driver-replaces-a-new-shader)). The warm-up now covers it.
3. Download the Stanford Dragon (the reconstruction, not the scans). Lucy is done.
4. A more compact third bit layout is open ([Decision: brick layouts](The-2012-Format#decision-two-bit-layouts)).

## Study path

Four stages, in this order, because each builds on the one before. Each stage ends with a small exercise in the renderer code.

### Stage 1: rays and boxes

- *Ray Tracing in One Weekend*, chapters 1 to 6. Read for the ideas; you do not need to write its code.
- Scratchapixel: ray-box intersection.
- Wiki: [Ray tracing basics](Ray-Tracing-Basics), the sections from Ray to AABB and slab test.

Exercise: take two of the nine known-answer rays at the end of [`TestAgreement.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestAgreement.cpp) and compute them on paper with the slab test. Compare with the test.

### Stage 2: search structures

- *Physically Based Rendering*, the chapter on bounding volume hierarchies: the introduction and the traversal part.
- [Amanatides and Woo 1987](Related-Work#amanatides-and-woo-1987).
- Wiki: [Ray tracing basics](Ray-Tracing-Basics), the sections from Acceleration structure to Octree, then [Software tracers](Software-Tracers).

Exercise: run the benchmark with more boxes and see which tracer slows down:

```bash
build/src/app/Release/thesis_renderer.exe --benchmark --grid 80 --repeats 2
```

### Stage 3: GPUs and Vulkan

- vkguide.dev: the "Initializing Vulkan" and compute shader chapters. It uses the same helpers (vk-bootstrap, VMA).
- Khronos Vulkan Guide: the synchronization pages.
- Slang user guide: the first chapters.
- Wiki: [How a GPU runs a program](GPU-and-Hardware-RT#how-a-gpu-runs-a-program), [Vulkan terms](GPU-and-Hardware-RT#vulkan-terms), [One frame](Renderer-Architecture#one-frame-step-by-step).

Exercise: add a fifth shading view that colors each hit by its distance in bands of 1 unit. Change three places: a `mode == 4` branch in [`shade.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/resolve/shaders/shade.slang), a fifth entry in `kShadingModeNames` in [`HitShading.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/resolve/include/thesis/resolve/HitShading.h), and optionally `ImGuiKey_5` in [`ControlPanel.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/ControlPanel.cpp).

### Stage 4: hardware ray tracing and voxels

- Khronos: Ray Tracing in Vulkan (acceleration structures, ray queries, pipelines).
- NVIDIA `vk_raytracing_tutorial_KHR`: the ray query and intersection shader parts.
- [Laine and Karras 2010](Related-Work#laine-and-karras-2010).
- [Reichl et al. 2012](Related-Work#reichl-et-al-2012), read again, with [The 2012 format](The-2012-Format).
- Wiki: [Hardware ray tracing](GPU-and-Hardware-RT#hardware-ray-tracing) and the sections after it.

Exercise: copy `src/tracers/null` to `src/tracers/echo` and make it a new tracer. Rename four things: the shader file (`trace_echo.slang`, also in `CMakeLists.txt` and the `.spv` name in C++), the library (`thesis_tracer_echo`), the registration function (`registerEchoTracer`), and the name in `registry.add("echo", ...)`. Add `add_subdirectory(echo)` to `src/tracers/CMakeLists.txt`, rebuild, and check that `--list-tracers` shows it. See [Plug-in system](Renderer-Architecture#plug-in-system).
