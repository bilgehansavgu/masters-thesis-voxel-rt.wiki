# Thesis wiki

This wiki is the knowledge base of the master's thesis. The thesis asks how well a compact voxel format works on a current GPU with ray tracing hardware. 

Start with [The thesis question](Thesis-Question), then read the [Roadmap](Roadmap).

## How the wiki is organized

| Group | What the pages hold | Thesis chapter |
|---|---|---|
| Concepts | One idea each: ray, BVH, brick, run ... | Background |
| Renderer | How our program works | Design and implementation |
| Decisions | One choice each: what we chose, why, what we rejected | Design and implementation |
| Results | One measurement each, with its code version | Evaluation |
| Lessons | Bugs and surprises that taught us something | Implementation, discussion |
| Papers | One paper each: summary and citation key | Related work |

## Concepts

Ray tracing:
- [Ray](Ray), [Hit](Hit), [Ray casting](Ray-Casting)
- [Axis-aligned bounding box and slab test](Slab-Test)
- [Acceleration structure](Acceleration-Structure): [BVH](BVH), [Uniform grid and DDA](DDA), [Octree](Octree)

The 2012 format:
- [Voxelization](Voxelization)
- [Voxel](Voxel), [Brick](Brick), [Primary grid](Primary-Grid), [Run](Run), [Height cell](Height-Cell)
- [Brick test](Brick-Test)
- [Indirection buffer](Indirection-Buffer), [Voxel attributes](Voxel-Attributes)
- [Min/max mipmap](Min-Max-Mipmap), [Level of detail](Level-of-Detail)

GPU and Vulkan:
- [How a GPU runs a program](GPU-Execution), [Vulkan terms](Vulkan-Terms)
- [Hardware ray tracing](Hardware-Ray-Tracing): [BLAS and TLAS](BLAS-and-TLAS), [Ray query vs ray tracing pipeline](Ray-Query-vs-Pipeline)
- [GPU timestamp query](Timestamp-Query)

## Renderer

- [Data flow of the whole project](Data-Flow): nine diagrams, from the mesh file to the results file
- [Renderer overview](Renderer-Overview), [One frame, step by step](Frame-Pipeline)
- [Tracer socket](Tracer-Socket), [Plug-in system](Plugin-System), [Tracers](Tracers)
- [Encoding socket](Encoding-Socket)
- [Correctness checks](Correctness-Checks), [Benchmark protocol](Benchmark-Protocol), [Work counters](Work-Counters)
- [Code map](Code-Map), [Build and run](Build-and-Run)

## Decisions

- [Ray queries, not a ray tracing pipeline](Decision-Ray-Queries)
- [Null tracer as a baseline](Decision-Null-Tracer)
- [Plug-ins registered by CMake](Decision-CMake-Plugins)
- [Primitive kinds selected at shader compile time](Decision-Primitive-Kinds)
- [Each results file names its commit](Decision-Results-Name-Commit)
- [The sampled rule is the default voxelization](Decision-Sampled-Voxelization)
- [The file on disk holds voxels, not encoded bricks](Decision-Voxel-File)
- [Two bit layouts for the 2012 brick](Decision-Brick-Layouts)
- [The normal is read once for each ray](Decision-Attributes-Read-Once)
- [The software tracer builds its grid from the boxes](Decision-Grid-From-Boxes)
- [A CPU test of every voxel cube checks the brick test](Decision-Cube-By-Cube-Check)

## Results

- [Step 0: box field](Result-Step0-Box-Field)
- [Step 1: memory of the encoded Lucy](Result-Step1-Lucy-Memory)
- [Step 2: first image and first timing of Lucy](Result-Step2-Lucy-First-Timing)

## Lessons

- [The AABB layout bug](Lesson-Aabb-Layout)
- [Include order and clang-format](Lesson-Include-Order)

## Papers

- [Reichl et al. 2012: Hybrid Sample-based Surface Rendering](Paper-Reichl-2012)
- [Amanatides and Woo 1987: grid traversal](Paper-Amanatides-Woo-1987)
- [Laine and Karras 2010: sparse voxel octrees](Paper-Laine-Karras-2010)

## Other

- [Open questions for the professor](Open-Questions)
- [Study path](Study-Path)
- [How to write wiki pages](Writing-Rules)
