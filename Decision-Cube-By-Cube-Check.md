# Decision: a CPU test of every voxel cube checks the brick test

Status: accepted
Date: 2026-11-16

## Context

The agreement test compares the tracers with each other ([Correctness checks](Correctness-Checks)). All tracers run the same [brick test](Brick-Test). If the brick test is wrong, all tracers are wrong in the same way, and the agreement test passes.

## Decision

A test compares the tracers with an answer that shares no code with them. For each ray, C++ code on the CPU tests the ray against the cube of every filled voxel of the model, one after the other, in double precision. It uses no encoding, no [DDA](DDA) and no search structure. Each tracer must return the same distance, the same brick, the same face and the normal of the same voxel, for every encoding.

The code is in the test folder only: [`CubeByCubeTracer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/CubeByCubeTracer.cpp). It runs on small models, because its cost is rays × voxels.

Rays with hand-computed answers on four voxels add a second, independent answer: [`TestBrickTracing.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestBrickTracing.cpp).

## Rejected options

- **Only the agreement test.** It cannot find a bug that all tracers share.
- **Only hand-computed rays.** A person can compute a few tens of rays. That does not reach every case of a walk through thousands of cells.
- **A CPU copy of the brick test.** A copy has the same logic, so it can have the same bug.

## Consequences

- The thesis can state that the brick test is correct against an independent method, not only that the tracers agree.
- This is not a CPU renderer. It is not built into the program and it produces no numbers for the thesis.
- The models of the test are small: a sphere at 64 voxels and synthetic voxel patterns.

## First result

On 2026-11-16 the test ran 208,896 rays for each tracer and each encoding, on four models from four or five viewpoints. Every ray gave the same hit as the CPU test: no ray differed in hit or miss, distance, brick, face or normal.
