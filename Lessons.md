# Lessons

This page holds the bugs and surprises that taught us something, newest first. Each lesson says what happened, the cause, the fix, and what we learned.

Thesis chapter: implementation, discussion.

## The AABB layout bug

Date: 2026-11-10

**What happened.** On its first run, the agreement test ([Correctness checks](Measuring#correctness-checks)) showed that the hardware tracer saw only part of the scene.

**Cause.** The box list stored each [AABB](Ray-Tracing-Basics#aabb-and-slab-test) as `float3 min, pad, float3 max, pad` (32 bytes). The Vulkan BVH builder reads `VkAabbPositionsKHR`: six packed floats (`minX, minY, minZ, maxX, maxY, maxZ`, 24 bytes). So the builder read wrong corners for most boxes ([BLAS and TLAS](GPU-and-Hardware-RT#blas-and-tlas)).

**Fix.** The AABB is now six packed floats, then padding. A `static_assert` ties the C++ `core::Aabb` to `VkAabbPositionsKHR`, and the layout test compares the C++ and Slang field offsets.

**Lesson:**

- Data that crosses between C++, shaders and the driver needs a check of its byte layout at build time, not only a test of the results.
- Without the agreement test, the first benchmark numbers would have been wrong, and nobody would have known.

## Include order and clang-format

Date: 2026-11-10

**What happened.** After `.clang-format` was added, sorting the includes broke the build.

**Cause.** Some headers depend on other headers that come first: `TracyVulkan.hpp` needs `vulkan.h` before it, and `powrprof.h` needs `windows.h` before it. clang-format sorts includes alphabetically inside a block, so it moved them into the wrong order.

**Fix.** Put the dependent header in its own include block (an empty line between blocks), with a comment that says why. clang-format sorts only inside a block.

**Lesson.** An automatic formatter can change the meaning of C++ code when headers depend on order. Keep such includes in separate blocks and explain why. The test `format_check` ([Correctness checks](Measuring#correctness-checks)) enforces the format.
