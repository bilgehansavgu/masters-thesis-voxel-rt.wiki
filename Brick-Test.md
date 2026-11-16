# Brick test

The brick test is the code that finds where a [ray](Ray) hits the filled [voxels](Voxel) of one [brick](Brick). Every [tracer](Tracers) runs the same brick test. A tracer only decides which bricks the ray is tested against.

Source: [Reichl et al. 2012](Paper-Reichl-2012), section 4.1. Code: [`brick2012.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/brick2012.slang).

## What counts as a hit

A filled voxel is a solid cube. The paper tests the ray against "the 3D cells associated with the stored samples". So each ray has one exact answer: the first cube that it enters. A [run](Run) of several voxels is one box, and it takes one test.

## Steps

1. Read the record of the brick from the brick table: its position, its primary axis, and the start of its data in each buffer.
2. Express the ray in the voxel coordinates of the brick. In these coordinates the brick is the cube from 0 to N, and one voxel has size 1. The distance `t` along the ray keeps its meaning.
3. Clip the ray to the box around the filled voxels with a [slab test](Slab-Test). The result is the part of the ray inside the box, from `tEnter` to `tExit`.
4. Walk the [primary grid](Primary-Grid) with a [DDA](DDA). The walk uses the two axes that are not the primary axis. It starts in the cell where the ray enters the box.
5. In each cell, compute two heights of the ray: the height where it enters the column, and the height where it leaves the column.
6. Test the cell. An empty cell needs no test. A [height cell](Height-Cell) holds one voxel. A pointer cell holds one or more runs, and the closest run that the ray meets is the hit.
7. If the cell gives a hit, stop. The DDA visits the cells in order of distance, so the first hit is the closest hit in the brick.
8. If the cell gives no hit, go to the next cell. Stop when the ray leaves the box.

## The test of one span

A span is the voxel of a height cell, or one run. It covers the heights from `bottom` to `top` in one column. While the ray is inside the column, its height changes from `wIn` to `wOut`.

- If both heights are below `bottom`, or both are above `top`, the ray misses the span.
- If `wIn` is between `bottom` and `top`, the ray came in through the side of the column. The hit is at the distance where the ray entered the column.
- In the other cases the ray came in through the bottom or the top of the span. The hit is at the distance where its height equals `bottom` or `top`.

The test compares heights, not distances. The height where the ray leaves one cell is the same number as the height where it enters the next cell. Rounding cannot open a gap between two cells, so no ray passes between them without a test.

## What a bit layout provides

The walk is written once. A bit layout ([Decision: brick layouts](Decision-Brick-Layouts)) provides four small functions, and nothing else differs between the layouts.

| Function | `brick2012_inline` | `brick2012_split` |
|---|---|---|
| Read a cell | one 32-bit word | one 16-bit word |
| Find the run words of a pointer cell | the offset in the cell | the offset in the cell, plus 1 |
| Read the normal of a height cell | bits 8 to 23 of the cell | the row word, plus the number of height cells before the cell in its row |
| Read the normal of a voxel in a pointer cell | after the run words of the column | at the index in the word before the run words |

A third layout needs only these four functions. Code: [`brick2012_inline/primitive.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/primitives/brick2012_inline/primitive.slang), [`brick2012_split/primitive.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/primitives/brick2012_split/primitive.slang).

## Cases the code handles

- A ray parallel to an axis. The walk never steps along that axis, and no division by zero occurs.
- A ray that starts inside the box of a brick. The walk starts at the origin of the ray.
- The limits `tMin` and `tMax` of the ray.

The tests for these cases are on the page [Correctness checks](Correctness-Checks).

## Not built yet

The ray visits every cell on its way, also the empty cells. The [min/max mipmap](Min-Max-Mipmap) that skips empty regions is step 3 of the [Roadmap](Roadmap). The [work counters](Work-Counters) show how many cells a ray visits.

Related: [Decision: the normal is read once for each ray](Decision-Attributes-Read-Once).
