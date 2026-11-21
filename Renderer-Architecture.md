# Renderer architecture

The renderer is the test bench of the thesis. It is in the folder [`Renderer`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/tree/main/Renderer) of the repository. It is written in C++20 with Vulkan and Slang shaders ([GPU and hardware RT](GPU-and-Hardware-RT)). This page explains what it does in each frame, the sockets where the thesis plugs in its variants, and where each part is in the code. The diagrams are on the page [Data flow](Data-Flow).

Thesis chapter: design and implementation.

**On this page:** [What it does](#what-it-does) · [One frame, step by step](#one-frame-step-by-step) · [Tracer socket](#tracer-socket) · [Tracers](#tracers) · [Encoding socket](#encoding-socket) · [Plug-in system](#plug-in-system) · [Code map](#code-map) · [Decisions](#decisions)

## What it does

```
EVERY FRAME
  camera rays -> [ TRACER SOCKET ] -> hits -> shading -> screen
                   |- hardware   Vulkan ray queries walk a GPU-built BVH
                   |- software_grid     compute shader, our own uniform grid
                   |- software_octree   compute shader, our own sparse octree
                   |- software_bvh      compute shader, our own binary BVH
                   |- null       baseline: moves rays and hits, searches nothing
                   '- (later)    OptiX, ray tracing pipeline, ...
```

Each stage is timed on the GPU with [timestamp queries](Measuring#timestamp-query).

The renderer has two modes:

- **Window:** shows the scene. Drag to orbit, Tab switches the tracer, E the encoding, B the brick size, keys 1 to 9, 0, - and = switch the view. A right click starts the [ray inspector](Measuring#ray-inspector).
- **Benchmark** (`--benchmark`): no window. Runs the [benchmark protocol](Measuring#benchmark-protocol) and writes one results file per tracer.

State: step 2 is done. The renderer shows a voxel model in the 2012 format with both tracers ([Roadmap](Roadmap), [Results: step 2](Results#step-2-first-image-and-first-timing-of-lucy)).

## One frame, step by step

[`FramePipeline.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/FramePipeline.cpp) runs these steps. Steps marked **timed** are measured with timestamp queries.

1. **Camera.** The CPU computes the camera position: from the mouse in the window, or from a fixed orbit in the benchmark. Code: [`ControlPanel.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/ControlPanel.cpp), [`Camera.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/core/Camera.cpp).
2. **Make the rays (timed).** One GPU thread per pixel writes one [ray](Ray-Tracing-Basics#ray) of 32 bytes into the ray buffer: about 66 MB per frame at 1920 × 1080. Code: [`camera_rays.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/workloads/shaders/camera_rays.slang).
3. **Barrier.** The next step waits until all rays are written ([Vulkan terms](GPU-and-Hardware-RT#vulkan-terms)).
4. **Trace (timed).** The active tracer reads the rays and writes one [hit](Ray-Tracing-Basics#hit) of 16 bytes per ray. This is the only step that differs between tracers, and the number the thesis is about. See [Tracer socket](#tracer-socket).
5. **Barrier.** The next step waits until all hits are written.
6. **Shade (timed, window only).** Each hit becomes a color. The keys 1 to 5 select the view: lit with the stored normal, distance, object id, stored normal, lit with the voxel face. The keys 6 to 9, 0, - and = show the [work counters](Measuring#work-counters). For these views the tracer runs its counting variant, so the trace time of such a frame is not a result. Code: [`shade.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/resolve/shaders/shade.slang), [`shade_work.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/resolve/shaders/shade_work.slang).
7. **Show (window only).** Copy the image to the window, draw the control panel (Dear ImGui) on top, and present it. Code: [`Presenter.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/Presenter.cpp), [`Gui.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/Gui.cpp).

The benchmark runs steps 1 to 5 only. The option `--screenshot` runs steps 1 to 6 once and writes the image to a PNG file.

## Tracer socket

The tracer socket is the one C++ interface that every tracer implements: `ITracer` in [`Tracer.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracing/include/thesis/tracing/Tracer.h). Its rule: **a list of rays goes in, a list of hits comes out.**

```cpp
class ITracer {
    virtual PrepareReport prepare(const GpuScene& scene) = 0;           // build the search structure once
    virtual void trace(VkCommandBuffer cmd, const RayBatch& batch) = 0; // rays in, hits out
    virtual std::uint64_t memoryBytes() const = 0;                     // for memory tables
    virtual bool findsHits() const { return true; }                    // false only for the null baseline

    // For diagnosis, never timed: the same search, and the work of each ray goes to `work`.
    virtual bool countsWork() const { return false; }
    virtual void traceCounting(VkCommandBuffer cmd, const RayBatch& batch, const WorkOutput& work);
    virtual bool countsStructureSteps() const { return countsWork(); } // false for hardware: the GPU hides its BVH walk

    // For the window: what people read, and the search structure as plain shapes.
    virtual TracerText text() const = 0;
    virtual std::unique_ptr<IStructureDiagram> diagram(const DiagramInput& input) const { return nullptr; }
};
```

The window never asks for a tracer by name. Each tracer answers these questions about itself, so a new tracer appears in the window, the benchmark and the tests without a change to their code. The test `architecture_check` fails if a tracer or encoding name is written in code outside the plugin's own folder ([`ARCHITECTURE.md`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/ARCHITECTURE.md)).

Why one socket:

- All tracers get the same rays and are timed the same way, so a speed difference comes only from the tracer.
- All tracers call the same primitive test: the [slab test](Ray-Tracing-Basics#aabb-and-slab-test) for a box, the [brick test](The-2012-Format#brick-test) for a voxel brick. So a speed difference comes only from the search structure, which is [the thesis question](Home#the-thesis-question).
- The [correctness checks](Measuring#correctness-checks) run on every tracer without extra code.

`prepare` returns the cost of the search structure: the build time on the GPU, the build time on the CPU, and the memory. The hardware tracer builds its BVH on the GPU. The software tracers build their structures on the CPU.

Known limit: `trace` takes a Vulkan command buffer. An OptiX tracer runs on CUDA, so the socket must change before an OptiX tracer is built ([Roadmap](Roadmap) step 5).

## Tracers

Each tracer plugs into the tracer socket and lives in its own folder under [`src/tracers`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/tree/main/Renderer/src/tracers).

| Name | What it does | Shader |
|---|---|---|
| `hardware` | Builds a [BLAS and TLAS](GPU-and-Hardware-RT#blas-and-tlas) and walks them with ray queries ([Hardware ray tracing](GPU-and-Hardware-RT#hardware-ray-tracing)). | [`trace_hardware.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/hardware/shaders/trace_hardware.slang) |
| `software_grid` | Walks its own uniform grid over the boxes of the primitives, in a compute shader ([Grid tracer](Software-Tracers#grid-tracer)). | [`trace_software_grid.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software_grid/shaders/trace_software_grid.slang) |
| `software_octree` | Walks its own sparse octree ([Octree tracer](Software-Tracers#octree-tracer)). | [`trace_software_octree.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software_octree/shaders/trace_software_octree.slang) |
| `software_bvh` | Walks its own binary BVH, built with the binned SAH on the CPU ([BVH tracer](Software-Tracers#bvh-tracer)). | [`trace_software_bvh.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software_bvh/shaders/trace_software_bvh.slang) |
| `null` | Reads each ray and writes "no hit". Its time is the fixed cost that every tracer pays ([null tracer](Measuring#decision-null-tracer-as-floor)). | [`trace_null.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/null/shaders/trace_null.slang) |

All tracers that find hits call the same primitive test for each candidate primitive. For a voxel model that is the brick test. Each also has a counting variant for the [work counters](Measuring#work-counters) and the [ray log](Measuring#ray-inspector). The shared part of every tracer (its bindings, and loading the timed or the counting variant of its shader) is `tracing::TraceKernels` ([`TraceKernels.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracing/TraceKernels.cpp)), so a tracer names only its own buffers.

Planned: a ray tracing pipeline tracer and an OptiX tracer, both in step 5 ([decision](GPU-and-Hardware-RT#decision-pipeline-tracer-in-step-5)).

`thesis_renderer.exe --list-tracers` prints the tracers in the build. To add one, see [Plug-in system](#plug-in-system).

## Encoding socket

The encoding socket is the interface `IEncoding`. An encoding turns a voxel model (the output of [voxelization](The-2012-Format#voxelization)) into the buffers that the GPU reads, and it can turn those buffers back into the voxel model.

The socket has one rule: decoding the encoded data gives back the input voxels exactly. A test checks this for every encoding on several models. The tool `thesis_model report` checks it for a whole model.

An encoding provides:

- `encode`: voxel model in, scene out. The scene has one primitive for each [brick](The-2012-Format#brick): a box around the filled voxels of the brick, plus the buffers of the encoding. The scene also names the grid of the bricks, as a hint for a tracer that builds its own structure.
- `decode`: scene in, voxel model out. It uses only the buffers.
- `analyze`: extra numbers for reports that are too slow for every `encode`.
- A name. The name is also the primitive kind: the folder `shaders/primitives/<name>/` holds the shader code that reads the buffers ([decision](#decision-primitive-kinds-at-compile-time)).
- `settings`: the design choices that make the encoding, as (setting, value) pairs for people, for example ("Layout", "inline") and ("Mipmap", "on"). No two encodings have the same list ([decision](#decision-encodings-shown-by-their-settings)).
- `skipsEmptySpace` and `skippingTwin`: whether the brick test skips empty space, and the encoding with the same bricks and skipping the other way. The fixed-view comparison uses them.

The encodings today are `brick2012_inline` (the attributes next to the heights, as in the paper) and `brick2012_split` (the attributes in their own buffer), each without and with the [min/max mipmap](The-2012-Format#minmax-mipmap): four encodings, settings Layout inline/split and Mipmap off/on. Their bits are in [Bit layouts](The-2012-Format#bit-layouts). The shader code of all four runs the same brick test; each layout adds four small functions that say where its bits are.

How the renderer uses it: the renderer reads a voxel file and keeps the voxel model in memory. It encodes the model with the selected encoding and uploads the buffers. In the window, one switch per setting (built by `EncodingChoices` from the lists of `settings`) or the key E selects another encoding. The renderer then builds the new scene on a worker thread, frees the old buffers, uploads the new ones and builds the search structures again. The Memory tab shows the size of each buffer and the bits for each voxel of each encoding at the current brick size.

A new encoding is a plug-in, like a tracer. The test, the report tool, the benchmark and the panel find it through the registry.

Code: [`Encoding.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/encoding/include/thesis/encoding/Encoding.h) (the socket), [`Brick2012Encoding.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/encodings/brick2012/Brick2012Encoding.cpp) (both layouts), [`SceneSetup.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/SceneSetup.cpp) (where the renderer encodes), [`TestEncodings.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestEncodings.cpp) (the tests).

## Plug-in system

The renderer has extension points (sockets), one for each thing the thesis changes. A new implementation plugs in without a change to existing code.

| Socket | What varies | Where |
|---|---|---|
| Tracer | How rays find what they hit | [Tracer socket](#tracer-socket), [`Tracer.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracing/include/thesis/tracing/Tracer.h) |
| Encoding | How the voxels are stored on the GPU | [Encoding socket](#encoding-socket) |
| Primitive kind | What is inside each box, and the code that intersects it | [`shaders/primitives/<kind>/primitive.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/tree/main/Renderer/shaders/primitives) |
| Metric sink | Where measurements go: Tracy live view, JSON results file | [`MetricSink.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/metrics/include/thesis/metrics/MetricSink.h) |

**Add a tracer:**

1. Add a folder `src/tracers/<name>/` with an `ITracer` implementation and its shader.
2. In its `CMakeLists.txt`, call `thesis_register_plugin(SOCKET TRACER ...)`.
3. Add `add_subdirectory(<name>)` to `src/tracers/CMakeLists.txt`.

At build time, [`ThesisPlugins.cmake`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/cmake/ThesisPlugins.cmake) writes a C++ file that registers every tracer by name ([decision](#decision-plug-ins-registered-by-cmake)). The correctness checks pick up the new tracer by themselves.

**Add a primitive kind:**

1. Add `shaders/primitives/<kind>/primitive.slang`. It must follow the contract that the comments in the `box` kind describe: two functions, `intersectPrimitive` and `primitiveAttributes`.
2. Add the kind to `THESIS_PRIMITIVE_KINDS`.

Each tracer is then compiled once for each kind. The data of the kind goes in `core::Scene::primitiveData` (bindings 9 to 15); tracers pass these buffers through without knowing what is in them. The two layouts of the 2012 brick are two kinds ([decision](#decision-primitive-kinds-at-compile-time)).

**Libraries enforce the direction.** Each folder in `src/` is its own library and can only include headers of the libraries it links. `core` knows nothing about Vulkan, tracers know only the socket, and only `app` knows everything ([Code map](#code-map)).

## Code map

All paths are under [`Renderer/`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/tree/main/Renderer).

| Folder | Job | May use |
|---|---|---|
| `src/core` | Data types, scene, camera, statistics, registry | nothing (glm) |
| `src/mesh` | Triangle mesh, PLY reader | miniply |
| `src/voxel` | Voxel model, voxelizer, voxel file ([Voxelization](The-2012-Format#voxelization)), regrouping into another brick size | mesh |
| `src/encoding` | The [encoding socket](#encoding-socket) | core, voxel |
| `src/encodings/*` | One folder per encoding (`brick2012`: [both layouts](The-2012-Format#bit-layouts), each with and without the [min/max mipmap](The-2012-Format#minmax-mipmap)) | encoding |
| `src/tools/model` | The tool `thesis_model`: voxelize a mesh, report on the encodings | encodings, metrics |
| `src/gpu` | Thin Vulkan layer: device, buffers, kernels, timers ([Vulkan terms](GPU-and-Hardware-RT#vulkan-terms)) | Vulkan, vk-bootstrap, VMA, Tracy |
| `src/tracing` | The [tracer socket](#tracer-socket), ray and hit lists, GPU scene, the shared part of every tracer (`TraceKernels`), the [ray log](Measuring#ray-inspector) buffer | core, gpu |
| `src/tracers/*` | One folder per [tracer](#tracers), with its shader and its search structure | tracing |
| `src/workloads` | Ray generators (camera rays now, shadow rays later) | tracing |
| `src/resolve` | Hits to colors | tracing |
| `src/metrics` | Where numbers go: Tracy, JSON results, system state | core |
| `src/app` | Window with docked areas (`ControlPanel*.cpp`: settings, [inspector](Measuring#ray-inspector), measurements, status bar), presenter, benchmark, screenshot, the command line and [Copy as command](Measuring#reproducing-a-frame) (`CommandLine`, `WindowCommand`), [frame pipeline](#one-frame-step-by-step) | everything |
| `shared` | Headers that both C++ and shaders include (binding slots, bits of the brick format, bits of a hit, octree and BVH nodes, the ray log) | |
| `shaders/common` | Shader code that several shaders share: formats (`types.slang`), the [brick test](The-2012-Format#brick-test) (`brick2012.slang`), the two bit layouts (`brick2012_inline.slang`, `brick2012_split.slang`), the stored mipmap (`brick2012_mipmap.slang`), the closest hit of a ray (`closest.slang`), the [work counters](Measuring#work-counters) and the ray log (`work.slang`), normals | |
| `shaders/primitives/<kind>` | What is inside a primitive's box. For a brick layout: where its bits are | |
| `tests` | [Correctness checks](Measuring#correctness-checks) | |
| `scripts` | The [benchmark runner](Measuring#benchmark-runner) and its plans | |
| `cmake` | Build helpers: plug-in registration, shader compilation, formatting, git info | |

**Reading order.** Start with the data, then the GPU programs, then the C++ that drives them. Leave `src/gpu` for last.

1. [`README.md`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/README.md): build and run commands.
2. [`GpuTypes.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/core/include/thesis/core/GpuTypes.h): a ray, a hit and a box, byte by byte.
3. [`types.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/types.slang): the same three, as the GPU sees them.
4. [`Bindings.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shared/include/thesis/shared/Bindings.h): the numbered slots.
5. [`primitive.slang` (box)](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/primitives/box/primitive.slang): the slab test.
6. [`closest.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/closest.slang): what every tracer does with a candidate primitive.
7. [`brick2012.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/brick2012.slang): the brick test. Read it with [`Brick2012.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shared/include/thesis/shared/Brick2012.h).
8. [`trace_software_grid.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software_grid/shaders/trace_software_grid.slang): the walk through the uniform grid. The octree and the BVH tracer have the same form.
9. [`trace_hardware.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/hardware/shaders/trace_hardware.slang): the ray query loop ([Ray query or pipeline](GPU-and-Hardware-RT#ray-query-or-ray-tracing-pipeline)).
10. [`HardwareTracer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/hardware/HardwareTracer.cpp): building the BLAS and TLAS.
11. [`Tracer.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracing/include/thesis/tracing/Tracer.h): the socket.
12. [`FramePipeline.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/FramePipeline.cpp): one frame.
13. [`Benchmark.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/Benchmark.cpp): the benchmark protocol.
14. [`TestAgreement.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestAgreement.cpp): how correctness is checked.
15. [`Interactive.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/Interactive.cpp): the window loop; it connects Window, Presenter, Gui and ControlPanel.
16. `src/gpu/Context.cpp`, `ComputeKernel.cpp`, `GpuTimer.cpp`: the Vulkan layer.

## Decisions

### Decision: plug-ins registered by CMake

Status: accepted · Date: 2026-11-10

**Context.** New tracers must plug in without a change to existing code. The program needs a list of all tracers, by name.

**Decision.** Each tracer folder calls `thesis_register_plugin(...)` in its `CMakeLists.txt`. At build time, `ThesisPlugins.cmake` writes a C++ file that calls the registration function of each tracer.

**Rejected:**

- *Static self-registration* (a global object in each tracer file that registers it at start-up). The linker removes object files from static libraries if nothing refers to them, so a tracer can disappear without an error. The start-up order of globals is also not defined.
- *A hand-written list* in `main.cpp`. Each new tracer would change existing code.

**Consequences.** Adding a tracer is one new folder and one line in `src/tracers/CMakeLists.txt`. The registration is explicit code that a debugger can step through.

### Decision: primitive kinds at compile time

Status: accepted · Date: 2026-11-10

**Context.** Every tracer must call the same primitive test: the box slab test, or the brick test. The tracer shaders must not know which kind they trace.

**Decision.** Each primitive kind is a Slang module `shaders/primitives/<kind>/primitive.slang`. A tracer shader says `import primitive;`, and the build compiles each tracer once per kind, with that kind's folder on the include path. The kind's data goes in `core::Scene::primitiveData` (bindings 9 to 15), which tracers pass through without reading.

Since step 2, a kind provides two functions. `intersectPrimitive` finds the hit of a ray in one primitive. `primitiveAttributes` reads what the kind stores for the hit point, and a tracer calls it once for each ray ([decision](The-2012-Format#decision-normal-read-once-per-ray)). The comments in [`box/primitive.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/primitives/box/primitive.slang) describe both.

**Rejected:**

- *A runtime switch* in the shader over all kinds. It adds a branch and registers to every tracer, which changes the timing that we measure.
- *A copy of each tracer per kind.* Code would drift apart.

**Consequences:**

- Adding the 2012 brick was a new folder, not a change to the tracers.
- The number of compiled shaders is tracers × kinds × 2. The second copy of each is the counting variant ([Work counters](Measuring#work-counters)).

### Decision: encodings shown by their settings

Status: accepted · Date: 2026-11-21

**Context.** The window offered four combined names (`brick2012_inline`, `_split`, `_inline_mip`, `_split_mip`). The two things the thesis varies, the memory layout and the mipmap, were hidden inside a name, and the app must not name an encoding ([plug-in system](#plug-in-system)).

**Decision.** Each encoding describes itself with `IEncoding::settings()`, a list of (setting, value) pairs. `encoding::EncodingChoices` collects the lists of all registered encodings, builds one switch per setting, and picks the encoding that has the chosen value and keeps as many of the other settings as it can. The window shows the switches; the encoding name appears only in tooltips and commands. Tests check that no two encodings have the same settings, that an encoding and its skipping twin differ in exactly one setting, and that the switches reach every encoding.

**Rejected:**

- *Read the settings from the name* (a `_mip` suffix). It ties the app to one naming scheme of one plug-in.
- *A fixed Layout and Mipmap control in the app.* A new encoding with another setting would need a change to the app.

**Consequences.** A new encoding with a new setting (for example a third layout) gets its switch in the window without a change to the app.

### Decision: docked window layout

Status: accepted · Date: 2026-11-21

**Context.** The window had one floating panel with three tabs. Settings, explanations and measurements were mixed, the same idea had two names ("search method", "tracer"), and the panel code was one file of about 1,760 lines.

**Decision.** Dear ImGui docking (vcpkg feature `docking-experimental`): Settings left, in the order a ray meets them (Scene, Encoding, Rays, Search, Output); the image in the middle, in the empty central node, with its colour bar on it; the Inspector right; Measurements under the image; a status bar under everything. The presenter draws the image into the central node, and picking and overlays use the same rectangle. One file per window. One name per idea, labels with values and units, explanations only in `(?)` tooltips. A plain tool style: neutral greys, square corners, colour only for the selection, problems and the highlight of a ray.

**Rejected:**

- *Plain windows placed by code each frame.* No dependency change, but the user cannot resize or move the areas.
- *A layout saved in an `.ini` file.* The layout is built in code at each start, so every run looks the same.

**Consequences.** The screenshots of the renderer did not change by one byte; only the window around them did.
