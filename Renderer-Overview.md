# Renderer overview

The renderer is the test bench for the thesis. It is in the folder [`Renderer`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/tree/main/Renderer) of the repository. It is written in C++20 with Vulkan ([Vulkan terms](Vulkan-Terms)) and Slang shaders ([GPU execution](GPU-Execution)).

## What it does

```
EVERY FRAME
  camera rays -> [ TRACER SOCKET ] -> hits -> shading -> screen
                   |- hardware   Vulkan ray queries walk a GPU-built BVH
                   |- software   compute shader, our own search structure
                   |- null       baseline: moves rays and hits, searches nothing
                   '- (later)    OptiX, ray tracing pipeline, ...
```

Each stage is timed on the GPU with [timestamp queries](Timestamp-Query).

- [Data flow](Data-Flow): nine diagrams of how data moves through the whole project.
- [One frame, step by step](Frame-Pipeline): what happens in each frame.
- [Tracer socket](Tracer-Socket): the one rule all tracers follow (rays in, hits out).
- [Tracers](Tracers): the tracers that exist.
- [Plug-in system](Plugin-System): how tracers, primitive kinds and metric outputs are added.
- [Correctness checks](Correctness-Checks): how we know the tracers give the same answers.
- [Benchmark protocol](Benchmark-Protocol): how we measure.
- [Code map](Code-Map): which folder does what, and a reading order.
- [Build and run](Build-and-Run).

## Two modes

- **Window:** shows the scene. Drag to orbit, Tab switches the tracer, E switches the encoding, keys 1 to 9 switch the view.
- **Benchmark** (`--benchmark`): no window. Runs the [benchmark protocol](Benchmark-Protocol) and writes one results file per tracer.

## State

Step 2 is done: the renderer shows a voxel model in the 2012 format with both tracers. See [Roadmap](Roadmap) and [Step 2 result](Result-Step2-Lucy-First-Timing).
