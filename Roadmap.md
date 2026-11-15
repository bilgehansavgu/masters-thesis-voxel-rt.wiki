# Roadmap

The work goes in steps. Each step ends with a result that you can see or measure, and each step needs the result of the step before it.

## The pipeline

```
Once for each model (offline):
  triangle mesh file -> voxelizer -> voxel file

When a model is loaded, and when the encoding is switched:
  voxel file -> encoding (2012 format, two layouts) -> buffers on the GPU

For each frame:
  camera rays -> tracer (hardware or software) -> hits -> shading -> image
```

See [Renderer overview](Renderer-Overview) for the frame part, which exists today.

## Step 0: test bench (done)

A Vulkan program that traces plain boxes in place of voxel [bricks](Brick). It has three [tracers](Tracers), a window, a [benchmark](Benchmark-Protocol), and [correctness checks](Correctness-Checks). Result: [Step 0: box field](Result-Step0-Box-Field).

## Step 1: build the voxel data (done, Dragon missing)

Why: the program had no voxel data. The 2012 format is the subject of the thesis, so it comes first.

What exists:
- The tool `thesis_model` reads a triangle mesh and writes a voxel file ([Voxelization](Voxelization), [decision on the file](Decision-Voxel-File)).
- The [encoding socket](Encoding-Socket) with the 2012 format in two bit layouts: attributes next to the heights, and attributes in their own buffer ([Decision: brick layouts](Decision-Brick-Layouts)).
- A test for every encoding: the decoded voxels equal the input.
- The renderer loads a voxel file, shows the bricks as boxes, and switches the encoding in the window.

Result: [Step 1: memory of the encoded Lucy](Result-Step1-Lucy-Memory).

Open: the Dragon model is not on the disk, so the comparison with the 30 MB of the paper is not done. The image shows bricks, not voxels, until step 2.

## Step 2: trace a ray inside a brick

Why: this step gives the first image of a real model, and the first comparison that means something, because each ray now does real work.

What: the brick test. The ray walks across the [primary grid](Primary-Grid) one cell at a time with a [DDA](DDA). In each cell, the code tests the ray against the [runs](Run) of that column. The software tracer also gets a plain [uniform grid](DDA) over the bricks, because a test of each brick for each ray is too slow.

Done when: both tracers show the same image of the model, the tests pass, and a first timing exists.

## Step 3: make each tracer as fast as possible

Why: a comparison is fair only if each side is at its best.

What:
- Inside a brick: the ray uses the [min/max mipmaps](Min-Max-Mipmap) to skip empty regions.
- Software tracer: a better structure replaces the plain grid, for example an [octree](Octree).
- Hardware tracer: different box sizes, for example one box for each brick or many smaller boxes.
- Second hardware tracer: a ray tracing pipeline with intersection shaders (see [Ray query vs ray tracing pipeline](Ray-Query-vs-Pipeline)).

Done when: a table shows the effect of each change alone (an ablation).

## Step 4: level of detail

Why: far parts of a model cover few pixels, so full detail there costs time and adds nothing to the image.

What: see [Level of detail](Level-of-Detail). The software tracer can select a level for each ray. The [BVH](BVH) of the hardware tracer holds a fixed set of boxes, so that tracer needs a different method.

Done when: a plot shows speed and image error against the distance to the camera.

## Step 5: other rays and other formats

Why: camera rays are orderly, because neighbor rays go almost the same way. Shadow rays and ambient occlusion rays go in scattered directions and stress a search structure in a different way. The thesis also needs one newer voxel format as a baseline.

What:
- Ray generators for shadow rays (from a surface point toward the light) and ambient occlusion rays (short rays that measure how open a point is).
- One other voxel format as the baseline. The choice depends on the papers that the professor meant ([Open questions](Open-Questions)).
- An OptiX tracer, if the professor wants OptiX numbers.

Done when: speed numbers exist for both ray types, and memory and speed numbers exist for the baseline format.

## Step 6: final measurements

Why: each claim in the thesis needs a number from one fixed method on one machine.

What: run each combination of tracer, format, model, and ray type on the RTX 4070 laptop under the [benchmark protocol](Benchmark-Protocol).

Done when: a results file exists for each claim in the thesis.

## To do now

1. Download the Stanford Dragon (the reconstruction, not the scans). Lucy is done.
2. ~~Before step 1 starts, agree on the bit layout of a brick.~~ Done on 2026-11-15: [two layouts](Decision-Brick-Layouts). A more compact third layout is open.
3. ~~Commit step 1, then put the commit hash on the step 1 result page.~~ Done on 2026-11-15: commit `7c9e58f`.
4. ~~Put the code under git, so that each results file names its code version.~~ Done on 2026-11-13.
