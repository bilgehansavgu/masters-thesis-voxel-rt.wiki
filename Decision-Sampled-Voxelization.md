# Decision: the sampled rule is the default voxelization

Status: accepted
Date: 2026-11-15

## Context

The voxelizer must decide which voxels count as filled ([Voxelization](Voxelization)). The 2012 format is compact only if most columns of a [brick](Brick) hold one voxel, because only then is a cell a [height cell](Height-Cell).

The paper says that its data "basically contains a conservative voxelization". The method that it describes is different: it looks at the surface along three axes, one sample for each grid column, and fills the voxel at each sample.

## Decision

The default is the sampled rule, which is the method that the paper describes. The conservative rule stays as an option (`--rule conservative`).

## Rejected options

- **Conservative rule as the default.** It fills every voxel that a triangle touches. On Lucy at 2048 voxels, 37 % of the cells then need runs, against 5 % with the sampled rule ([Result: step 1](Result-Step1-Lucy-Memory)). The paper reports that most cells hold one sample (its figure 7), which the conservative rule does not reproduce.
- **One axis only.** A surface seen edge-on along that axis gets no samples, so rays pass through it.

## Consequences

- The plan for step 1 named the conservative rule. This decision replaces that.
- A surface is one voxel thick in most places. A test proves that it still has no holes for rays.
- Two triangles that share an edge must never both reject a sample on that edge. The voxelizer computes the edge test in one fixed order for both triangles, so the two results are exact opposites.
