# Axis-aligned bounding box and slab test

An **axis-aligned bounding box (AABB)** is a box whose sides are parallel to the x, y and z axes. Two corners describe it: the minimum and the maximum point.

The **slab test** (Kay and Kajiya) finds where a [ray](Ray) enters and leaves an AABB. An AABB is the region where three slabs overlap: an x-range, a y-range and a z-range.

1. For each axis, compute the distances `t` at which the ray crosses the two planes of the slab.
2. The entry distance `tNear` is the largest of the three entry distances.
3. The exit distance `tFar` is the smallest of the three exit distances.
4. The ray hits the box if `tNear <= tFar` and the range overlaps `[tMin, tMax]`.

The axis that gave `tNear` tells which side the ray entered through: the face of the [hit](Hit).

## In the code

[`shaders/primitives/box/primitive.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/primitives/box/primitive.slang) holds the whole test. Both the software and the hardware tracer call it, so they share one intersection test (see [Tracer socket](Tracer-Socket)).

Edge case still open: a ray parallel to an axis that starts exactly on a slab plane gives `0 × ∞ = NaN`. Camera rays do not hit this case. Shadow rays in step 5 may.

Related: [BVH](BVH), which is built from AABBs.
