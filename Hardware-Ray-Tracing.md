# Hardware ray tracing

The RTX 4070 has **RT cores**: circuits that walk a [BVH](BVH) and test rays against its boxes. The program gives the GPU a list of boxes, and the driver builds the tree. In Vulkan the tree is called an acceleration structure and has two levels: [BLAS and TLAS](BLAS-and-TLAS).

The hardware can test rays against triangles by itself. For any other kind of object, a **procedural primitive**, it knows only the bounding [AABB](Slab-Test). When a ray enters such a box, the hardware gives the box to our code as a **candidate**, and our code decides if and where the ray hits the object inside.

This is exactly the thesis setup: the GPU does the coarse search over boxes, and our code finds the hit inside a [brick](Brick).

Vulkan offers two ways to run our code for each candidate: see [Ray query vs ray tracing pipeline](Ray-Query-vs-Pipeline). We use ray queries ([decision](Decision-Ray-Queries)).

## In the code

- BVH build: `HardwareTracer::prepare()` in [`HardwareTracer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/hardware/HardwareTracer.cpp). For the 382 boxes of step 0, the build takes about 0.1 ms.
- Traversal loop: [`trace_hardware.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/hardware/shaders/trace_hardware.slang).
