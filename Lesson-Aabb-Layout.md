# Lesson: the AABB layout bug

Date: 2026-11-10

## What happened

On its first run, the [agreement test](Correctness-Checks) showed that the hardware tracer saw only part of the scene.

## Cause

The box list stored each [AABB](Slab-Test) as `float3 min, pad, float3 max, pad` (32 bytes). The Vulkan BVH builder reads `VkAabbPositionsKHR`: six packed floats (`minX, minY, minZ, maxX, maxY, maxZ`, 24 bytes). So the builder read wrong corners for most boxes ([BLAS and TLAS](BLAS-and-TLAS)).

## Fix

The AABB is now six packed floats, then padding. A `static_assert` ties the C++ `core::Aabb` to `VkAabbPositionsKHR`, and the layout test compares the C++ and Slang field offsets.

## Lesson

- Data that crosses between C++, shaders and the driver needs a check of its byte layout at build time, not only a test of the results.
- Without the agreement test, the first benchmark numbers would have been wrong, and nobody would have known.
