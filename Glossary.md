# Glossary

Each term in one or two sentences. The link goes to the section that explains it.

| Term | Meaning |
|---|---|
| [AABB](Ray-Tracing-Basics#aabb-and-slab-test) | Axis-aligned bounding box: a box whose sides are parallel to the x, y and z axes. |
| [Acceleration structure](Ray-Tracing-Basics#acceleration-structure) | An index over the objects of a scene that lets a ray skip the objects it cannot hit. |
| [Ablation](Roadmap#step-3-make-each-tracer-as-fast-as-possible) | A table that shows the effect of each change alone. |
| [Attributes](The-2012-Format#voxel-attributes) | The values of a voxel used for shading. Today only the normal, in 16 bits. |
| [Barrier](GPU-and-Hardware-RT#vulkan-terms) | A rule that one GPU step waits until an earlier step has finished writing. |
| [Benchmark protocol](Measuring#benchmark-protocol) | The fixed method by which all times are measured. |
| [Binding](GPU-and-Hardware-RT#vulkan-terms) | A numbered slot of a shader that holds one buffer. |
| [Benchmark runner](Measuring#benchmark-runner) | The script that runs the benchmark for every case of a plan and writes one table. |
| [Bit layout](The-2012-Format#bit-layouts) | Where each bit of a brick is stored. We have two: `brick2012_inline` and `brick2012_split`. |
| [BLAS, TLAS](GPU-and-Hardware-RT#blas-and-tlas) | The two levels of the Vulkan BVH: one over the objects of a model, one over instances of models. |
| [Brick](The-2012-Format#brick) | One cell of a regular grid over the model, holding the voxels inside it. |
| [Brick table](The-2012-Format#bit-layouts) | One 16-byte record per brick: position, primary axis, and where its data starts. |
| [Brick size](The-2012-Format#decision-brick-size-is-the-box-size) | Voxels along one side of a brick: 8, 16 or 32. It is also the size of the boxes that the tracers search. |
| [Brick test](The-2012-Format#brick-test) | The code that finds where a ray hits the voxels of one brick. All tracers share it. |
| [BVH](Ray-Tracing-Basics#bvh) | Bounding volume hierarchy: a tree of boxes inside boxes. |
| [Candidate](GPU-and-Hardware-RT#hardware-ray-tracing) | A box that the hardware gives to our code to test. |
| [Compute shader](GPU-and-Hardware-RT#how-a-gpu-runs-a-program) | A general GPU program, not tied to drawing triangles. |
| [Conservative rule](The-2012-Format#voxelization) | Voxelization that fills every voxel a triangle touches. Not our default. |
| [Counting variant](Measuring#work-counters) | A second copy of each tracer shader that also writes the work counters. Never timed. |
| [DDA](Ray-Tracing-Basics#uniform-grid-and-dda) | Digital differential analyzer: walks a ray through a grid one cell at a time, in order. |
| [Dirty build](Measuring#decision-results-name-their-commit) | A build with changes not yet committed. Its numbers cannot go into the thesis. |
| [Encoding](Renderer-Architecture#encoding-socket) | A plug-in that turns a voxel model into GPU buffers and back. |
| [Floor](Measuring#decision-null-tracer-as-floor) | The time of the null tracer: the cost of moving rays and hits, with no search. |
| [Height cell](The-2012-Format#height-cell) | A cell of the primary grid whose column holds exactly one voxel. |
| [Hit](Ray-Tracing-Basics#hit) | The answer for one ray: primitive, distance, face, attributes. |
| [Indirection buffer](The-2012-Format#indirection-buffer) | The list that holds the runs of columns with more than one voxel. |
| [Level of detail (LoD)](The-2012-Format#level-of-detail) | Coarser data for parts of the model far from the camera. |
| [Min/max mipmap](The-2012-Format#minmax-mipmap) | Coarser grids over the primary grid with the lowest and highest filled voxel of each square, to skip squares of cells. The encodings `_mip` have it. |
| [Mipmap skip](The-2012-Format#minmax-mipmap) | A square of cells that the walk leaves in one step, because the ray passes above or below every voxel in it. |
| [Morton code](Software-Tracers#octree-tracer) | One number made of the bits of x, y and z in turns. Sorting by it groups nearby cells. |
| [Null tracer](Measuring#decision-null-tracer-as-floor) | A tracer that reads each ray and writes "no hit". It measures the floor. |
| [Octree](Ray-Tracing-Basics#octree) | A tree where each node splits its cube into eight smaller cubes. |
| [Pointer cell](The-2012-Format#bit-layouts) | A cell of the primary grid whose column holds more than one voxel. It points into the indirection buffer. |
| [Primary grid](The-2012-Format#primary-grid) | The one 2D grid that a brick keeps; each cell is one column of voxels. |
| [Primitive](Ray-Tracing-Basics#hit) | One object that a tracer tests: a box, or a brick. |
| [Primitive kind](Renderer-Architecture#decision-primitive-kinds-at-compile-time) | The shader code that tests one kind of primitive, chosen when the shader is compiled. |
| [Ray](Ray-Tracing-Basics#ray) | A start point and a direction, with a nearest and farthest distance that count. |
| [Ray casting](Ray-Tracing-Basics#ray-casting) | One ray per pixel, the closest hit gives the color. |
| [Ray inspector](Measuring#ray-inspector) | The part of the window that lists every step of one ray: nodes, bricks, mipmap squares, cells, runs, hit. |
| [Ray log](Measuring#ray-inspector) | The buffer in which the counting variant writes the steps of one chosen ray. |
| [Ray order](Measuring#ray-order) | Where the ray of each pixel sits in the ray list: row by row, or in tiles of 8 x 4 pixels per warp. |
| [Ray query](GPU-and-Hardware-RT#ray-query-or-ray-tracing-pipeline) | A loop in our own shader in which the hardware returns the next candidate box. |
| [Ray tracing pipeline](GPU-and-Hardware-RT#ray-query-or-ray-tracing-pipeline) | The GPU calls separate shaders of ours for each candidate, hit and miss. |
| [RT cores](GPU-and-Hardware-RT#hardware-ray-tracing) | Circuits on the GPU that walk a BVH. |
| [Run](The-2012-Format#run) | Filled voxels that touch each other in one column, stored as start and length. The paper calls it a span. |
| [SAH](Software-Tracers#bvh-tracer) | Surface area heuristic: a cost for each cut of a BVH node, from surface area times primitive count. |
| [Sample](The-2012-Format#voxel) | The paper's name for a stored surface voxel. |
| [Sampled rule](The-2012-Format#voxelization) | Our default voxelization: lines through each column along three axes, as the paper describes. |
| [Slab test](Ray-Tracing-Basics#aabb-and-slab-test) | The test that finds where a ray enters and leaves an AABB. |
| [Spread](Measuring#benchmark-runner) | How far the medians of the repeats of one benchmark run lie apart, in percent. Above 3 % the runner measures again. |
| [Structure steps](Measuring#work-counters) | The cells or nodes of a tracer's own search structure that one ray read. |
| [Socket](Renderer-Architecture#plug-in-system) | An interface where the thesis plugs in its variants: tracer, encoding, primitive kind, metric sink. |
| [Timestamp query](Measuring#timestamp-query) | The GPU writes its own clock value. All tracer times are differences of two. |
| [Tracer](Renderer-Architecture#tracers) | The part of the program that finds what each ray hits. |
| [Uniform grid](Ray-Tracing-Basics#uniform-grid-and-dda) | Space cut into cells of the same size, each listing its objects. |
| [Voxel](The-2012-Format#voxel) | One cell of a regular 3D grid: a small cube. |
| [Voxel file](The-2012-Format#decision-voxel-file-not-brick-file) | The `.voxels` file: the voxel model before any encoding. |
| [Voxelization](The-2012-Format#voxelization) | Turning a triangle mesh into voxels. |
| [Warm-up](Measuring#decision-warm-up-of-at-least-10-seconds) | The time a tracer runs before it is measured: at least 10 s, until the clock and the time are stable. |
| [Warp](GPU-and-Hardware-RT#how-a-gpu-runs-a-program) | 32 GPU threads that run the same instruction at the same time. |
| [Work counters](Measuring#work-counters) | Counts of what one ray causes: structure steps, bricks, mipmap cells and skips, cells, runs, cell kind at the hit. |
