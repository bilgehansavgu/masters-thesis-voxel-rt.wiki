# Study path

Four stages, in this order, because each builds on the one before. Each stage ends with a small exercise in the renderer code.

## Stage 1: rays and boxes

- *Ray Tracing in One Weekend*, chapters 1 to 6. Read for the ideas; you do not need to write its code.
- Scratchapixel: ray-box intersection.
- Wiki: [Ray](Ray), [Hit](Hit), [Ray casting](Ray-Casting), [Slab test](Slab-Test).

Exercise: take two of the nine known-answer rays at the end of [`TestAgreement.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestAgreement.cpp) and compute them on paper with the slab test. Compare with the test.

## Stage 2: search structures

- *Physically Based Rendering*, the chapter on bounding volume hierarchies: the introduction and the traversal part.
- [Amanatides and Woo 1987](Paper-Amanatides-Woo-1987).
- Wiki: [Acceleration structure](Acceleration-Structure), [BVH](BVH), [DDA](DDA), [Octree](Octree).

Exercise: run the benchmark with more boxes and see which tracer slows down:

```bash
build/src/app/Release/thesis_renderer.exe --benchmark --grid 80 --repeats 2
```

## Stage 3: GPUs and Vulkan

- vkguide.dev: the "Initializing Vulkan" and compute shader chapters. It uses the same helpers (vk-bootstrap, VMA).
- Khronos Vulkan Guide: the synchronization pages.
- Slang user guide: the first chapters.
- Wiki: [GPU execution](GPU-Execution), [Vulkan terms](Vulkan-Terms), [One frame](Frame-Pipeline).

Exercise: add a fifth shading view that colors each hit by its distance in bands of 1 unit. Change three places: a `mode == 4` branch in [`shade.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/resolve/shaders/shade.slang), a fifth entry in `kShadingModeNames` in [`HitShading.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/resolve/include/thesis/resolve/HitShading.h), and optionally `ImGuiKey_5` in [`ControlPanel.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/ControlPanel.cpp).

## Stage 4: hardware ray tracing and voxels

- Khronos: Ray Tracing in Vulkan (acceleration structures, ray queries, pipelines).
- NVIDIA `vk_raytracing_tutorial_KHR`: the ray query and intersection shader parts.
- [Laine and Karras 2010](Paper-Laine-Karras-2010).
- [Reichl et al. 2012](Paper-Reichl-2012), read again.
- Wiki: [Hardware ray tracing](Hardware-Ray-Tracing), [BLAS and TLAS](BLAS-and-TLAS), [Ray query vs pipeline](Ray-Query-vs-Pipeline).

Exercise: copy `src/tracers/null` to `src/tracers/echo` and make it a new tracer. Rename four things: the shader file (`trace_echo.slang`, also in `CMakeLists.txt` and the `.spv` name in C++), the library (`thesis_tracer_echo`), the registration function (`registerEchoTracer`), and the name in `registry.add("echo", ...)`. Add `add_subdirectory(echo)` to `src/tracers/CMakeLists.txt`, rebuild, and check that `--list-tracers` shows it. See [Plug-in system](Plugin-System).
