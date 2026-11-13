# Bounding volume hierarchy (BVH)

A BVH is a tree of boxes. Each leaf holds one object and its [AABB](Slab-Test). Each inner node holds an AABB that encloses all boxes below it.

To trace a [ray](Ray), start at the root. If the ray misses a node's box, skip the whole subtree below it. If it hits, visit the children. Only the leaves that remain need the real intersection test. For well-built trees, a ray visits about `log(objects)` nodes.

Since 2018, NVIDIA GPUs have RT cores: circuits that walk a BVH. The program does not build the tree by hand; it gives the GPU a list of boxes and the driver builds the tree. See [Hardware ray tracing](Hardware-Ray-Tracing).

In the thesis, one leaf box holds one [brick](Brick) (step 2). Step 3 tries other box sizes ([Roadmap](Roadmap)).

Related: [Acceleration structure](Acceleration-Structure), [BLAS and TLAS](BLAS-and-TLAS).
