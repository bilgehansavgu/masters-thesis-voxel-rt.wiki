# Benchmark protocol

The benchmark (`thesis_renderer.exe --benchmark`) follows a fixed method, so that numbers from different days can be compared. Code: [`Benchmark.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/Benchmark.cpp).

1. **GPU time only.** Each step is measured with [timestamp queries](Timestamp-Query).
2. **Warm-up until the clock is stable.** An idle laptop GPU runs at about 210 MHz and needs seconds to reach about 2,520 MHz. The warm-up runs for at least `--warmup` seconds (default 3) and until the GPU clock is stable within 1% for 4 readings, at most `--warmup-max` seconds (default 20). The results say if the clock settled. The system state is recorded after the warm-up.
3. **Median of repeats.** The camera makes `--repeats` full orbits (default 5) of 240 frames each. The orbit starts at yaw 35 and pitch 30 degrees, at the distance that shows the whole scene. The option `--camera <yaw> <pitch> <factor>` changes the start and the distance, and the results file records it. The reported value is the median of the repeat medians, so one slow frame does not move it. The GPU clock is recorded after each repeat.
4. **Everything recorded.** Each results file (`results/<time>_<tracer>_<encoding>.json`) stores the GPU, driver, clocks, temperature, power draw and limit, charger state, Windows power plan and mode, memory use, the build configuration, the git commit, and every frame time. See [Each results file names its commit](Decision-Results-Name-Commit).
5. **Validation off.** The `--validation` flag is for correctness only; it slows the GPU.
6. **A floor to subtract.** The [null tracer](Decision-Null-Tracer) measures the cost of moving rays and hits through memory. The benchmark prints each tracer's time above this floor.
7. **Work counted after the timing.** After the timed repeats of a tracer, the benchmark runs the counting variant of its shader from 8 points of the orbit. The results file gets the [work counters](Work-Counters): the share of rays that hit, and the bricks, cells and runs for each ray. This pass is not timed.

## Rules for thesis numbers

- Laptop plugged in.
- Same Windows power mode for all runs.
- No other programs running.
- Clean build (the results file must not say "dirty").

## Known problem

On Lucy at 8192 voxels, the first one or two repeats of the first tracer were slower than the later repeats, with a settled GPU clock ([Result: step 2](Result-Step2-Lucy-First-Timing)). The cause is not known yet. Until it is, read the spread between repeats in the results file before you use a number.

Related: [Step 0 result](Result-Step0-Box-Field), [Step 2 result](Result-Step2-Lucy-First-Timing).
