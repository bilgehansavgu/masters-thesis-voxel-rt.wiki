# BLAS and TLAS

Vulkan builds its [BVH](BVH) in two levels:

- **Bottom-level acceleration structure (BLAS):** a BVH over the objects of one model. Its leaves are triangles or [AABBs](Slab-Test). In step 0 the leaves are the 382 boxes; later they will be [bricks](Brick).
- **Top-level acceleration structure (TLAS):** a list of instances. An instance is a BLAS with a position and orientation. One BLAS can appear many times without a copy of its data.

We use one TLAS with one instance that is not moved.

The leaf boxes must be in the format `VkAabbPositionsKHR`: six packed floats. See [The AABB layout bug](Lesson-Aabb-Layout).

Code: `HardwareTracer::prepare()` in [`HardwareTracer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/hardware/HardwareTracer.cpp).
