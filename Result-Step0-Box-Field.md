# Result: step 0, box field

Date: 2026-11-10 · Commit: none (taken before git) · Machine: laptop RTX 4070

## Setup

- Scene: 382 boxes in a field (the step 0 stand-in for [bricks](Brick)).
- Rays: 1920 × 1080 camera rays per frame.
- Tracers: `null`, `hardware`, `software` ([Tracers](Tracers)).
- Method: [benchmark protocol](Benchmark-Protocol) with default options.

## Numbers

| Tracer | Time per frame | Above the null floor |
|---|---|---|
| `null` | 0.431 ms | 0 |
| `hardware` | 0.434 ms | 0.003 ms |
| `software` | 5.560 ms | 5.129 ms |

The spread between repeats was under 1%.

## What it means

- The hardware tracer is only 0.003 ms above the [null floor](Decision-Null-Tracer). On this easy scene the [BVH](BVH) walk costs almost nothing, so the frame time is memory traffic: about 100 MB of rays and hits per frame.
- The software tracer is slow because it still tests every box for every ray.
- These numbers say nothing about voxels. The first comparison that means something comes in step 2, when each ray does real work inside a brick ([Roadmap](Roadmap)).
- No commit is recorded, so these numbers cannot go into the thesis as they are ([decision](Decision-Results-Name-Commit)).
