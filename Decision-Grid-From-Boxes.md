# Decision: the software tracer builds its grid from the boxes

Status: accepted for step 2. Step 3 compares it with other structures.
Date: 2026-11-16

## Context

Until step 2 the software tracer tested every primitive for every ray. It refused scenes with more than 30,000 primitives, and Lucy at 8192 voxels has 93,970 [bricks](Brick). The software tracer needed its first [acceleration structure](Acceleration-Structure).

The hardware tracer builds its [BVH](BVH) from one input: the list of the boxes of the primitives. It knows nothing about the encoding.

## Decision

The software tracer builds a [uniform grid](DDA) from the same list of boxes. Each cell lists the primitives whose boxes touch it. The ray walks the cells with a 3D DDA and tests the primitives of each cell. The search ends when the closest hit lies inside the cells that the ray visited.

A scene can carry one hint: a regular grid in which every primitive lies inside one cell. An encoded voxel model sets it to the grid of the bricks. With the hint, the grid of the tracer is the grid of the bricks, and a cell holds zero or one brick. Without the hint, the tracer makes about four cells for each primitive, and a primitive can be in several cells.

The grid is built on the CPU when the scene is loaded. The build time and the memory go into the results file.

Code: [`UniformGrid.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software/UniformGrid.cpp), [`trace_software.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software/shaders/trace_software.slang).

## Rejected options

- **A grid that reads the brick table directly.** Each cell would hold a brick index, with no list. It is a little smaller and saves one memory read for each cell. But it ties the software tracer to the 2012 format, and the tracer would not work on the box scene. It stays a candidate for one row of the step 3 ablation.
- **A grid built on the GPU.** The scenes are static, and the CPU build takes milliseconds. It is not worth the code now.
- **An octree or a BVH of our own as the first structure.** Step 3 exists to compare structures. Step 2 needs the simplest structure that makes the software tracer usable.

## Consequences

- The software tracer works on every scene, and the limit of 30,000 primitives is gone.
- The software tracer knows the boxes and the hint. The hint tells it the size of the bricks, which the hardware tracer is not told.
- An empty cell still costs one step of the walk. On Lucy most cells are empty. This is what a hierarchy (step 3) removes.
- The tracer socket did not change. The grid is private to the software tracer.
