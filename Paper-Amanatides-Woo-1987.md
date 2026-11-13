# Paper: A Fast Voxel Traversal Algorithm for Ray Tracing (1987)

J. Amanatides, A. Woo. *Eurographics 1987*.

Citation key: `Amanatides1987Fast`

## Summary

The paper gives the standard way to walk a [ray](Ray) through a uniform grid, cell by cell, in the order the ray enters the cells. For each axis it keeps the distance to the next cell border and the distance between borders. Each step moves across the nearest border, with only additions and comparisons. See [Uniform grid and DDA](DDA).

## Use in the thesis

- Walking the [primary grid](Primary-Grid) inside a [brick](Brick) (step 2).
- The first software tracer's grid over the bricks (step 2).

Status: not read yet. Four pages.
