# Voxelization

Voxelization turns a triangle mesh into [voxels](Voxel): it decides which cells of a regular 3D grid count as filled. The program that does it is the voxelizer.

The voxelizer has two rules. The rule is an option of the tool (`--rule`).

## Sampled rule

This is the method of [Reichl et al. 2012](Paper-Reichl-2012). For each of the three axes, one straight line runs through the centre of every grid column along that axis. Where a line crosses a triangle, the voxel at that point is filled. The result is the union over the three axes.

The result is thin. A column that looks at the surface from the front usually holds one voxel, which becomes a [height cell](Height-Cell). The result also has no holes for rays: a ray moves from voxel to voxel through faces, and this rule blocks every such path. A test proves it with a flood fill around a sphere ([Correctness checks](Correctness-Checks)).

## Conservative rule

Every voxel that a triangle touches is filled. The result is thicker. On Lucy at 2048 voxels it has 1.74 times as many voxels, and 37 % of the cells need [runs](Run) instead of 5 % ([Result: step 1](Result-Step1-Lucy-Memory)).

## How the voxelizer works

1. It scales the mesh so that its longest side spans the requested number of voxels, with half a voxel of margin.
2. It sorts the triangles into [bricks](Brick): each triangle goes to every brick that its bounding box overlaps.
3. It fills each brick from its own triangles. Bricks do not share voxels, so all CPU cores work on different bricks at the same time.
4. Each filled voxel gets the average normal of the triangles that filled it ([Voxel attributes](Voxel-Attributes)).

The output is a voxel model: one bit per voxel, grouped into bricks. It is stored in a voxel file ([decision](Decision-Voxel-File)).

## In the code

- [`Voxelizer.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/voxel/include/thesis/voxel/Voxelizer.h) and [`Voxelizer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/voxel/Voxelizer.cpp)
- [`VoxelModel.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/voxel/include/thesis/voxel/VoxelModel.h): the voxel model
- [`TestVoxel.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestVoxel.cpp): the tests
