# Voxel

A voxel is one cell of a regular 3D grid: a small cube. A voxel model marks each cube that the surface passes through as filled.

[Reichl et al. 2012](Paper-Reichl-2012) stores only voxels on the surface of a model, and calls a stored surface voxel a **sample**. Their voxelization is conservative: a cube is filled if the surface touches it, so the voxel surface has no holes. The paper sets the cube size to half the size of the smallest triangle in the mesh.

The voxels of a model are grouped into [bricks](Brick).

Related: [Thesis question](Thesis-Question), [Roadmap](Roadmap) step 1.
