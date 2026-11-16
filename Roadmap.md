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

## Step 2: trace a ray inside a brick (done)

Why: this step gives the first image of a real model, and the first comparison that means something, because each ray now does real work.

What exists:
- The [brick test](Brick-Test): the ray walks the [primary grid](Primary-Grid) with a [DDA](DDA) and tests the [height cells](Height-Cell) and [runs](Run). It is written once for both bit layouts.
- The stored normal reaches the image. Each ray reads it once ([decision](Decision-Attributes-Read-Once)).
- The software tracer has a [uniform grid](DDA) over the boxes of the bricks ([decision](Decision-Grid-From-Boxes)).
- Tests that compare the tracers with an independent CPU method and with hand-computed rays ([decision](Decision-Cube-By-Cube-Check)).
- [Work counters](Work-Counters): how many bricks, cells and runs a ray needs.

Result: [Step 2: first image and first timing of Lucy](Result-Step2-Lucy-First-Timing). Both tracers show the same image. The hardware tracer is 2 to 5 times faster above the floor, because the plain grid of the software tracer steps through empty space.

Open: the numbers are from uncommitted code and from a laptop with other programs open. They must be measured again.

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

1. ~~Commit step 2.~~ Done on 2026-11-16: commit `529dbfd`. The numbers of the [step 2 result page](Result-Step2-Lucy-First-Timing) must still be measured again from committed code, with no other program open.
2. Find out why the first repeats of the first tracer are slow on Lucy 8192. The step 3 table needs a spread of a few percent.
3. Download the Stanford Dragon (the reconstruction, not the scans). Lucy is done.
4. A more compact third bit layout is open ([Decision: brick layouts](Decision-Brick-Layouts)).
