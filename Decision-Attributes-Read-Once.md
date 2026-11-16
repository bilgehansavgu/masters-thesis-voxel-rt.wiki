# Decision: the normal is read once for each ray

Status: accepted
Date: 2026-11-16

## Context

A [hit](Hit) needs the stored normal of the voxel for shading ([Voxel attributes](Voxel-Attributes)). Before step 2 the hit had no field for it. The two brick layouts differ only in the place of the normals ([Decision: brick layouts](Decision-Brick-Layouts)), so the read of the normal is the one cost that a comparison of the layouts measures.

The hardware tracer does not get the bricks in order of distance. It can test several bricks for one ray before it knows the closest hit.

## Decision

The primitive contract has two functions ([Decision: primitive kinds](Decision-Primitive-Kinds)):

- `intersectPrimitive` finds the hit in one primitive. It returns the distance, the face, and a small number that says where inside the primitive the hit is. For a brick, that number holds the cell and the height of the voxel.
- `primitiveAttributes` reads what the kind stores for that place. For a brick, it returns the packed normal.

A tracer calls `intersectPrimitive` for each candidate primitive. It calls `primitiveAttributes` once, after the search, for the closest hit only. Both tracers do this through the same shader struct, `ClosestHit`. The normal goes into the field `attributes` of the hit, and the shading decodes it.

Code: [`closest.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/closest.slang), [`Hit.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shared/include/thesis/shared/Hit.h).

## Rejected options

- **Read the normal inside the brick test, at every candidate hit.** The hardware tracer would read normals of hits that it drops later. The number of reads would depend on the order in which the BVH gives the bricks.
- **Read the normal in the shading step.** The shading is shared by all primitive kinds and does not know the buffers of an encoding. The time of the read would also leave the trace time, which is the number that the thesis compares.

## Consequences

- Each ray with a hit pays for one read of the normal, in every tracer.
- In the split layout that read is longer. The code reads the row word and then counts the height cells before the hit cell in its row, up to N - 1 cells.
- A primitive kind without stored attributes, such as `box`, returns 0. The shading then uses the normal of the face.
