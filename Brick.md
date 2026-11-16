# Brick

A brick is one cell of a regular grid laid over the whole model; it holds the [voxels](Voxel) inside it. [Reichl et al. 2012](Paper-Reichl-2012) keeps only the bricks that contain surface.

Each kept brick stores:
- a [primary grid](Primary-Grid): one 2D grid, viewed along one axis,
- [height cells](Height-Cell) and [runs](Run) for the filled voxels of each column,
- an [indirection buffer](Indirection-Buffer) for columns with more than one voxel,
- the [attributes](Voxel-Attributes) of each voxel,
- a [min/max mipmap](Min-Max-Mipmap) to skip empty regions.

Coarser copies of the bricks form the [level of detail](Level-of-Detail) hierarchy.

## Paper detail left out

The paper also marks **unresolved bricks**: bricks whose triangles are large, which it draws with rasterization instead of ray casting. The thesis covers voxels only, so it does not use this (see [Open questions](Open-Questions)).

## In the thesis

- In the hardware tracer, one [BVH](BVH) leaf box holds one brick, and our [brick test](Brick-Test) runs for each candidate box ([Hardware ray tracing](Hardware-Ray-Tracing)).
- In the software tracer, the bricks are in a uniform grid, and the same brick test runs for each brick on the way of the ray ([decision](Decision-Grid-From-Boxes)).
- The paper does not give the bit layout of a brick. We designed two layouts ([Decision: brick layouts](Decision-Brick-Layouts)).
- In code, a brick layout is an encoding ([Encoding socket](Encoding-Socket)) and a primitive kind of the same name ([Plug-in system](Plugin-System)).
- The [min/max mipmap](Min-Max-Mipmap) and the [level of detail](Level-of-Detail) copies are not built yet.
