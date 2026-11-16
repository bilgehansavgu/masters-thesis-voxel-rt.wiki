# Primary grid

The primary grid is the one 2D grid that a [brick](Brick) keeps. Each cell of the grid is one column of [voxels](Voxel) along the **primary direction**.

## How the paper builds it

[Reichl et al. 2012](Paper-Reichl-2012) first samples the surface from the three axis directions, in several depth layers each. This intermediate form is an orthogonal fragment buffer (OFB). It then keeps only one direction: the axis closest to the average normal of the triangles in the brick. All samples of all layers go into the 2D grid of that direction. If a sample appears in more than one direction, its attributes are averaged. The OFB is then discarded.

Each cell then holds either:
- one value, stored directly: a [height cell](Height-Cell), or
- a pointer and a count into the [indirection buffer](Indirection-Buffer), which holds [runs](Run).

A flag bit in each cell says which of the two it is.

## Tracing

A [ray](Ray) is projected onto the grid, and a [DDA](DDA) visits the cells front to back. In each cell the ray is tested against the height value or the runs. The page [Brick test](Brick-Test) gives the steps as the renderer does them. A [min/max mipmap](Min-Max-Mipmap) lets the ray skip cells that cannot hold a hit. The renderer does not have it yet.
