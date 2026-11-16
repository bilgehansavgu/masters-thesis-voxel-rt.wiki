# Decision: two bit layouts for the 2012 brick

Status: accepted, first version. A more compact layout is open (see Consequences).
Date: 2026-11-15

## Context

[Reichl et al. 2012](Paper-Reichl-2012) describes the parts of a [brick](Brick) but gives no bit layout. The thesis also asks where the [attributes](Voxel-Attributes) belong: next to the heights, as in the paper, or in their own buffer. A ray reads heights in every cell that it visits, but it reads an attribute only once, at the hit.

## Decision

Both layouts exist as two encodings ([Encoding socket](Encoding-Socket)). They store the same cells and [runs](Run). Only the place of the normals differs, so a comparison measures that one difference.

Common to both:

- A brick has N × N × N voxels, with N = 8, 16 or 32.
- The primary axis of a brick is the axis along which its normals point the most.
- A cell of the [primary grid](Primary-Grid) is one of three kinds, in its lowest 2 bits: empty, height (one voxel), or pointer (more than one voxel).
- A run is one 16-bit word: 6 bits for the first height, 6 bits for the length minus 1, and 1 bit that marks the last run of the column.
- A brick table holds one record of 16 bytes for each brick: its position in the grid, its primary axis, and where its data starts in each buffer. A tracer reaches a brick only through this record. This is the indirection that loading on demand needs later.
- A normal takes 16 bits.

| | `brick2012_inline` (paper) | `brick2012_split` |
|---|---|---|
| Cell size | 32 bits | 16 bits |
| Height cell | kind, height, normal | kind, height |
| Pointer cell | kind, offset of 30 bits | kind, offset of 14 bits |
| [Indirection buffer](Indirection-Buffer), for each pointer column | its runs, then its normals | the index of its first normal, then its runs |
| Extra words for each brick | none | N words: the number of height cells before each row |
| Attribute buffer | none | all normals of the brick: height cells first, then pointer columns |

In the split layout, the code finds the normal of a height cell from the row word plus the number of height cells before it in its row.

The one place where every bit is written is [`Brick2012.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shared/include/thesis/shared/Brick2012.h). The encoder and the shaders read that file. The shader code for both layouts is on the page [Brick test](Brick-Test).

## Rejected options

- **Fix the bit widths before any measurement.** The right widths depend on how many cells are of each kind. The step 1 statistics give these numbers.
- **A height cell that holds one run of any length.** It is possible only in the split layout, so the two layouts would differ in two things at once.
- **A split layout with 32-bit cells that hold the index of the normal.** The cell is then as large as in the inline layout, and a ray reads as many bytes in each cell.

## Consequences

- The split layout cannot store a brick whose run data needs more than 16,383 words. The encoder stops with an error for such a brick. A full 3D checkerboard reaches this limit. Scanned surfaces do not come near it.
- Both layouts are larger than the paper reports: 45 and 56 bits for each voxel on Lucy ([Result: step 1](Result-Step1-Lucy-Memory)). The cells take most of the space. 42 % of the cells are empty, and a height cell uses only 8 of the 16 bits in the split layout.
- The first timing shows no difference in speed between the two layouts that is larger than the spread of the runs ([Result: step 2](Result-Step2-Lucy-First-Timing)). The split layout is 19 % smaller.
- Two changes are open for a third encoding: a cell of 8 bits in the split layout, and no storage for empty cells.
- The primary axis rule of the paper costs little: the best axis for each brick gives 10 % fewer pointer cells on Lucy at 8192 voxels, and pointer cells are under 1 % of all cells there. No switch for the rule exists.
