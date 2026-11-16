# Tracers

Each tracer plugs into the [tracer socket](Tracer-Socket) and lives in its own folder under [`src/tracers`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/tree/main/Renderer/src/tracers).

| Name | What it does | Shader |
|---|---|---|
| `software` | Walks its own [uniform grid](DDA) over the boxes of the primitives, in a compute shader ([decision](Decision-Grid-From-Boxes)). Step 3 compares the grid with better structures. | [`trace_software.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software/shaders/trace_software.slang) |
| `hardware` | Builds a [BLAS and TLAS](BLAS-and-TLAS) and walks them with ray queries ([Hardware ray tracing](Hardware-Ray-Tracing)). | [`trace_hardware.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/hardware/shaders/trace_hardware.slang) |
| `null` | Reads each ray and writes "no hit". Its time is the fixed cost that every tracer pays. See [Null tracer as a baseline](Decision-Null-Tracer). | [`trace_null.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/null/shaders/trace_null.slang) |

Both `software` and `hardware` call the same primitive test for each candidate primitive. For a voxel model that is the [brick test](Brick-Test). Both also have a counting variant for the [work counters](Work-Counters).

Planned: a ray tracing pipeline tracer (step 3) and an OptiX tracer (step 5). See [Roadmap](Roadmap).

`thesis_renderer.exe --list-tracers` prints the tracers in the build. To add one, see [Plug-in system](Plugin-System).
