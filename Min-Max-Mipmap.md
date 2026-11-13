# Min/max mipmap

A min/max mipmap is a stack of smaller and smaller 2D grids over the [primary grid](Primary-Grid) of a [brick](Brick). Each cell of a coarser level stores the lowest and the highest height found in the 2 × 2 cells below it.

A [ray](Ray) checks a coarse cell first. If the ray passes completely above the maximum or completely below the minimum of that cell, no voxel in the cell can be hit, and the ray skips all the fine cells under it at once.

The paper builds one such stack per brick in the preprocess. In the thesis, this is part of step 3 ([Roadmap](Roadmap)).

Source: [Reichl et al. 2012](Paper-Reichl-2012), section 4.1.
