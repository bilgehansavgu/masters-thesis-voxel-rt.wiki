# Indirection buffer

The indirection buffer is one 1D list that holds the [runs](Run) of all columns that have more than one filled [voxel](Voxel). It belongs to a [brick](Brick).

For such a column, the cell of the [primary grid](Primary-Grid) stores a pointer to the first value and the number of values. In the buffer, the values of a column come first in ascending order, then the [attributes](Voxel-Attributes) of its samples.

Source: [Reichl et al. 2012](Paper-Reichl-2012), section 3.2 and figure 4.
