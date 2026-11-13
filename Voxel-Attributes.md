# Voxel attributes

The attributes of a stored [voxel](Voxel) are the values used for shading: the **normal** (the direction the surface faces) and the **color**.

A [height cell](Height-Cell) stores its attributes in the cell itself. Other columns store them in the [indirection buffer](Indirection-Buffer) after their [runs](Run). When a ray hits a voxel, the tracer reads the attributes with the index of that voxel.

How many bits each attribute gets is part of the brick layout we must design ([Roadmap](Roadmap) step 1).
