# The thesis question

In 2012, a group at TUM published a compact format that stores the surface of a 3D model as [voxels](Voxel): [Reichl et al. 2012](Paper-Reichl-2012). The professor thinks that newer voxel methods are not much better. The thesis tests how well the 2012 format works on a current GPU that has ray tracing hardware.

## Two tracers

A tracer is the part of the program that finds what each [ray](Ray) hits. The thesis compares two kinds:

- **Hardware tracer.** The GPU builds its own [BVH](BVH) around the data and walks it with its ray tracing circuits. See [Hardware ray tracing](Hardware-Ray-Tracing).
- **Software tracer.** We write our own [acceleration structure](Acceleration-Structure), shaped for voxels, and walk it in a compute shader (a general program that runs on the GPU, see [GPU execution](GPU-Execution)).

Both tracers use the same data and the same brick test (the code that finds where a ray hits inside one [brick](Brick)). So a difference in speed comes only from the search structure. The program enforces this with the [tracer socket](Tracer-Socket).

## Scope

- Voxels only. The rasterization part of the 2012 paper is left out (see [Open questions](Open-Questions)).
- Input is a triangle mesh, converted to voxels by our own tool.
- Models fit in GPU memory (in-core).
- All final numbers come from one laptop with an RTX 4070, under the [benchmark protocol](Benchmark-Protocol).

Next: [Roadmap](Roadmap).
