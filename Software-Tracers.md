# Software tracers

A software tracer finds the hits of rays with a search structure that we build ourselves and walk in a compute shader. The thesis compares these tracers with the hardware tracer, which walks the GPU's own [BVH](Ray-Tracing-Basics#bvh). All tracers run the same [brick test](The-2012-Format#brick-test), so a difference in speed comes from the search structure.

Thesis chapter: design and implementation.

> **State.** Step 2 built the grid tracer, then named `software`. Step 3 renamed it to `software_grid` and added `software_octree` and `software_bvh`. The step 3 ablation compares all three. Its clean run is still open ([Roadmap](Roadmap#step-3-make-each-tracer-as-fast-as-possible)). Each tracer counts its steps through its structure (structure steps), and the [ray inspector](Measuring#ray-inspector) lists them for one ray.

**On this page:** [Why three structures](#why-three-structures) · [Grid tracer](#grid-tracer) · [Octree tracer](#octree-tracer) · [BVH tracer](#bvh-tracer) · [Decisions](#decisions)

## Why three structures

- The **grid** is the simplest structure that works. It made the software tracer usable in step 2. It cannot skip empty space.
- The **octree** crosses empty space in a few steps. It is the structure that the 2012 paper uses for its own ray caster.
- The **BVH** is the same kind of structure as the one in the hardware. It separates two causes of a speed difference: the kind of structure, and the ray tracing hardware.

All three are built on the CPU from the same input that the GPU gets for its BVH: the list of the boxes of the primitives. None of them reads the 2012 format, so all of them also work on the box scene.

## Grid tracer

The grid tracer builds a [uniform grid](Ray-Tracing-Basics#uniform-grid-and-dda) from the boxes of the primitives. Each cell lists the primitives whose boxes touch it. The ray walks the cells with a 3D DDA and tests the primitives of each cell. The search ends when the closest hit lies inside the cells that the ray visited.

A scene can carry one hint: a regular grid in which every primitive lies inside one cell. An encoded voxel model sets it to the grid of the bricks. With the hint, the grid of the tracer is the grid of the bricks, and a cell holds zero or one brick. Without the hint, the tracer makes about four cells for each primitive, and a primitive can be in several cells.

The grid is built on the CPU when the scene is loaded. The build time and the memory go into the results file. The reasons are in the [decision](#decision-grid-from-boxes).

Code: [`UniformGrid.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software_grid/UniformGrid.cpp), [`trace_software_grid.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software_grid/shaders/trace_software_grid.slang). The grid has at most 2^26 cells; the tracer refuses a larger scene.

## Octree tracer

The tracer `software_octree` walks a sparse octree over the bricks. Sparse means that only the parts of space with a primitive get nodes.

The structure:

- The octree stands on the same cells as the uniform grid. Both tracers place a primitive into cells with the same code (`GridFrame`). For a voxel model, one cell holds one brick.
- The cells are extended to a cube of 2^depth cells along each side. The depth is at most 10, which gives 1,024 cells along each side.
- A tile is eight 32-bit words in a row: the eight children of one node. A word holds its kind in 2 bits and a payload in 30 bits.
- A word of the kind "empty" stands for a cube without any primitive, whatever its size.
- A word of the kind "interior" has children. Its payload is the number of their tile.
- A word of the kind "single" is one cell with one primitive. Its payload is the primitive.
- A word of the kind "list" is one cell with several primitives. Its payload is the start of the list in a second buffer.

The builder gives each primitive the Morton code of its cell. The Morton code of a cell is one number made of the bits of x, y and z in turns. The builder sorts the primitives by this code. After the sort, the primitives of each cube of the octree are in a row, and the builder fills the tiles from the top down.

The walk of one ray:

1. Go down from a node to the smallest node that holds the current cell.
2. If that node is a cell with primitives, test them.
3. Find where the ray leaves the cube of the node, and the cell on the far side.
4. Go on from the lowest node that holds both the old cell and the new cell.

For step 4 the shader keeps one tile number for each level, at most 10 numbers. The highest bit in which the two cell numbers differ gives the level of the shared node. The search ends when the closest hit lies inside the nodes that the ray visited.

The bits are written once, in [`Octree.h` (shared)](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shared/include/thesis/shared/Octree.h). Code: [`Octree.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software_octree/Octree.cpp), [`trace_software_octree.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software_octree/shaders/trace_software_octree.slang). The reasons are in the [decision](#decision-octree-design).

## BVH tracer

The tracer `software_bvh` builds a BVH on the CPU and walks it in a compute shader.

The tree:

- The tree is binary: an inner node has two children.
- A node takes 32 bytes: the box, the index of the first child, and the primitive of a leaf. Two nodes fill one 64-byte line of GPU memory.
- The two children of a node are next to each other in memory, so one index names both.
- A leaf holds one primitive. For a voxel model, that is one brick.

The builder is our own code. It builds the tree from the top down and uses the binned surface area heuristic (SAH). The SAH gives each possible cut of a set of primitives a cost: the surface area of each half times the number of primitives in it. A ray hits a box with a chance that grows with its surface area, so a low cost means few box tests. "Binned" means that the builder tries the cost at 16 positions along each axis, not at each primitive (Wald 2007, "On fast construction of SAH-based bounding volume hierarchies").

The walk starts at the root. At an inner node the ray tests the boxes of both children. It goes on with the child whose box it enters first. It puts the other child on a stack of 64 entries. At a leaf it runs the primitive test. It drops a node whose box begins behind the closest hit. The tracer refuses a scene whose tree is deeper than 64 levels.

Code: [`Bvh.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software_bvh/Bvh.cpp), [`trace_software_bvh.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software_bvh/shaders/trace_software_bvh.slang). The reasons are in the [decision](#decision-own-bvh-builder).

## Decisions

### Decision: grid from boxes

Status: accepted for step 2. Step 3 compares it with other structures. · Date: 2026-11-16

**Context.** Until step 2 the software tracer tested every primitive for every ray. It refused scenes with more than 30,000 primitives, and Lucy at 8192 voxels has 93,970 bricks. The software tracer needed its first [acceleration structure](Ray-Tracing-Basics#acceleration-structure). The hardware tracer builds its BVH from one input: the list of the boxes of the primitives. It knows nothing about the encoding.

**Decision.** The software tracer builds a uniform grid from the same list of boxes, with the optional hint of a brick grid ([Grid tracer](#grid-tracer)).

**Rejected:**

- *A grid that reads the brick table directly.* Each cell would hold a brick index, with no list. It is a little smaller and saves one memory read for each cell. But it ties the software tracer to the 2012 format, and the tracer would not work on the box scene. It stays a candidate for one row of the step 3 ablation.
- *A grid built on the GPU.* The scenes are static, and the CPU build takes milliseconds. It is not worth the code now.
- *An octree or a BVH of our own as the first structure.* Step 3 exists to compare structures. Step 2 needs the simplest structure that makes the software tracer usable.

**Consequences:**

- The software tracer works on every scene, and the limit of 30,000 primitives is gone.
- The software tracer knows the boxes and the hint. The hint tells it the size of the bricks, which the hardware tracer is not told.
- An empty cell still costs one step of the walk. On Lucy most cells are empty. This is what a hierarchy (step 3) removes.
- The [tracer socket](Renderer-Architecture#tracer-socket) did not change. The grid is private to the software tracer.

### Decision: octree design

Status: accepted · Date: 2026-11-16

**Context.** The uniform grid takes one step for each cell on the way of a ray, also for an empty cell. On Lucy at 8192 voxels most of the 150 × 256 × 86 cells are empty ([Results: step 2](Results#step-2-first-image-and-first-timing-of-lucy)). Step 3 of the [Roadmap](Roadmap) needs a structure of our own that crosses empty space in a few steps. [Reichl et al. 2012](Related-Work#reichl-et-al-2012) use an [octree](Ray-Tracing-Basics#octree) over the bricks for their own ray caster. So the octree is the structure of the paper.

**Decision.** A sparse octree over the cells of the grid, with 8-word tiles and a walk that keeps one tile number for each level ([Octree tracer](#octree-tracer)).

**Rejected:**

- *The walk of the paper.* The paper uses a stackless walk: it keeps nothing and starts at the root after each node. That walk reads one node for each level, for each node on the way of the ray. Our walk starts at the lowest shared node, which is most often one or two levels up. The cost is 10 numbers for each ray. We did not measure the walk of the paper.
- *An octree over single voxels.* [Laine and Karras 2010](Related-Work#laine-and-karras-2010) store the voxels themselves in the octree. That is another voxel format, not a search structure over the bricks of the 2012 format. It is a candidate for the baseline format of step 5.
- *An octree that reads the brick table.* A cell then holds a brick index and the tracer knows the 2012 format. The tracer does not work on the box scene then. The same reason is in [grid from boxes](#decision-grid-from-boxes).
- *A build on the GPU.* The scenes are static. The CPU build takes milliseconds.

**Consequences:**

- The memory and the build time follow the number of primitives, not the volume of the scene.
- A ray crosses an empty region in one step for each empty node, not one step for each cell.
- The octree has a limit of 1,024 cells along one axis. Lucy at 8192 voxels with bricks of 8 voxels has 600 × 1024 × 344 cells, which is at the limit.
- The grid tracer stays in the program. The octree tracer is compared with it in the ablation.
- The [work counter](Measuring#work-counters) "structure steps" counts the node words that a ray reads.

### Decision: own BVH builder

Status: accepted · Date: 2026-11-16

**Context.** The hardware tracer walks a BVH that the GPU builds. The grid and the octree are other kinds of structure. So a difference in speed between them and the hardware tracer has two possible causes: the kind of structure, or the ray tracing hardware. A BVH of our own, walked in plain shader code, separates the two. It is the same kind of structure as the one in the hardware. The two differ in who builds the tree and who walks it.

**Decision.** A binary BVH with 32-byte nodes, built on the CPU by our own binned SAH builder, walked with a stack in a compute shader ([BVH tracer](#bvh-tracer)).

**Rejected:**

- *Embree as the builder.* Embree is the ray tracing library of Intel, and its BVH builder is the usual reference. The package manager of the project (vcpkg) offers Embree 3.13.5 only, with the threading library TBB as a default part. Embree returns the tree through callbacks, so code that writes our node format is needed in each case. The binned SAH builder is a standard algorithm of about 150 lines. A large dependency for that amount of code is the wrong trade. The rule of the project is "a professional tool before own code". Here the own code is small, standard, and has tests.
- *A header-only BVH library.* The libraries `tinybvh` and `madmann91/bvh` are not in vcpkg. A copy of their code in the repository is a dependency without a package manager.
- *A builder on the GPU (LBVH).* An LBVH sorts the primitives by Morton code and builds the tree in parallel. The build is fast and the tree is worse. The scenes are static, and the build time is not the thesis question.
- *A compressed wide BVH (CWBVH, Ylitie et al. 2017).* A node has eight children and stores their boxes in 80 bytes. It is the known faster BVH for GPU code without ray tracing hardware. It needs much more code in the builder and in the walk. It stays a candidate for a later step.
- *The BVH of the GPU, read by our own shader.* The driver does not give its tree to the program.

**Consequences:**

- The ablation has a row that isolates the hardware: the same kind of structure, once walked by our shader and once by the ray tracing hardware.
- The comparison is not exact. The driver decides how it builds its tree, and its tree is most likely wider and compressed. The step 3 result must say what the row shows.
- The tests compare the tree with its rules: each primitive is in exactly one leaf, and each box encloses the boxes below it ([Correctness checks](Measuring#correctness-checks)).
- The software side is not at its best with a binary BVH. The CWBVH is the next option if the thesis needs the fastest software tracer.
