# Decision: plug-ins registered by CMake

Status: accepted
Date: 2026-11-10

## Context

New [tracers](Tracers) must plug in without a change to existing code ([Plug-in system](Plugin-System)). The program needs a list of all tracers, by name.

## Decision

Each tracer folder calls `thesis_register_plugin(...)` in its `CMakeLists.txt`. At build time, [`ThesisPlugins.cmake`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/cmake/ThesisPlugins.cmake) writes a C++ file that calls the registration function of each tracer.

## Rejected options

- **Static self-registration** (a global object in each tracer file that registers it at start-up). The linker removes object files from static libraries if nothing refers to them, so a tracer can disappear without an error. The start-up order of globals is also not defined.
- **A hand-written list** in `main.cpp`. Each new tracer would change existing code.

## Consequences

Adding a tracer is one new folder and one line in `src/tracers/CMakeLists.txt`. The registration is explicit code that a debugger can step through.
