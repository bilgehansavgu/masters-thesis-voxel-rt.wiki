# Uniform grid and DDA

A **uniform grid** cuts space into cells of the same size. Each cell lists the objects inside it.

A **DDA** (digital differential analyzer) walks a [ray](Ray) through a grid one cell at a time, in the order the ray enters them. For each axis, it keeps the distance `t` to the next cell border. In each step it moves across the nearest border. The method in [Amanatides and Woo 1987](Paper-Amanatides-Woo-1987) needs only additions and comparisons per step.

The ray can stop at the first cell that has a [hit](Hit), because all later cells are farther away.

## Uses in the thesis

- Inside a [brick](Brick): the ray walks the [primary grid](Primary-Grid) cell by cell, in two axes ([Brick test](Brick-Test)).
- Over the bricks: the software tracer walks a uniform grid over the boxes of the bricks, in three axes ([decision](Decision-Grid-From-Boxes)). Step 3 compares it with a better structure such as an [octree](Octree).

## The cost of empty cells

A uniform grid has no way to skip empty space. The ray takes one step for each cell on its way, also for an empty cell. The grid over Lucy at 8192 voxels has 150 × 256 × 86 cells, and most of them are empty ([Result: step 2](Result-Step2-Lucy-First-Timing)).

Related: [Acceleration structure](Acceleration-Structure), [Roadmap](Roadmap).
