# Result: step 1, memory of the encoded Lucy

Date: 2026-11-15 · Commit: `7c9e58f` · Machine: laptop, 24 CPU threads, RTX 4070

The results files are `Renderer/results/20261115-095954_model_lucy-2048.json`, `20261115-095955_model_lucy-2048.json` (conservative rule) and `20261115-100006_model_lucy-8192.json`. Each file names the commit ([decision](Decision-Results-Name-Commit)).

## Setup

- Model: Lucy from the Stanford 3D Scanning Repository, 28,055,742 triangles.
- Tool: `thesis_model voxelize --up-axis z`, then `thesis_model report`.
- [Voxelization](Voxelization): the sampled rule, if not stated differently. Bricks of 32 voxels.
- Encodings: `brick2012_inline` and `brick2012_split` ([Decision: brick layouts](Decision-Brick-Layouts)).
- Memory is the sum of all buffers that go to the GPU, the boxes of the bricks included. No [level of detail](Level-of-Detail) data.

## Numbers

| Model | Voxels | Bricks | Empty cells | Height cells | Pointer cells |
|---|---|---|---|---|---|
| Lucy 2048 | 3,539,806 | 5,369 | 43.8 % | 51.3 % | 4.9 % |
| Lucy 8192 | 56,727,672 | 93,970 | 42.2 % | 56.9 % | 0.9 % |
| Lucy 2048, conservative rule | 6,159,772 | 5,422 | 43.0 % | 19.9 % | 37.2 % |

| Model | Inline: size | Inline: bits per voxel | Split: size | Split: bits per voxel |
|---|---|---|---|---|
| Lucy 2048 | 23.4 MiB | 55.4 | 19.1 MiB | 45.2 |
| Lucy 8192 | 377.0 MiB | 55.8 | 305.2 MiB | 45.1 |
| Lucy 2048, conservative rule | 35.3 MiB | 48.1 | 31.1 MiB | 42.3 |

Buffers of Lucy 8192, in MiB:

| Buffer | Inline | Split |
|---|---|---|
| Cells | 367.1 | 183.5 |
| Attributes | (in the cells) | 108.2 |
| Indirection | 5.6 | 9.2 |
| Boxes of the bricks | 2.9 | 2.9 |
| Brick table | 1.4 | 1.4 |

Times for Lucy 8192 on the CPU: 3.6 s to voxelize and about 1.5 s to encode in each layout. The decoded voxels equal the input for both encodings and all three models.

## What it means

- The claim of the paper holds at high resolution: at 8192 voxels, 98 % of the cells that are not empty are [height cells](Height-Cell).
- The sampled rule matters. With the conservative rule, 37 % of the cells need [runs](Run).
- The split layout is 19 % smaller than the inline layout, because its cells are half as large.
- Both layouts are larger than the paper. Its table 1 gives 0.74 GB for all Lucy data and 0.57 GB for the triangles, which leaves about 0.17 GB for the sample data with level of detail. Our 0.30 GB and 0.38 GB have no level of detail. The comparison is rough: the paper does not give its voxel count or its attribute sizes.
- The cells take most of the space, and 42 % of them are empty. This is where a more compact layout can win ([Decision: brick layouts](Decision-Brick-Layouts)).

## What it does not show

- Speed. The first timing is on the page [Result: step 2](Result-Step2-Lucy-First-Timing).
- The Dragon. That model is not on the disk yet.
