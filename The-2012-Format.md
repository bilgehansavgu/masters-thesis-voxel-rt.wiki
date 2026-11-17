# The 2012 format

This page explains the voxel format of [Reichl et al. 2012](Related-Work#reichl-et-al-2012) and how the thesis builds and traces it. It follows the data: from the triangle mesh to voxels, from voxels to bricks, and from bricks to the test that finds the hit of a ray.

Thesis chapter: background (the format), design and implementation (our layouts and the brick test).

**On this page:** [Voxel](#voxel) · [Voxelization](#voxelization) · [Brick](#brick) · [Primary grid](#primary-grid) · [Height cell](#height-cell) · [Run](#run) · [Indirection buffer](#indirection-buffer) · [Voxel attributes](#voxel-attributes) · [Bit layouts](#bit-layouts) · [Brick test](#brick-test) · [Min/max mipmap](#minmax-mipmap) · [Level of detail](#level-of-detail) · [Decisions](#decisions)

## Voxel

A voxel is one cell of a regular 3D grid: a small cube. A voxel model marks each cube that the surface passes through as filled.

The paper stores only voxels on the surface of a model, and calls a stored surface voxel a **sample**. It says that its voxelization is conservative: a cube is filled if the surface touches it, so the voxel surface has no holes. The paper sets the cube size to half the size of the smallest triangle in the mesh.

The voxels of a model are grouped into [bricks](#brick).

## Voxelization

Voxelization turns a triangle mesh into voxels: it decides which cells of a regular 3D grid count as filled. The program that does it is the voxelizer, part of the tool `thesis_model`. The voxelizer has two rules. The rule is an option of the tool (`--rule`).

**Sampled rule (the default).** This is the method that the paper describes. For each of the three axes, one straight line runs through the centre of every grid column along that axis. Where a line crosses a triangle, the voxel at that point is filled. The result is the union over the three axes. The result is thin: a column that looks at the surface from the front usually holds one voxel, which becomes a [height cell](#height-cell). The result also has no holes for rays: a ray moves from voxel to voxel through faces, and this rule blocks every such path. A test proves it with a flood fill around a sphere ([Correctness checks](Measuring#correctness-checks)). See [the decision](#decision-sampled-voxelization).

**Conservative rule.** Every voxel that a triangle touches is filled. The result is thicker. On Lucy at 2048 voxels it has 1.74 times as many voxels, and 37 % of the cells need [runs](#run) instead of 5 % ([Results: step 1](Results#step-1-memory-of-the-encoded-lucy)).

How the voxelizer works:

1. It scales the mesh so that its longest side spans the requested number of voxels, with half a voxel of margin.
2. It sorts the triangles into bricks: each triangle goes to every brick that its bounding box overlaps.
3. It fills each brick from its own triangles. Bricks do not share voxels, so all CPU cores work on different bricks at the same time.
4. Each filled voxel gets the average normal of the triangles that filled it ([Voxel attributes](#voxel-attributes)).

The output is a voxel model: one bit per voxel, grouped into bricks. It is stored in a voxel file ([decision](#decision-voxel-file-not-brick-file)).

Code: [`Voxelizer.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/voxel/include/thesis/voxel/Voxelizer.h), [`Voxelizer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/voxel/Voxelizer.cpp), [`VoxelModel.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/voxel/include/thesis/voxel/VoxelModel.h) (the voxel model), [`TestVoxel.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestVoxel.cpp) (the tests).

## Brick

A brick is one cell of a regular grid laid over the whole model; it holds the voxels inside it. The paper keeps only the bricks that contain surface. Each kept brick stores:

- a [primary grid](#primary-grid): one 2D grid, viewed along one axis,
- [height cells](#height-cell) and [runs](#run) for the filled voxels of each column,
- an [indirection buffer](#indirection-buffer) for columns with more than one voxel,
- the [attributes](#voxel-attributes) of each voxel,
- a [min/max mipmap](#minmax-mipmap) to skip empty regions.

Coarser copies of the bricks form the [level of detail](#level-of-detail) hierarchy.

**Left out of the thesis.** The paper also marks **unresolved bricks**: bricks whose triangles are large, which it draws with rasterization instead of ray casting. The thesis covers voxels only, so it does not use this.

**In the thesis:**

- In the hardware tracer, one [BVH](Ray-Tracing-Basics#bvh) leaf box holds one brick, and our [brick test](#brick-test) runs for each candidate box ([Hardware ray tracing](GPU-and-Hardware-RT#hardware-ray-tracing)).
- In the software tracers, the same brick test runs for each brick on the way of the ray ([Software tracers](Software-Tracers)).
- The paper does not give the bit layout of a brick. We designed two layouts ([Bit layouts](#bit-layouts)).
- In code, a brick layout is an encoding ([Encoding socket](Renderer-Architecture#encoding-socket)) and a primitive kind of the same name ([Plug-in system](Renderer-Architecture#plug-in-system)).
- The min/max mipmap is built ([Min/max mipmap](#minmax-mipmap)). The level of detail copies are not built yet.
- A brick has 8, 16 or 32 voxels along each side. The voxel file stores one size. `voxel::rebrick` regroups the voxels into another size before the encoding, and the option `--brick-size` or the key B in the window picks it ([decision](#decision-brick-size-is-the-box-size)). Code: [`Rebrick.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/voxel/Rebrick.cpp).

## Primary grid

The primary grid is the one 2D grid that a brick keeps. Each cell of the grid is one column of voxels along the **primary direction**.

How the paper builds it: it first samples the surface from the three axis directions, in several depth layers each. This intermediate form is an orthogonal fragment buffer (OFB). It then keeps only one direction: the axis closest to the average normal of the triangles in the brick. All samples of all layers go into the 2D grid of that direction. If a sample appears in more than one direction, its attributes are averaged. The OFB is then discarded.

Each cell then holds either:

- one value, stored directly: a [height cell](#height-cell), or
- a pointer and a count into the [indirection buffer](#indirection-buffer), which holds [runs](#run).

A flag in each cell says which of the two it is.

To trace the grid, a ray is projected onto it, and a [DDA](Ray-Tracing-Basics#uniform-grid-and-dda) visits the cells front to back. In each cell the ray is tested against the height value or the runs ([Brick test](#brick-test)).

## Height cell

A height cell is a cell of the primary grid whose column holds exactly one filled voxel. The cell stores that voxel's position in the column (its height) and its attributes directly. This is the same idea as a height field: a 2D grid of heights.

Most cells of a well-chosen brick are height cells, because a surface seen from its main direction often has one layer. The ray test for a height cell tests one cube against the ray.

Source: the paper, section 3.2.

## Run

A run is a group of filled voxels that touch each other in one column of the primary grid. It is stored as the position of the first voxel and the length. This is run-length encoding (RLE). The paper calls a run a **span**.

Runs live in the [indirection buffer](#indirection-buffer). A column with one voxel uses a height cell instead. The ray test treats a whole run as one tall box, so a run of any length costs one test.

Source: the paper, sections 3.2 and 4.1.

## Indirection buffer

The indirection buffer is one 1D list that holds the runs of all columns that have more than one filled voxel. It belongs to a brick.

For such a column, the cell of the primary grid stores a pointer to the first value and the number of values. In the buffer, the values of a column come first in ascending order, then the attributes of its samples.

Source: the paper, section 3.2 and figure 4.

## Voxel attributes

The attributes of a stored voxel are the values used for shading: the **normal** (the direction the surface faces) and the **color**. A height cell stores its attributes in the cell itself. Other columns store them in the indirection buffer after their runs. When a ray hits a voxel, the tracer reads the attributes with the index of that voxel.

In the thesis, a voxel has one attribute today: the normal, in 16 bits. The models that we use have no colors. The 16 bits hold the normal in the octahedral mapping: the direction is projected onto an octahedron (a shape with eight triangle faces), the octahedron is unfolded into a square, and each of the two square coordinates gets 8 bits. The largest error is about one degree.

A tracer reads the normal once for each ray, after it knows the closest hit ([decision](#decision-normal-read-once-per-ray)). The shading decodes it.

The place of the attributes is a choice that the thesis measures. One layout stores them as the paper does. A second layout stores them in a separate buffer ([Bit layouts](#bit-layouts)).

## Bit layouts

The paper describes the parts of a brick but gives no bit layout. We designed two layouts. Both exist as encodings: `brick2012_inline` stores the normals next to the heights, as the paper does, and `brick2012_split` stores them in their own buffer. They store the same cells and runs, so a comparison measures that one difference. The reasons are in the [decision](#decision-two-bit-layouts).

Common to both:

- A brick has N × N × N voxels, with N = 8, 16 or 32.
- The primary axis of a brick is the axis along which its normals point the most.
- A cell of the primary grid is one of three kinds, in its lowest 2 bits: empty, height (one voxel), or pointer (more than one voxel).
- A run is one 16-bit word: 6 bits for the first height, 6 bits for the length minus 1, and 1 bit that marks the last run of the column.
- A brick table holds one record of 16 bytes for each brick: its position in the grid, its primary axis, and where its data starts in each buffer. A tracer reaches a brick only through this record. This is the indirection that loading on demand needs later.
- A normal takes 16 bits.

| | `brick2012_inline` (paper) | `brick2012_split` |
|---|---|---|
| Cell size | 32 bits | 16 bits |
| Height cell | kind, height, normal | kind, height |
| Pointer cell | kind, offset of 30 bits | kind, offset of 14 bits |
| Indirection buffer, for each pointer column | its runs, then its normals | the index of its first normal, then its runs |
| Extra words for each brick | none | N words: the number of height cells before each row |
| Attribute buffer | none | all normals of the brick: height cells first, then pointer columns |

In the split layout, the code finds the normal of a height cell from the row word plus the number of height cells before it in its row.

The one place where every bit is written is [`Brick2012.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shared/include/thesis/shared/Brick2012.h). The encoder and the shaders read that file. Encoder: [`Brick2012Encoding.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/encodings/brick2012/Brick2012Encoding.cpp).

## Brick test

The brick test is the code that finds where a ray hits the filled voxels of one brick. Every tracer runs the same brick test. A tracer only decides which bricks the ray is tested against.

Source: the paper, section 4.1. Code: [`brick2012.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/brick2012.slang).

**What counts as a hit.** A filled voxel is a solid cube. The paper tests the ray against "the 3D cells associated with the stored samples". So each ray has one exact answer: the first cube that it enters. A run of several voxels is one box, and it takes one test.

**Steps:**

1. Read the record of the brick from the brick table: its position, its primary axis, and the start of its data in each buffer.
2. Express the ray in the voxel coordinates of the brick. In these coordinates the brick is the cube from 0 to N, and one voxel has size 1. The distance `t` along the ray keeps its meaning.
3. Clip the ray to the box around the filled voxels with a [slab test](Ray-Tracing-Basics#aabb-and-slab-test). The result is the part of the ray inside the box, from `tEnter` to `tExit`.
4. Walk the primary grid with a DDA. The walk uses the two axes that are not the primary axis. It starts in the cell where the ray enters the box.
5. In each cell, compute two heights of the ray: the height where it enters the column, and the height where it leaves the column.
6. Test the cell. An empty cell needs no test. A height cell holds one voxel. A pointer cell holds one or more runs, and the closest run that the ray meets is the hit.
7. If the cell gives a hit, stop. The DDA visits the cells in order of distance, so the first hit is the closest hit in the brick.
8. If the cell gives no hit, go to the next cell. Stop when the ray leaves the box.

**The test of one span.** A span is the voxel of a height cell, or one run. It covers the heights from `bottom` to `top` in one column. While the ray is inside the column, its height changes from `wIn` to `wOut`.

- If both heights are below `bottom`, or both are above `top`, the ray misses the span.
- If `wIn` is between `bottom` and `top`, the ray came in through the side of the column. The hit is at the distance where the ray entered the column.
- In the other cases the ray came in through the bottom or the top of the span. The hit is at the distance where its height equals `bottom` or `top`.

The test compares heights, not distances. The height where the ray leaves one cell is the same number as the height where it enters the next cell. Rounding cannot open a gap between two cells, so no ray passes between them without a test.

**What a bit layout provides.** The walk is written once. A bit layout provides four small functions, and nothing else differs between the layouts.

| Function | `brick2012_inline` | `brick2012_split` |
|---|---|---|
| Read a cell | one 32-bit word | one 16-bit word |
| Find the run words of a pointer cell | the offset in the cell | the offset in the cell, plus 1 |
| Read the normal of a height cell | bits 8 to 23 of the cell | the row word, plus the number of height cells before the cell in its row |
| Read the normal of a voxel in a pointer cell | after the run words of the column | at the index in the word before the run words |

A third layout needs only these four functions. Code: [`brick2012_inline/primitive.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/primitives/brick2012_inline/primitive.slang), [`brick2012_split/primitive.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/primitives/brick2012_split/primitive.slang).

**Cases the code handles:**

- A ray parallel to an axis. The walk never steps along that axis, and no division by zero occurs.
- A ray that starts inside the box of a brick. The walk starts at the origin of the ray.
- The limits `tMin` and `tMax` of the ray.

The tests for these cases are in [Correctness checks](Measuring#correctness-checks).

**Without a mipmap** the ray visits every cell on its way, also the empty cells. That is the walk of [Amanatides and Woo 1987](Related-Work#amanatides-and-woo-1987). With a mipmap the same walk skips squares of cells ([Min/max mipmap](#minmax-mipmap)). The [work counters](Measuring#work-counters) and the [ray inspector](Measuring#ray-inspector) show how many cells a ray visits.

## Min/max mipmap

A min/max mipmap is a stack of smaller and smaller 2D grids over the primary grid of a brick. Each cell of a coarser level stores the lowest and the highest filled voxel in the square of cells below it.

A ray checks a coarse cell first. If the ray passes completely above the highest or completely below the lowest voxel of that square, no voxel in the square can be hit, and the ray skips all the cells of the square at once. Source: the paper, section 4.1.

**In the thesis.** Two encodings have a mipmap: `brick2012_inline_mip` and `brick2012_split_mip`. They are the two [bit layouts](#bit-layouts) with one more buffer, and nothing else changes ([decision](#decision-mipmap-as-two-more-encodings)).

- **Levels.** A cell of level L covers a square of 2^L × 2^L cells of the primary grid. Level 0 is the primary grid itself. The mipmap stores the levels 1 to log2(N) − 1, so the top level has 2 × 2 cells. A brick of 32 has the levels 1 to 4 (squares of 2, 4, 8 and 16 cells), 340 cells in all.
- **One cell.** 16 bits: the lowest filled voxel in bits 0 to 5, the highest in bits 6 to 11. An empty square has lowest 63 and highest 0.
- **Place.** Every brick has the same number of cells, (N² − 4) / 3, level 1 first. So the cells of brick b start at b × (N² − 4) / 3, and the brick table needs no new field. The buffer is at binding 14.
- **Cost.** 680 bytes for each brick of 32 ([Results](Results) has the memory of Lucy).

Bits: [`Brick2012.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shared/include/thesis/shared/Brick2012.h). Encoder: [`Brick2012Encoding.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/encodings/brick2012/Brick2012Encoding.cpp). Reader: [`brick2012_mipmap.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/brick2012_mipmap.slang).

**The walk with a mipmap.** It looks at one square at a time. It starts at the top level.

1. At a level above 0, read the mipmap cell of the square. If the ray passes by, leave the square in one step. Otherwise go one level down, to the smaller square that the ray is in.
2. At level 0, test the column as in the [brick test](#brick-test).
3. After it left a square, go on with the largest square that begins at the border that the ray crossed. The highest bit in which the old and the new cell number differ gives its level.

The distance of each border comes from one formula, and the distances never go back. So the walk with a mipmap visits the cells of the walk without one, in the same order, except the cells under a square that it skipped. Every encoding gives the same hits. A test compares the encodings ray by ray ([Correctness checks](Measuring#correctness-checks)).

**What it costs.** On Lucy, the walk with the mipmap takes fewer steps, but the trace is 10 to 15 % slower. Each mipmap step waits longer for memory than a step through the cells. The measurements, the checks and the open questions are in [Lessons](Lessons#the-mipmap-did-not-make-the-walk-faster).

**What it shows.** View 12 of the window (key =) colours each ray by the largest square that the walk skipped for it. The ray inspector lists each square with its lowest and highest voxel, and whether the ray skipped it ([Ray inspector](Measuring#ray-inspector)).

![The largest mipmap square that each ray skipped, Lucy at 2048 voxels, octree tracer. Orange: 16 x 16 cells, yellow: 8 x 8, green: 4 x 4, blue: 2 x 2](images/step3-largest-skipped-square.png)

## Level of detail

Level of detail (LoD) means using coarser data for parts of a model that are far from the camera. A far part covers few pixels, so full detail there costs time and adds nothing to the image.

How the paper builds it: it merges each group of 2 × 2 × 2 bricks into one new brick with a primary grid at half the resolution. A coarse voxel is filled if at least one of the fine voxels it covers is filled; its attributes are the average. This repeats up to a chosen level. The result is a sparse [octree](Ray-Tracing-Basics#octree) of bricks along the surface.

In the thesis, this is step 4 of the [Roadmap](Roadmap). The software tracer can pick a level for each ray. The hardware tracer's BVH holds a fixed set of boxes, so it needs a different method.

## Decisions

### Decision: sampled voxelization

Status: accepted · Date: 2026-11-15

**Context.** The voxelizer must decide which voxels count as filled. The 2012 format is compact only if most columns of a brick hold one voxel, because only then is a cell a height cell. The paper says that its data "basically contains a conservative voxelization". The method that it describes is different: it looks at the surface along three axes, one sample for each grid column, and fills the voxel at each sample.

**Decision.** The default is the sampled rule, which is the method that the paper describes. The conservative rule stays as an option (`--rule conservative`).

**Rejected:**

- *Conservative rule as the default.* It fills every voxel that a triangle touches. On Lucy at 2048 voxels, 37 % of the cells then need runs, against 5 % with the sampled rule ([Results: step 1](Results#step-1-memory-of-the-encoded-lucy)). The paper reports that most cells hold one sample (its figure 7), which the conservative rule does not reproduce.
- *One axis only.* A surface seen edge-on along that axis gets no samples, so rays pass through it.

**Consequences:**

- The plan for step 1 named the conservative rule. This decision replaces that.
- A surface is one voxel thick in most places. A test proves that it still has no holes for rays.
- Two triangles that share an edge must never both reject a sample on that edge. The voxelizer computes the edge test in one fixed order for both triangles, so the two results are exact opposites.

### Decision: voxel file, not brick file

Status: accepted · Date: 2026-11-15

**Context.** The plan for step 1 named a scene file that holds the bricks in the 2012 format. The window must also switch between encodings while it runs ([Encoding socket](Renderer-Architecture#encoding-socket)). Voxelization of a large mesh takes seconds. Encoding takes less time than that: about 0.1 s for Lucy at 2048 voxels and 1.5 to 3 s at 8192 voxels.

**Decision.** The tool writes a voxel file (`.voxels`). It holds the voxel model before any encoding: one bit for each voxel of each stored brick, and one normal for each filled voxel. The renderer reads this file and applies the selected encoding when it loads the model. The file starts with a header in JSON text that names the grid, the source mesh, and each data section. A text editor can read the header.

**Rejected:**

- *One scene file for each encoding.* The window then needs one file for each encoding of each model, and a new encoding needs a new run of the tool for every model.
- *A scene file and a voxel file.* The scene file adds nothing yet, because encoding is fast. It becomes useful when bricks are loaded from disk on demand, which is not part of the thesis plan so far.
- *A known container format such as HDF5.* It adds a large library for four arrays.

**Consequences:**

- One file for each model and resolution. Every encoding, present and future, reads the same file.
- The voxel model stays in main memory while the window runs, so that a switch needs no file read. For Lucy at 8192 voxels this is about 0.5 GB.
- The file is the reference for the round trip check: an encoding is correct when its decoded voxels equal the file.
- The file is large (477 MiB for Lucy at 8192 voxels) and stays out of git, in `Thesis/Models/`.

### Decision: two bit layouts

Status: accepted, first version. A more compact layout is open (see Consequences). · Date: 2026-11-15

**Context.** The paper describes the parts of a brick but gives no bit layout. The thesis also asks where the attributes belong: next to the heights, as in the paper, or in their own buffer. A ray reads heights in every cell that it visits, but it reads an attribute only once, at the hit.

**Decision.** Both layouts exist as two encodings. They store the same cells and runs. Only the place of the normals differs, so a comparison measures that one difference. The bits are in [Bit layouts](#bit-layouts).

**Rejected:**

- *Fix the bit widths before any measurement.* The right widths depend on how many cells are of each kind. The step 1 statistics give these numbers.
- *A height cell that holds one run of any length.* It is possible only in the split layout, so the two layouts would differ in two things at once.
- *A split layout with 32-bit cells that hold the index of the normal.* The cell is then as large as in the inline layout, and a ray reads as many bytes in each cell.

**Consequences:**

- The split layout cannot store a brick whose run data needs more than 16,383 words. The encoder stops with an error for such a brick. A full 3D checkerboard reaches this limit. Scanned surfaces do not come near it.
- Both layouts are larger than the paper reports: 45 and 56 bits for each voxel on Lucy ([Results: step 1](Results#step-1-memory-of-the-encoded-lucy)). The cells take most of the space. 42 % of the cells are empty, and a height cell uses only 8 of the 16 bits in the split layout.
- The first timing shows no difference in speed between the two layouts that is larger than the spread of the runs ([Results: step 2](Results#step-2-first-image-and-first-timing-of-lucy)). The split layout is 19 % smaller.
- Two changes are open for a third encoding: a cell of 8 bits in the split layout, and no storage for empty cells.
- The primary axis rule of the paper costs little: the best axis for each brick gives 10 % fewer pointer cells on Lucy at 8192 voxels, and pointer cells are under 1 % of all cells there. No switch for the rule exists.

### Decision: normal read once per ray

Status: accepted · Date: 2026-11-16

**Context.** A [hit](Ray-Tracing-Basics#hit) needs the stored normal of the voxel for shading. Before step 2 the hit had no field for it. The two brick layouts differ only in the place of the normals, so the read of the normal is the one cost that a comparison of the layouts measures. The hardware tracer does not get the bricks in order of distance. It can test several bricks for one ray before it knows the closest hit.

**Decision.** The primitive contract has two functions ([primitive kinds](Renderer-Architecture#decision-primitive-kinds-at-compile-time)):

- `intersectPrimitive` finds the hit in one primitive. It returns the distance, the face, and a small number that says where inside the primitive the hit is. For a brick, that number holds the cell and the height of the voxel.
- `primitiveAttributes` reads what the kind stores for that place. For a brick, it returns the packed normal.

A tracer calls `intersectPrimitive` for each candidate primitive. It calls `primitiveAttributes` once, after the search, for the closest hit only. All tracers do this through the same shader struct, `ClosestHit`. The normal goes into the field `attributes` of the hit, and the shading decodes it.

Code: [`closest.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/closest.slang), [`Hit.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shared/include/thesis/shared/Hit.h).

**Rejected:**

- *Read the normal inside the brick test, at every candidate hit.* The hardware tracer would read normals of hits that it drops later. The number of reads would depend on the order in which the BVH gives the bricks.
- *Read the normal in the shading step.* The shading is shared by all primitive kinds and does not know the buffers of an encoding. The time of the read would also leave the trace time, which is the number that the thesis compares.

**Consequences:**

- Each ray with a hit pays for one read of the normal, in every tracer.
- In the split layout that read is longer. The code reads the row word and then counts the height cells before the hit cell in its row, up to N - 1 cells.
- A primitive kind without stored attributes, such as `box`, returns 0. The shading then uses the normal of the face.

### Decision: no third layout in step 3

Status: accepted · Date: 2026-11-16

**Context.** The [two bit layouts](#decision-two-bit-layouts) leave two changes open for a more compact third layout: a cell of 8 bits, and no storage for empty cells. Both layouts of today are larger than the paper reports. Step 3 of the [Roadmap](Roadmap) is about speed: each tracer as fast as possible, then an ablation table.

**Decision.** Step 3 does not add a third bit layout. The ablation uses the two layouts that exist, each with and without the min/max mipmap. The reasons:

- A third layout is a change for memory. Step 3 measures changes for speed.
- The first timing showed no difference in speed between the two layouts above the spread of the runs. A third layout is not expected to change the times of step 3.
- Each new encoding multiplies the ablation: each tracer shader is compiled for each encoding, and each encoding is one more column of runs.

**Rejected:**

- *Build the compact layout now.* It makes the step larger and adds a second question (memory) to a table about speed.
- *Drop the compact layout.* The memory of the format is half of the thesis question. The layout stays open.

**Consequences:**

- The memory numbers of step 3 are the numbers of step 1, plus the mipmap buffer.
- The compact layout stays on the list "To do now" of the roadmap.
- A third layout provides the four functions of a bit layout and nothing else ([Brick test](#brick-test)). The mipmap is independent of the layout, so a third layout gets it without more code.

### Decision: mipmap as two more encodings

Status: accepted · Date: 2026-11-17

**Context.** Step 3 measures what the [min/max mipmap](#minmax-mipmap) changes. The ablation needs the same model with and without it, for each [bit layout](#bit-layouts) and each tracer.

**Decision.** The mipmap is part of the encoding. Two encodings have it: `brick2012_inline_mip` and `brick2012_split_mip`. Each is a bit layout plus one more buffer. The walk is written once, as a function of the bit layout and the mipmap (`intersectBrick<Layout, Mipmap>` in [`brick2012.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/brick2012.slang)). For an encoding without a mipmap the top level is the constant 0, and the compiler removes the mipmap part of the walk.

**Rejected:**

- *A switch at run time.* One encoding with the mipmap buffer, and a flag that says whether the walk reads it. The shader then has the code for both walks, also when the flag is off, and the timed walk without mipmap is no longer the plain walk.
- *A second walk for the mipmap.* Two walks can drift apart. With one walk, the encodings give the same hits by construction, and the test compares them ray by ray.
- *The mipmap inside the cell buffer.* It changes the place of every cell, so the two layouts would differ in more than one buffer.

**Consequences:**

- Four encodings in place of two: each tracer shader is compiled 4 + 1 times (with the box kind), in a timed and a counting variant.
- A third bit layout gets the mipmap with no more code.
- The plain walk now computes the far border of a square from one formula. The walk without mipmap is the same shader code with the mipmap part removed by the compiler.
- On Lucy the mipmap walk is slower than the walk without it ([Lessons](Lessons#the-mipmap-did-not-make-the-walk-faster)). Both stay in the program, so the ablation can show the difference.

### Decision: brick size is the box size

Status: accepted · Date: 2026-11-16

**Context.** Every tracer searches boxes, and one box holds one brick. The size of the boxes changes the work of both parts: smaller boxes mean more boxes for the search structure, and fewer cells for the brick test. The ablation of step 3 needs other box sizes.

**Decision.** Another box size is another brick size: 8, 16 or 32 voxels along each side. `voxel::rebrick` regroups the voxels of a model before the encoding. The voxels and their normals stay the same; a test checks that every voxel is in the new bricks, and that a round trip gives the same bricks back.

**Rejected:**

- *Several bricks in one box.* A box then holds a list of bricks. That is a new primitive kind, and the tracers would test bricks that the ray misses.
- *A new voxel file for each size.* It works, but each file is 30 to 500 MB, and the voxelization would have to run again for each size. Regrouping takes a few seconds.

**Consequences:**

- Bricks of 8 give many boxes. Lucy at 8192 voxels with bricks of 8 has 600 × 1024 × 344 brick cells: the grid tracer refuses it (more than 2^26 cells), and the octree is at its limit of 1,024 cells along one side.
- A mipmap of a brick of 8 has only 2 levels.
- `scene.brick_size` is in every results file.
