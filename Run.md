# Run

A run is a group of filled [voxels](Voxel) that touch each other in one column of the [primary grid](Primary-Grid). It is stored as the position of the first voxel and the length. This is run-length encoding (RLE). The paper calls a run a **span**.

Runs live in the [indirection buffer](Indirection-Buffer). A column with one voxel uses a [height cell](Height-Cell) instead.

The ray test treats a whole run as one tall box, so a run of any length costs one test ([Brick test](Brick-Test)).

Source: [Reichl et al. 2012](Paper-Reichl-2012), sections 3.2 and 4.1.
