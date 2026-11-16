# Height cell

A height cell is a cell of the [primary grid](Primary-Grid) whose column holds exactly one filled [voxel](Voxel). The cell stores that voxel's position in the column (its height) and its [attributes](Voxel-Attributes) directly, like a height field (a 2D grid of heights).

Most cells of a well-chosen brick are height cells, because a surface seen from its main direction often has one layer. Columns with more voxels use [runs](Run) in the [indirection buffer](Indirection-Buffer).

The ray test for a height cell tests one cube against the [ray](Ray) ([Brick test](Brick-Test)).

Source: [Reichl et al. 2012](Paper-Reichl-2012), section 3.2.
