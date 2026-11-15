# Correctness checks

A speed comparison has no value if one tracer gives wrong answers. These checks run with `ctest` and live in [`tests/`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/tree/main/Renderer/tests).

## Tests

- **Agreement test** (`all tracers agree on the box field`): the same 307,200 rays from five camera positions go through every tracer that finds hits. The [hits](Hit) must match: same primitive, same distance, same face. Code: [`TestAgreement.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestAgreement.cpp).
- **Known-answer test** (`tracers return hand-computed hits`): nine rays whose answers were computed by hand, including rays along an axis and rays limited by `tMin` or `tMax`. This finds bugs that all tracers share, because they all use the same primitive test.
- **Layout test** (`shared structs have the same layout in C++ and in every shader`): Ray, Hit and Aabb exist in C++ and in Slang. The shader compiler reports the offset of each field; the test compares them with C++ `offsetof`. Code: [`TestShaderLayouts.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestShaderLayouts.cpp).
- **Binding range test**: the scene rejects primitive data outside bindings 9 to 15.
- **Core tests**: median, registry, box field, camera. Code: [`TestCore.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestCore.cpp).
- **Voxelizer tests**: a flat square gives one layer of voxels. A flood fill around a voxelized sphere does not reach its inside, so the surface has no holes. The voxels do not depend on the brick size. The voxel file returns the model that was saved. Code: [`TestVoxel.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestVoxel.cpp). See [Voxelization](Voxelization).
- **Encoding round trip**: for every encoding and several models, the decoded voxels equal the input, and two runs give the same bytes. Code: [`TestEncodings.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestEncodings.cpp). See [Encoding socket](Encoding-Socket).
- **Agreement on an encoded model**: the tracers also agree on a voxelized sphere in every encoding. Until step 2 this checks the path around the brick test: shaders for each kind, buffers, bindings.
- **`format_check`**: fails if the code does not follow `.clang-format`.

The GPU tests run with the Vulkan validation layer on and fail on any message from it.

## Checks without a test

- **Shader self-check at start-up.** When a kernel is created, it compares the shader's layout report with what the C++ side provides. A missing binding, a wrong type or a wrong push-constant size stops the program with a clear message.
- **Binding slots are written once**, in [`Bindings.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shared/include/thesis/shared/Bindings.h), which both C++ and Slang include.
- **Warnings are errors** in project code.

These checks found a real bug on their first run: [The AABB layout bug](Lesson-Aabb-Layout).
