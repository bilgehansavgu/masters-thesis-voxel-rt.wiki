# Lesson: include order and clang-format

Date: 2026-11-10

## What happened

After `.clang-format` was added, sorting the includes broke the build.

## Cause

Some headers depend on other headers that come first:
- `TracyVulkan.hpp` needs `vulkan.h` before it.
- `powrprof.h` needs `windows.h` before it.

clang-format sorts includes alphabetically inside a block, so it moved them into the wrong order.

## Fix

Put the dependent header in its own include block (an empty line between blocks), with a comment that says why. clang-format sorts only inside a block.

## Lesson

An automatic formatter can change the meaning of C++ code when headers depend on order. Keep such includes in separate blocks and explain why.

Related: [Correctness checks](Correctness-Checks) (`format_check`).
