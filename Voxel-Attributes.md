# Voxel attributes

The attributes of a stored [voxel](Voxel) are the values used for shading: the **normal** (the direction the surface faces) and the **color**.

A [height cell](Height-Cell) stores its attributes in the cell itself. Other columns store them in the [indirection buffer](Indirection-Buffer) after their [runs](Run). When a ray hits a voxel, the tracer reads the attributes with the index of that voxel.

## In the thesis

Today a voxel has one attribute: the normal, in 16 bits. The models that we use have no colors. The 16 bits hold the normal in the octahedral mapping: the direction is projected onto an octahedron (a shape with eight triangle faces), the octahedron is unfolded into a square, and each of the two square coordinates gets 8 bits. The largest error is about one degree.

A tracer reads the normal once for each ray, after it knows the closest hit ([decision](Decision-Attributes-Read-Once)). The shading decodes it.

The place of the attributes is a choice that the thesis measures. One layout stores them as the paper does. A second layout stores them in a separate buffer ([Decision: brick layouts](Decision-Brick-Layouts)).
