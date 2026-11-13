# Level of detail (LoD)

Level of detail means using coarser data for parts of a model that are far from the camera. A far part covers few pixels, so full detail there costs time and adds nothing to the image.

## How the paper builds it

[Reichl et al. 2012](Paper-Reichl-2012) merges each group of 2 × 2 × 2 [bricks](Brick) into one new brick with a [primary grid](Primary-Grid) at half the resolution. A coarse [voxel](Voxel) is filled if at least one of the fine voxels it covers is filled; its [attributes](Voxel-Attributes) are the average. This repeats up to a chosen level. The result is a sparse [octree](Octree) of bricks along the surface.

## In the thesis

Step 4 of the [Roadmap](Roadmap). The software tracer can pick a level for each ray. The hardware tracer's [BVH](BVH) holds a fixed set of boxes, so it needs a different method.
