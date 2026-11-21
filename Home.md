# Thesis wiki

This wiki is the knowledge base of the master's thesis. The thesis asks how well a compact voxel format from 2012 works on a current GPU with ray tracing hardware.

## The thesis question

In 2012, a group at TUM published a compact format that stores the surface of a 3D model as voxels: [Reichl et al. 2012](Related-Work#reichl-et-al-2012). The professor thinks that newer voxel methods are not much better. The thesis tests how well the 2012 format works on a current GPU that has ray tracing hardware.

A tracer is the part of the program that finds what each ray hits. The thesis compares two kinds:

- **Hardware tracer.** The GPU builds its own [BVH](Ray-Tracing-Basics#bvh) around the data and walks it with its ray tracing circuits ([Hardware ray tracing](GPU-and-Hardware-RT#hardware-ray-tracing)).
- **Software tracer.** We write our own search structure, shaped for voxels, and walk it in a compute shader: a general program that runs on the GPU ([Software tracers](Software-Tracers)).

Both use the same data and the same [brick test](The-2012-Format#brick-test): the code that finds where a ray hits inside one brick. So a difference in speed comes only from the search structure. The program enforces this with the [tracer socket](Renderer-Architecture#tracer-socket).

Scope:

- Voxels only. The rasterization part of the 2012 paper is left out.
- Input is a triangle mesh, converted to voxels by our own tool.
- Models fit in GPU memory (in-core).
- All final numbers come from one laptop with an RTX 4070, under the [benchmark protocol](Measuring#benchmark-protocol).

## Where the work stands

Steps 0 to 2 of the [Roadmap](Roadmap) are done, and step 3 is built. The renderer shows Lucy in four encodings of the 2012 format (two bit layouts, each with and without the min/max mipmap), with the hardware tracer and three software tracers (grid, octree, BVH). A clean run of the step 3 ablation is still open ([Roadmap](Roadmap#step-3-make-each-tracer-as-fast-as-possible)). The window shows the work of each ray, and the ray inspector lists every step of one ray ([Measuring](Measuring#ray-inspector)). Every setting of an experiment can be switched in the window, and the window writes the command that reproduces its frame ([Reproducing a frame](Measuring#reproducing-a-frame)). The [ray order](Measuring#ray-order) for the clean rerun is still to be chosen. Step 4 (level of detail) is next.

## Pages

| Page | What it holds | Thesis chapter |
|---|---|---|
| [Roadmap](Roadmap) | The steps, what each one built, what is open, a study path | |
| [Glossary](Glossary) | Every term in one or two sentences, with a link to its explanation | |
| [Ray tracing basics](Ray-Tracing-Basics) | Ray, hit, slab test, BVH, grid and DDA, octree | Background |
| [GPU and hardware RT](GPU-and-Hardware-RT) | How a GPU runs a program, Vulkan terms, RT cores, ray queries | Background |
| [The 2012 format](The-2012-Format) | Voxelization, bricks, cells, runs, our bit layouts, the brick test | Background, design |
| [Renderer architecture](Renderer-Architecture) | One frame, the sockets, the tracers, the code map | Design and implementation |
| [Software tracers](Software-Tracers) | Grid, octree and BVH of our own | Design and implementation |
| [Data flow](Data-Flow) | Nine diagrams, from the mesh file to the results file | Design and implementation |
| [Measuring](Measuring) | Correctness checks, benchmark protocol and runner, work counters, ray inspector | Evaluation (method) |
| [Results](Results) | One section per step, with its commit | Evaluation |
| [Lessons](Lessons) | Bugs and surprises | Implementation, discussion |
| [Related work](Related-Work) | One section per paper | Related work |
| [Build and run](Build-and-Run) | Commands | |
| [Writing rules](Writing-Rules) | How to write and change these pages | |

## All decisions

Each decision is a section on the page of its topic. It says what we chose, what we rejected, and why.

| Decision | Page |
|---|---|
| [Sampled voxelization](The-2012-Format#decision-sampled-voxelization) | The 2012 format |
| [Voxel file, not brick file](The-2012-Format#decision-voxel-file-not-brick-file) | The 2012 format |
| [Two bit layouts](The-2012-Format#decision-two-bit-layouts) | The 2012 format |
| [Normal read once per ray](The-2012-Format#decision-normal-read-once-per-ray) | The 2012 format |
| [No third layout in step 3](The-2012-Format#decision-no-third-layout-in-step-3) | The 2012 format |
| [Mipmap as two more encodings](The-2012-Format#decision-mipmap-as-two-more-encodings) | The 2012 format |
| [Brick size is the box size](The-2012-Format#decision-brick-size-is-the-box-size) | The 2012 format |
| [Ray queries first](GPU-and-Hardware-RT#decision-ray-queries-first) | GPU and hardware RT |
| [Pipeline tracer in step 5](GPU-and-Hardware-RT#decision-pipeline-tracer-in-step-5) | GPU and hardware RT |
| [Plug-ins registered by CMake](Renderer-Architecture#decision-plug-ins-registered-by-cmake) | Renderer architecture |
| [Primitive kinds at compile time](Renderer-Architecture#decision-primitive-kinds-at-compile-time) | Renderer architecture |
| [Encodings shown by their settings](Renderer-Architecture#decision-encodings-shown-by-their-settings) | Renderer architecture |
| [Docked window layout](Renderer-Architecture#decision-docked-window-layout) | Renderer architecture |
| [Grid from boxes](Software-Tracers#decision-grid-from-boxes) | Software tracers |
| [Octree design](Software-Tracers#decision-octree-design) | Software tracers |
| [Own BVH builder](Software-Tracers#decision-own-bvh-builder) | Software tracers |
| [Null tracer as floor](Measuring#decision-null-tracer-as-floor) | Measuring |
| [Results name their commit](Measuring#decision-results-name-their-commit) | Measuring |
| [Cube-by-cube check](Measuring#decision-cube-by-cube-check) | Measuring |
| [Warm-up of at least 10 seconds](Measuring#decision-warm-up-of-at-least-10-seconds) | Measuring |
| [Ray log in the counting variant](Measuring#decision-ray-log-in-the-counting-variant) | Measuring |
| [Encodings compared with a tolerance](Measuring#decision-encodings-compared-with-a-tolerance) | Measuring |
