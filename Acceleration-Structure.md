# Acceleration structure

An acceleration structure is an index over the objects of a scene. It lets a [ray](Ray) skip the objects that it cannot hit, so the program tests only a few objects for each ray instead of all of them (see [Ray casting](Ray-Casting) for the cost).

Common kinds:

- [BVH](BVH): boxes inside boxes. The GPU's ray tracing hardware walks this kind.
- [Uniform grid](DDA): the space is cut into equal cells; the ray visits cells in order.
- [Octree](Octree): a tree where each node splits its cube into eight smaller cubes.

The thesis compares the GPU's own BVH (hardware tracer) with a structure we write ourselves (software tracer). See [Thesis question](Thesis-Question).

Vulkan uses the name "acceleration structure" for its BVH: see [BLAS and TLAS](BLAS-and-TLAS).
