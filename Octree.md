# Octree

An octree is a tree where each node is a cube, and each inner node splits its cube into eight equal smaller cubes. Empty cubes are not split, so large empty regions cost one node.

A [ray](Ray) walks the tree from the root and visits only the children it passes through, in front-to-back order. The classic GPU voxel octree is [Laine and Karras 2010](Paper-Laine-Karras-2010).

In the thesis, an octree over [bricks](Brick) is one candidate for the software tracer in step 3 ([Roadmap](Roadmap)).

Related: [Acceleration structure](Acceleration-Structure), [Uniform grid and DDA](DDA).
