# Results

This page holds the measurements of the thesis, one section for each step, newest first. Each section names its date, its commit and its machine ([decision](Measuring#decision-results-name-their-commit)), its setup, its numbers, and what the numbers show and do not show. The method is on the page [Measuring](Measuring).

Thesis chapter: evaluation.

| Step | What it measured | Can go into the thesis? |
|---|---|---|
| [Step 2](#step-2-first-image-and-first-timing-of-lucy) | First image and first timing of Lucy, both tracers | No: dirty build, other programs open |
| [Step 1](#step-1-memory-of-the-encoded-lucy) | Memory of Lucy in both bit layouts | Yes: commit `7c9e58f` |
| [Step 0](#step-0-box-field) | Box field, three tracers | No: taken before git |

## Step 2: first image and first timing of Lucy

Date: 2026-11-16 · Commit: `529dbfd`. The numbers were taken from this code before it was committed, so the results files name `7c9e58f` and say "dirty". · Machine: laptop, RTX 4070 Laptop GPU, driver 621.14

The results files are `Renderer/results/20261116-0938*.json` to `20261116-0941*.json`, one file for each tracer and run.

These numbers are a first measurement. They cannot go into the thesis as they are. The part "What it does not show" gives the reasons.

### The image

![Lucy at 2048 voxels, shaded with the stored normals](images/step2-lucy-2048.png)

Lucy at 2048 voxels, lit with the stored normals. The hardware tracer with the inline layout and the software tracer with the split layout give this image. The two images do not differ in any pixel. The same is true for Lucy at 8192 voxels:

![A part of Lucy at 8192 voxels](images/step2-lucy-8192-close.png)

The view "Voxel faces" lights each hit with the face of the voxel cube. It shows that the surface is made of cubes:

![Voxel faces, close to the surface at 2048 voxels](images/step2-voxel-faces.png)

### Setup

- Models: Lucy at 2048 and at 8192 voxels, sampled rule, bricks of 32 ([step 1](#step-1-memory-of-the-encoded-lucy)).
- Encodings: `brick2012_inline` and `brick2012_split` ([Bit layouts](The-2012-Format#bit-layouts)).
- Tracers: `hardware`, `software` (the [grid tracer](Software-Tracers#grid-tracer)), `null`.
- Rays: 1920 × 1080 camera rays for each frame.
- Method: [benchmark protocol](Measuring#benchmark-protocol) with default options, 5 repeats of 240 frames.
- Two orbits. The standard orbit shows the whole model, and 5.5 % of the rays hit it. The close orbit is at 0.35 times that distance (`--camera 35 30 0.35`), and 24 % of the rays hit.

### Time for each frame

Each value is the median time of the trace step in milliseconds. "Above the floor" is the time minus the time of the [null tracer](Measuring#decision-null-tracer-as-floor).

Standard orbit:

| Model | Encoding | null | hardware | software | hardware above the floor | software above the floor |
|---|---|---|---|---|---|---|
| Lucy 2048 | inline | 0.442 | 0.548 | 0.673 | 0.106 | 0.230 |
| Lucy 2048 | split | 0.425 | 0.531 | 0.639 | 0.106 | 0.214 |
| Lucy 8192 | inline | 0.441 | 0.947 | 1.679 | 0.506 | 1.238 |
| Lucy 8192 | split | 0.449 | 0.892 | 1.675 | 0.443 | 1.226 |

Close orbit:

| Model | Encoding | null | hardware | software | hardware above the floor | software above the floor |
|---|---|---|---|---|---|---|
| Lucy 2048 | inline | 0.447 | 0.744 | 1.302 | 0.297 | 0.855 |
| Lucy 2048 | split | 0.445 | 0.751 | 1.276 | 0.305 | 0.830 |
| Lucy 8192 | inline | 0.430 | 1.105 | 3.161 | 0.675 | 2.731 |
| Lucy 8192 | split | 0.449 | 1.044 | 3.426 | 0.595 | 2.978 |

### Work of a ray that hits

These numbers come from the [work counters](Measuring#work-counters). They are means over the rays with a hit. They are the same for both encodings, because both encodings store the same cells and runs.

| Model, orbit | Tracer | Bricks tested | Cells visited | Runs tested |
|---|---|---|---|---|
| Lucy 2048, standard | hardware | 2.19 | 17.16 | 2.20 |
| Lucy 2048, standard | software | 2.60 | 16.52 | 2.14 |
| Lucy 8192, standard | hardware | 1.92 | 16.50 | 0.35 |
| Lucy 8192, standard | software | 2.58 | 16.10 | 0.35 |
| Lucy 2048, close | hardware | 2.17 | 17.72 | 3.28 |
| Lucy 2048, close | software | 2.74 | 17.32 | 3.22 |
| Lucy 8192, close | hardware | 1.92 | 16.27 | 0.43 |
| Lucy 8192, close | software | 2.67 | 15.90 | 0.42 |

The largest values for one ray were 48 bricks, 649 cells and 240 runs.

Kind of the cell in which the hit was found, standard orbit:

| Model | Height cell | Pointer cell, one run | Pointer cell, several runs |
|---|---|---|---|
| Lucy 2048 | 83.0 % | 9.7 % | 7.3 % |
| Lucy 8192 | 96.8 % | 2.8 % | 0.4 % |

![Kind of the cell at the hit: green height cell, blue one run, red several runs](images/step2-cell-kind.png)

### The search structures

| | Lucy 2048 | Lucy 8192 |
|---|---|---|
| Bricks | 5,369 | 93,970 |
| Grid of the software tracer: memory | 0.22 MiB | 12.96 MiB |
| Grid of the software tracer: build on the CPU | 0.35 ms | 14 to 19 ms |
| BVH of the hardware tracer: memory | 0.20 MiB | 3.36 MiB |
| BVH of the hardware tracer: build on the GPU | 1.3 to 7.4 ms | 5.1 to 6.8 ms |

### What it means

- The image is right. Both tracers and both encodings give the same pixels. The tests compare the tracers with an independent CPU method, and all rays agree ([cube-by-cube check](Measuring#decision-cube-by-cube-check)).
- The hardware tracer is faster than the software tracer in every run. Above the floor, the factor is about 2 on Lucy 2048 in the standard orbit and 4 to 5 on Lucy 8192 in the close orbit.
- The work inside the bricks is almost the same for both tracers: about 16 to 17 cells for a ray that hits. So the difference in time comes from the search for the bricks, not from the [brick test](The-2012-Format#brick-test).
- The grid of the software tracer is the likely cause. At 8192 voxels it has 150 × 256 × 86 cells, and most of them are empty. The ray steps through each empty cell on its way. The BVH skips empty space in a few steps.
- The software tracer tests more bricks than the hardware tracer. The grid gives it every brick of a cell on the ray, also a brick whose box the ray misses. The BVH gives the hardware tracer only bricks whose box the ray touches.
- The hardware tracer visits a few more cells. The BVH does not give the bricks in order of distance, so the ray sometimes walks a farther brick first.
- A ray that hits visits about 16 cells of primary grids before the hit. The [min/max mipmap](The-2012-Format#minmax-mipmap) of step 3 aims at this number.
- The paper is right about the cells: at 8192 voxels, 97 % of the hits are in height cells. Its figure 7 shows the same.
- The memory of the search structure is small for both tracers: 13 MiB and 3.4 MiB next to 305 to 377 MiB of brick data.

### What it does not show

- A fair comparison. The software tracer has the plainest structure that works, and no tracer skips empty cells inside a brick. Step 3 of the [Roadmap](Roadmap) makes each tracer as fast as possible.
- A difference between the two layouts. The times of inline and split differ by less than the spread of the runs.
- Stable numbers. Other programs ran on the laptop during the benchmark. The software tracer, which runs first, was slow in its first one or two repeats on Lucy 8192. The spread between repeats reached 60 % for the software tracer and 20 % for the hardware tracer. The last three repeats of each run agree within about 5 %.
- Numbers with a clean commit. Each results file must name a clean commit. These files do not. The step 3 measurement repeats this configuration from committed code.
- Other rays. All rays are camera rays. Shadow rays and ambient occlusion rays are step 5.
- The Dragon. That model is not on the disk yet.

## Step 1: memory of the encoded Lucy

Date: 2026-11-15 · Commit: `7c9e58f` · Machine: laptop, 24 CPU threads, RTX 4070

The results files are `Renderer/results/20261115-095954_model_lucy-2048.json`, `20261115-095955_model_lucy-2048.json` (conservative rule) and `20261115-100006_model_lucy-8192.json`.

### Setup

- Model: Lucy from the Stanford 3D Scanning Repository, 28,055,742 triangles.
- Tool: `thesis_model voxelize --up-axis z`, then `thesis_model report`.
- [Voxelization](The-2012-Format#voxelization): the sampled rule, if not stated differently. Bricks of 32 voxels.
- Encodings: `brick2012_inline` and `brick2012_split` ([Bit layouts](The-2012-Format#bit-layouts)).
- Memory is the sum of all buffers that go to the GPU, the boxes of the bricks included. No [level of detail](The-2012-Format#level-of-detail) data.

### Numbers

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

### What it means

- The claim of the paper holds at high resolution: at 8192 voxels, 98 % of the cells that are not empty are [height cells](The-2012-Format#height-cell).
- The sampled rule matters. With the conservative rule, 37 % of the cells need [runs](The-2012-Format#run).
- The split layout is 19 % smaller than the inline layout, because its cells are half as large.
- Both layouts are larger than the paper. Its table 1 gives 0.74 GB for all Lucy data and 0.57 GB for the triangles, which leaves about 0.17 GB for the sample data with level of detail. Our 0.30 GB and 0.38 GB have no level of detail. The comparison is rough: the paper does not give its voxel count or its attribute sizes.
- The cells take most of the space, and 42 % of them are empty. This is where a more compact layout can win ([two bit layouts](The-2012-Format#decision-two-bit-layouts)).

### What it does not show

- Speed. The first timing is in [step 2](#step-2-first-image-and-first-timing-of-lucy).
- The Dragon. That model is not on the disk yet.

## Step 0: box field

Date: 2026-11-10 · Commit: none (taken before git) · Machine: laptop RTX 4070

### Setup

- Scene: 382 boxes in a field (the step 0 stand-in for bricks).
- Rays: 1920 × 1080 camera rays per frame.
- Tracers: `null`, `hardware`, `software`. In step 0 the software tracer tested every box for every ray.
- Method: [benchmark protocol](Measuring#benchmark-protocol) with default options.

### Numbers

| Tracer | Time per frame | Above the null floor |
|---|---|---|
| `null` | 0.431 ms | 0 |
| `hardware` | 0.434 ms | 0.003 ms |
| `software` | 5.560 ms | 5.129 ms |

The spread between repeats was under 1%.

### What it means

- The hardware tracer is only 0.003 ms above the null floor. On this easy scene the [BVH](Ray-Tracing-Basics#bvh) walk costs almost nothing, so the frame time is memory traffic: about 100 MB of rays and hits per frame.
- The software tracer is slow because it still tests every box for every ray.
- These numbers say nothing about voxels. The first comparison that means something comes in step 2, when each ray does real work inside a brick.
- No commit is recorded, so these numbers cannot go into the thesis as they are.
