# Decision: null tracer as a baseline

Status: accepted
Date: 2026-11-10

## Context

Each tracer reads every [ray](Ray) from GPU memory and writes every [hit](Hit) back. That memory traffic costs time even if the search is free. Without a measure of it, a tracer's time mixes search cost with memory cost.

## Decision

Add a `null` [tracer](Tracers) that reads each ray and writes "no hit". It reports `findsHits() == false`, so the [correctness checks](Correctness-Checks) skip it, but the [benchmark](Benchmark-Protocol) measures it. The benchmark prints each tracer's time above the null time.

## Rejected options

- **Subtract a computed memory cost** (bytes divided by bandwidth). The real cost depends on caches and access patterns, so a computed value is not reliable.
- **No baseline.** Then a small search cost cannot be seen at all.

## Consequences

The first result shows why this matters: on the box field, the hardware tracer is only 0.003 ms above the floor, so step 0 measures memory traffic, not search ([Step 0 result](Result-Step0-Box-Field)).
