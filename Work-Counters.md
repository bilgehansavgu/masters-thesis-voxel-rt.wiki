# Work counters

The work counters count what one [ray](Ray) causes inside a [tracer](Tracers). A time says how long a frame took. The counters say why.

| Counter | What it counts |
|---|---|
| Primitive tests | The primitives that the ray was tested against. For a voxel model, these are [bricks](Brick). |
| Cells | The cells of [primary grids](Primary-Grid) that the ray visited ([Brick test](Brick-Test)). |
| Runs | The [runs](Run) that the ray was tested against. |
| Cell kind at the hit | [Height cell](Height-Cell), pointer cell with one run, or pointer cell with several runs. |

## The counting variant

The build compiles each tracer shader twice. The timed variant has no counters: the counter struct is empty and each call does nothing. The counting variant is compiled with `THESIS_COUNT_WORK` and writes 16 bytes of counters for each ray. It finds the same hits, and a test makes sure of that. It is slower, so it is never timed.

Code: [`work.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/work.slang), `ITracer::traceCounting` in [`Tracer.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracing/include/thesis/tracing/Tracer.h).

## Where the counters show up

- In the window, the views 6 to 9 show one counter each as colors. View 9 uses the colors of figure 7 in [Reichl et al. 2012](Paper-Reichl-2012): green for one voxel in the column, blue for one run, red for several runs.
- The benchmark runs the counting variant from 8 points of the orbit, after the timed repeats. The results file holds the means for all rays and for the rays with a hit, the largest values, and the number of hits for each cell kind ([Benchmark protocol](Benchmark-Protocol)).

![Cells visited by each ray on Lucy at 2048 voxels: blue is few, red is 64](images/step2-cells-visited.png)

## Rejected option

Counters in the timed shader. Each counter is a register and an addition in the innermost loop, and it changes the time that the thesis measures.

## Not counted

The steps of the tracer through its own structure are not counted: grid cells in the software tracer, BVH nodes in the hardware tracer. The hardware does not report its node visits, so the two tracers could not be compared on that number.
