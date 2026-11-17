# Related work

This page holds one section for each paper: who wrote it, its citation key, a summary, and its use in the thesis. The PDFs are in the local thesis folder, not in this repository (copyright).

Thesis chapter: related work.

| Paper | Topic | Read? |
|---|---|---|
| [Reichl et al. 2012](#reichl-et-al-2012) | The voxel format that the thesis tests | Yes |
| [Amanatides and Woo 1987](#amanatides-and-woo-1987) | Walking a ray through a grid | Not yet |
| [Laine and Karras 2010](#laine-and-karras-2010) | Sparse voxel octrees on the GPU | Not yet |

## Reichl et al. 2012

*Hybrid Sample-based Surface Rendering.* F. Reichl, M. G. Chajdas, K. Bürger, R. Westermann. Technische Universität München. *Vision, Modeling, and Visualization (VMV) 2012*, Eurographics Association.

Citation key: `Reichl2012Hybrid`

**Summary.** The paper draws very large triangle meshes with a mix of rasterization and ray casting, chosen per part of the model in each frame. For ray casting, it introduces a compact surface format built from voxels:

- The model's bounding box is cut into a regular grid of [bricks](The-2012-Format#brick).
- For each brick, the surface is sampled from three axis directions and then stored in one 2D [primary grid](The-2012-Format#primary-grid) along the best direction.
- A column with one sample is a [height cell](The-2012-Format#height-cell). Other columns point into an [indirection buffer](The-2012-Format#indirection-buffer) that holds [runs](The-2012-Format#run) (spans).
- Each sample has [attributes](The-2012-Format#voxel-attributes) (normal, color).
- [Min/max mipmaps](The-2012-Format#minmax-mipmap) let rays skip empty regions.
- Coarser bricks form a [level of detail](The-2012-Format#level-of-detail) hierarchy, a sparse octree.
- Rays walk the bricks with a stackless octree traversal, and walk each brick's grid with a DDA.

The paper reports that the format needs much less GPU memory than the triangle mesh.

**Use in the thesis.** The thesis keeps the format and the brick test, and drops the rasterization part. It replaces the octree walk with either the GPU's BVH or a structure of our own ([the thesis question](Home#the-thesis-question)). The whole format, as we build it, is on the page [The 2012 format](The-2012-Format).

**Facts to check against the paper:**

- The bit layout of a brick is not given; we designed it ([Bit layouts](The-2012-Format#bit-layouts)).
- Memory numbers for Dragon and Lucy. Lucy is compared in [Results: step 1](Results#step-1-memory-of-the-encoded-lucy). The Dragon is still missing.

## Amanatides and Woo 1987

*A Fast Voxel Traversal Algorithm for Ray Tracing.* J. Amanatides, A. Woo. *Eurographics 1987*.

Citation key: `Amanatides1987Fast`

**Summary.** The paper gives the standard way to walk a ray through a uniform grid, cell by cell, in the order the ray enters the cells. For each axis it keeps the distance to the next cell border and the distance between borders. Each step moves across the nearest border, with only additions and comparisons. See [Uniform grid and DDA](Ray-Tracing-Basics#uniform-grid-and-dda).

**Use in the thesis:**

- The walk across the primary grid inside a brick ([Brick test](The-2012-Format#brick-test)).
- The walk of the grid tracer through its grid over the bricks ([Grid tracer](Software-Tracers#grid-tracer)).

Status: not read yet. Four pages.

## Laine and Karras 2010

*Efficient Sparse Voxel Octrees.* S. Laine, T. Karras. NVIDIA Research. *ACM SIGGRAPH Symposium on Interactive 3D Graphics and Games (I3D) 2010*.

Citation key: `Laine2010Efficient`

**Summary.** The classic software voxel tracer on the GPU. It stores voxels in a sparse [octree](Ray-Tracing-Basics#octree) and walks it with a ray caster in a GPU program. The 2012 paper cites it as one of the sample-based methods that it builds on.

**Use in the thesis.** Background for the software tracers (step 3) and a candidate for the baseline format in step 5 ([Roadmap](Roadmap)), depending on the professor's answer about which newer formats to compare ([Octree design](Software-Tracers#decision-octree-design)).

Status: not read yet.
