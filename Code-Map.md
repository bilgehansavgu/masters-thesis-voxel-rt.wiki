# Code map

All paths are under [`Renderer/`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/tree/main/Renderer).

| Folder | Job | May use |
|---|---|---|
| `src/core` | Data types, scene, camera, statistics, registry | nothing (glm) |
| `src/mesh` | Triangle mesh, PLY reader | miniply |
| `src/voxel` | Voxel model, voxelizer, voxel file ([Voxelization](Voxelization)) | mesh |
| `src/encoding` | The [encoding socket](Encoding-Socket) | core, voxel |
| `src/encodings/*` | One folder per encoding (`brick2012`: [both layouts](Decision-Brick-Layouts)) | encoding |
| `src/tools/model` | The tool `thesis_model`: voxelize a mesh, report on the encodings | encodings, metrics |
| `src/gpu` | Thin Vulkan layer: device, buffers, kernels, timers ([Vulkan terms](Vulkan-Terms)) | Vulkan, vk-bootstrap, VMA, Tracy |
| `src/tracing` | The [tracer socket](Tracer-Socket), ray and hit lists, GPU scene | core, gpu |
| `src/tracers/*` | One folder per [tracer](Tracers), with its shader. `software` also holds its grid ([decision](Decision-Grid-From-Boxes)) | tracing |
| `src/workloads` | Ray generators (camera rays now, shadow rays later) | tracing |
| `src/resolve` | Hits to colors | tracing |
| `src/metrics` | Where numbers go: Tracy, JSON results, system state | core |
| `src/app` | Window, control panel, presenter, benchmark, [frame pipeline](Frame-Pipeline) | everything |
| `shared` | Headers that both C++ and shaders include (binding slots, bits of the brick format, bits of a hit) | |
| `shaders/common` | Shader code that several shaders share: formats (`types.slang`), the [brick test](Brick-Test) (`brick2012.slang`), the closest hit of a ray (`closest.slang`), the [work counters](Work-Counters) (`work.slang`), normals | |
| `shaders/primitives/<kind>` | What is inside a primitive's box. For a brick layout: where its bits are | |
| `tests` | [Correctness checks](Correctness-Checks) | |
| `cmake` | Build helpers: plug-in registration, shader compilation, formatting, git info | |

## Reading order

Start with the data, then the GPU programs, then the C++ that drives them. Leave `src/gpu` for last.

1. [`README.md`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/README.md): build and run commands.
2. [`GpuTypes.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/core/include/thesis/core/GpuTypes.h): a [ray](Ray), a [hit](Hit) and a box, byte by byte.
3. [`types.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/types.slang): the same three, as the GPU sees them.
4. [`Bindings.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shared/include/thesis/shared/Bindings.h): the numbered slots.
5. [`primitive.slang` (box)](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/primitives/box/primitive.slang): the [slab test](Slab-Test).
6. [`closest.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/closest.slang): what every tracer does with a candidate primitive.
7. [`brick2012.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/brick2012.slang): the [brick test](Brick-Test). Read it with [`Brick2012.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shared/include/thesis/shared/Brick2012.h).
8. [`trace_software.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software/shaders/trace_software.slang): the walk through the uniform grid.
9. [`trace_hardware.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/hardware/shaders/trace_hardware.slang): the ray query loop ([Ray query vs pipeline](Ray-Query-vs-Pipeline)).
10. [`HardwareTracer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/hardware/HardwareTracer.cpp): building the [BLAS and TLAS](BLAS-and-TLAS).
11. [`Tracer.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracing/include/thesis/tracing/Tracer.h): the socket.
12. [`FramePipeline.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/FramePipeline.cpp): one frame.
13. [`Benchmark.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/Benchmark.cpp): the [benchmark protocol](Benchmark-Protocol).
14. [`TestAgreement.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestAgreement.cpp): how correctness is checked.
15. [`Interactive.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/Interactive.cpp): the window loop; it connects Window, Presenter, Gui and ControlPanel.
16. `src/gpu/Context.cpp`, `ComputeKernel.cpp`, `GpuTimer.cpp`: the Vulkan layer.
