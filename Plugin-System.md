# Plug-in system

The renderer has three extension points (sockets), one for each thing the thesis changes. A new implementation plugs in without a change to existing code.

| Socket | What varies | Where |
|---|---|---|
| Tracer | How rays find what they hit | [Tracer socket](Tracer-Socket), [`Tracer.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracing/include/thesis/tracing/Tracer.h) |
| Primitive kind | What is inside each box, and the code that intersects it | [`shaders/primitives/<kind>/primitive.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/tree/main/Renderer/shaders/primitives) |
| Metric sink | Where measurements go: Tracy live view, JSON results file | [`MetricSink.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/metrics/include/thesis/metrics/MetricSink.h) |

## Add a tracer

1. Add a folder `src/tracers/<name>/` with an `ITracer` implementation and its shader.
2. In its `CMakeLists.txt`, call `thesis_register_plugin(SOCKET TRACER ...)`.
3. Add `add_subdirectory(<name>)` to `src/tracers/CMakeLists.txt`.

At build time, [`ThesisPlugins.cmake`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/cmake/ThesisPlugins.cmake) writes a C++ file that registers every tracer by name. The [correctness checks](Correctness-Checks) pick up the new tracer by themselves. See [Plug-ins registered by CMake](Decision-CMake-Plugins).

## Add a primitive kind

1. Add `shaders/primitives/<kind>/primitive.slang`. It must follow the contract that the comments in the `box` kind describe: two functions, `intersectPrimitive` and `primitiveAttributes`.
2. Add the kind to `THESIS_PRIMITIVE_KINDS`.

Each tracer is then compiled once for each kind. The data of the kind goes in `core::Scene::primitiveData` (bindings 9 to 15); tracers pass these buffers through without knowing what is in them. The two layouts of the 2012 [brick](Brick) are two kinds. They share the [brick test](Brick-Test). See [Primitive kinds selected at shader compile time](Decision-Primitive-Kinds).

## Libraries enforce the direction

Each folder in `src/` is its own library and can only include headers of the libraries it links. `core` knows nothing about Vulkan, tracers know only the socket, and only `app` knows everything. See [Code map](Code-Map).
