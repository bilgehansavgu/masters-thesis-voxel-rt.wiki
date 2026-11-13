# Decision: each results file names its commit

Status: accepted
Date: 2026-11-13

## Context

Each claim in the thesis needs a number that can be traced back to the exact code that produced it.

## Decision

- At build time, [`GitInfo.cmake`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/cmake/GitInfo.cmake) writes the current git commit and a "dirty" flag into a header. Each results file stores both ([Benchmark protocol](Benchmark-Protocol)).
- The dirty check looks only at files inside `Renderer/`. The repository root also holds other files; a change there must not mark results as dirty.
- Results files are not in git yet (`Renderer/results/` is ignored). Thesis-grade results are added on purpose when they exist, and each one gets a `Result-` page in this wiki.

## Rejected options

- **Version numbers by hand.** They are easy to forget.
- **Commit all results files.** Most runs are experiments, and the step 0 files name no commit.

## Consequences

A number taken from a dirty build cannot go into the thesis. The [step 0 numbers](Result-Step0-Box-Field) are from before git and are for orientation only.
