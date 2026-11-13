# Uniform grid and DDA

A **uniform grid** cuts space into cells of the same size. Each cell lists the objects inside it.

A **DDA** (digital differential analyzer) walks a [ray](Ray) through a grid one cell at a time, in the order the ray enters them. For each axis, it keeps the distance `t` to the next cell border. In each step it moves across the nearest border. The method in [Amanatides and Woo 1987](Paper-Amanatides-Woo-1987) needs only additions and comparisons per step.

The ray can stop at the first cell that has a [hit](Hit), because all later cells are farther away.

## Uses in the thesis

- Inside a [brick](Brick): the ray walks the [primary grid](Primary-Grid) cell by cell (step 2).
- Over the bricks: the first software tracer uses a plain grid of bricks (step 2), later replaced by a better structure such as an [octree](Octree) (step 3).

Related: [Acceleration structure](Acceleration-Structure), [Roadmap](Roadmap).
