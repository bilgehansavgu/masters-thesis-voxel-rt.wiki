# Paper: Hybrid Sample-based Surface Rendering (2012)

F. Reichl, M. G. Chajdas, K. Bürger, R. Westermann. Technische Universität München. *Vision, Modeling, and Visualization (VMV) 2012*, Eurographics Association.

Citation key: `Reichl2012Hybrid`

## Summary

The paper draws very large triangle meshes with a mix of rasterization and ray casting, chosen per part of the model in each frame. For ray casting, it introduces a compact surface format built from [voxels](Voxel):

- The model's bounding box is cut into a regular grid of [bricks](Brick).
- For each brick, the surface is sampled from three axis directions and then stored in one 2D [primary grid](Primary-Grid) along the best direction.
- A column with one sample is a [height cell](Height-Cell). Other columns point into an [indirection buffer](Indirection-Buffer) that holds [runs](Run) (spans).
- Each sample has [attributes](Voxel-Attributes) (normal, color).
- [Min/max mipmaps](Min-Max-Mipmap) let rays skip empty regions.
- Coarser bricks form a [level of detail](Level-of-Detail) hierarchy, a sparse [octree](Octree).
- Rays walk the bricks with a stackless octree traversal, and walk each brick's grid with a [DDA](DDA).

The paper reports that the format needs much less GPU memory than the triangle mesh.

## Use in the thesis

The thesis keeps the format and the brick test, and drops the rasterization part ([Open questions](Open-Questions)). It replaces the octree walk with either the GPU's [BVH](BVH) or our own structure ([Thesis question](Thesis-Question)).

## Facts to check against the paper

- The bit layout of a brick is not given; we must design it ([Roadmap](Roadmap) step 1).
- Memory numbers for Dragon and Lucy, for comparison in step 1.

The PDF is in the local thesis folder, not in this repository (copyright).
