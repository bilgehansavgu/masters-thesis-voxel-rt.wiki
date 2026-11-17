# Ray tracing basics

This page explains the ray tracing ideas that the rest of the wiki uses: what a ray and a hit are, why a search structure is needed, and the three kinds of search structure that the thesis uses.

Thesis chapter: background.

**On this page:** [Ray](#ray) · [Hit](#hit) · [Ray casting](#ray-casting) · [AABB and slab test](#aabb-and-slab-test) · [Acceleration structure](#acceleration-structure) · [BVH](#bvh) · [Uniform grid and DDA](#uniform-grid-and-dda) · [Octree](#octree)

## Ray

A ray is a start point (the origin) and a direction. Each point on the ray is `origin + t × direction`. The number `t` is the distance along the ray, if the direction has length 1.

Each ray also has `tMin` and `tMax`: the nearest and the farthest distance that count. A hit outside this range is ignored.

In the code, a ray takes 32 bytes. The same layout exists twice, once for C++ and once for the shaders, and a test checks that both agree ([Correctness checks](Measuring#correctness-checks)):

- C++: [`GpuTypes.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/core/include/thesis/core/GpuTypes.h)
- Slang: [`types.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/types.slang)

Camera rays are made by [`camera_rays.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/workloads/shaders/camera_rays.slang), one per pixel. See [One frame, step by step](Renderer-Architecture#one-frame-step-by-step).

## Hit

A hit is the answer that a tracer gives for one ray. It has four parts:

- **Primitive:** which object the ray met first. For a voxel model, the object is a [brick](The-2012-Format#brick).
- **Distance `t`:** how far along the ray the object is.
- **Face:** which side of the object the ray entered through. For a voxel model, it is the side of the voxel cube.
- **Attributes:** what the primitive kind stores for the hit point. For a voxel model, it is the stored normal of the voxel ([Voxel attributes](The-2012-Format#voxel-attributes)). The tracer reads it once for each ray ([decision](The-2012-Format#decision-normal-read-once-per-ray)).

If the ray meets nothing between `tMin` and `tMax`, the result is a miss.

The renderer stores a hit in 16 bytes ([`GpuTypes.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/core/include/thesis/core/GpuTypes.h)). All tracers must return the same hits for the same rays; the agreement test checks this ([Correctness checks](Measuring#correctness-checks)).

## Ray casting

Ray casting makes an image by sending one ray from the camera through each pixel and finding the first object it hits (the closest hit). The pixel gets a color from that hit. Ray tracing is the wider term: it also sends more rays from the hit points, for example shadow rays toward a light.

Ray casting is expensive without a search structure. At 1920 × 1080 there are 2,073,600 rays per frame. The step 0 scene has 382 boxes, so a test of each ray against each box is about 792 million tests per frame. A voxel model has millions of pieces, so this brute-force method costs `O(rays × primitives)` and is far too slow. An [acceleration structure](#acceleration-structure) brings the cost down to about `O(rays × log primitives)`.

## AABB and slab test

An **axis-aligned bounding box (AABB)** is a box whose sides are parallel to the x, y and z axes. Two corners describe it: the minimum and the maximum point.

The **slab test** (Kay and Kajiya) finds where a ray enters and leaves an AABB. An AABB is the region where three slabs overlap: an x-range, a y-range and a z-range.

1. For each axis, compute the distances `t` at which the ray crosses the two planes of the slab.
2. The entry distance `tNear` is the largest of the three entry distances.
3. The exit distance `tFar` is the smallest of the three exit distances.
4. The ray hits the box if `tNear <= tFar` and the range overlaps `[tMin, tMax]`.

The axis that gave `tNear` tells which side the ray entered through: the face of the hit.

Code: [`shaders/primitives/box/primitive.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/primitives/box/primitive.slang) holds the whole test. All tracers call it for a box scene, so they share one intersection test ([Tracer socket](Renderer-Architecture#tracer-socket)).

Edge case still open: a ray parallel to an axis that starts exactly on a slab plane gives `0 × ∞ = NaN`. Camera rays do not hit this case. Shadow rays in step 5 may.

## Acceleration structure

An acceleration structure is an index over the objects of a scene. It lets a ray skip the objects that it cannot hit, so the program tests only a few objects for each ray instead of all of them.

Common kinds:

- [BVH](#bvh): boxes inside boxes. The GPU's ray tracing hardware walks this kind.
- [Uniform grid](#uniform-grid-and-dda): the space is cut into equal cells; the ray visits cells in order.
- [Octree](#octree): a tree where each node splits its cube into eight smaller cubes.

The thesis compares the GPU's own BVH (hardware tracer) with structures we write ourselves ([Software tracers](Software-Tracers)). Vulkan uses the name "acceleration structure" for its BVH ([BLAS and TLAS](GPU-and-Hardware-RT#blas-and-tlas)).

## BVH

A bounding volume hierarchy (BVH) is a tree of boxes. Each leaf holds one object and its AABB. Each inner node holds an AABB that encloses all boxes below it.

To trace a ray, start at the root. If the ray misses a node's box, skip the whole subtree below it. If it hits, visit the children. Only the leaves that remain need the real intersection test. For well-built trees, a ray visits about `log(objects)` nodes.

Since 2018, NVIDIA GPUs have RT cores: circuits that walk a BVH. The program does not build the tree by hand; it gives the GPU a list of boxes and the driver builds the tree ([Hardware ray tracing](GPU-and-Hardware-RT#hardware-ray-tracing)).

In the thesis, one leaf box holds one brick. Step 3 tries other box sizes ([Roadmap](Roadmap)). Step 3 also adds a BVH of our own, walked in shader code ([BVH tracer](Software-Tracers#bvh-tracer)).

## Uniform grid and DDA

A **uniform grid** cuts space into cells of the same size. Each cell lists the objects inside it.

A **DDA** (digital differential analyzer) walks a ray through a grid one cell at a time, in the order the ray enters them. For each axis, it keeps the distance `t` to the next cell border. In each step it moves across the nearest border. The method of [Amanatides and Woo 1987](Related-Work#amanatides-and-woo-1987) needs only additions and comparisons per step. The ray can stop at the first cell that has a hit, because all later cells are farther away.

Uses in the thesis:

- Inside a brick: the ray walks the [primary grid](The-2012-Format#primary-grid) cell by cell, in two axes ([Brick test](The-2012-Format#brick-test)).
- Over the bricks: the grid tracer walks a uniform grid over the boxes of the bricks, in three axes ([Grid tracer](Software-Tracers#grid-tracer)).

A uniform grid has no way to skip empty space. The ray takes one step for each cell on its way, also for an empty cell. The grid over Lucy at 8192 voxels has 150 × 256 × 86 cells, and most of them are empty ([Results: step 2](Results#step-2-first-image-and-first-timing-of-lucy)).

## Octree

An octree is a tree where each node is a cube, and each inner node splits its cube into eight equal smaller cubes. Empty cubes are not split, so large empty regions cost one node.

A ray walks the tree from the root and visits only the children it passes through, in front-to-back order. The classic GPU voxel octree is [Laine and Karras 2010](Related-Work#laine-and-karras-2010). The 2012 paper uses an octree over its bricks.

In the thesis, an octree over bricks is one of the step 3 software tracers ([Octree tracer](Software-Tracers#octree-tracer)).
