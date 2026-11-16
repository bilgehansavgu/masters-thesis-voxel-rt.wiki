# Correctness checks

A speed comparison has no value if one tracer gives wrong answers. These checks run with `ctest` and live in [`tests/`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/tree/main/Renderer/tests).

## Tests

- **Agreement test** (`all tracers agree on the box field`): the same 307,200 rays from five camera positions go through every tracer that finds hits. The [hits](Hit) must match: same primitive, same distance, same face. Code: [`TestAgreement.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestAgreement.cpp).
- **Known-answer test** (`tracers return hand-computed hits`): nine rays whose answers were computed by hand, including rays along an axis and rays limited by `tMin` or `tMax`. This finds bugs that all tracers share, because they all use the same primitive test.
- **Layout test** (`shared structs have the same layout in C++ and in every shader`): Ray, Hit, RayWork, Aabb and the two structs of the brick buffers exist in C++ and in Slang. The shader compiler reports the offset of each field; the test compares them with C++ `offsetof`. Code: [`TestShaderLayouts.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestShaderLayouts.cpp).
- **Binding range test**: the scene rejects primitive data outside bindings 9 to 15.
- **Core tests**: median, registry, box field, camera. Code: [`TestCore.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestCore.cpp).
- **Voxelizer tests**: a flat square gives one layer of voxels. A flood fill around a voxelized sphere does not reach its inside, so the surface has no holes. The voxels do not depend on the brick size. The voxel file returns the model that was saved. Code: [`TestVoxel.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestVoxel.cpp). See [Voxelization](Voxelization).
- **Encoding round trip**: for every encoding and several models, the decoded voxels equal the input, and two runs give the same bytes. Code: [`TestEncodings.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestEncodings.cpp). See [Encoding socket](Encoding-Socket).
- **Agreement on an encoded model**: the tracers also agree on a voxelized sphere in every encoding. This tests the search structures. It cannot test the [brick test](Brick-Test), because every tracer runs the same brick test. The next three tests do that.
- **Cube-by-cube test** (`tracers find the voxel that a test of every voxel cube finds`): C++ code on the CPU tests each ray against the cube of every filled voxel. Each tracer must return the same distance, brick, face and normal, for every encoding. Four models, 12,288 rays from each of four or five viewpoints. The test also makes sure that both encodings give the same hits. Code: [`TestBrickTracing.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestBrickTracing.cpp), [`CubeByCubeTracer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/CubeByCubeTracer.cpp). See [the decision](Decision-Cube-By-Cube-Check).
- **Known answers inside a brick** (`tracers return hand-computed hits inside a brick`): 17 rays with hand-computed answers on a brick with four voxels. They include rays along an axis, a ray that starts inside the box of the brick, rays limited by `tMin` or `tMax`, and a ray through the gap between two runs. The test runs with the primary axis along x, y and z.
- **Counting variant** (`the counting variant finds the same hits and counts the work`): the shader that fills the [work counters](Work-Counters) returns the same hits as the timed shader, and its counts are possible values.
- **Normal decoding** (`the shader decodes every packed normal like the C++ code`): the shader decodes all 65,536 packed normals, and each result equals the result of the C++ code. Code: [`TestNormals.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestNormals.cpp).
- **Grid tests**: the grid of the software tracer lists each primitive in every cell that its box touches. With the hint of an encoding, it lists each primitive in one cell. Code: [`TestUniformGrid.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestUniformGrid.cpp).
- **`format_check`**: fails if the code does not follow `.clang-format`.

The GPU tests run with the Vulkan validation layer on and fail on any message from it.

## Checks without a test

- **Shader self-check at start-up.** When a kernel is created, it compares the shader's layout report with what the C++ side provides. A missing binding, a wrong type or a wrong push-constant size stops the program with a clear message.
- **Binding slots are written once**, in [`Bindings.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shared/include/thesis/shared/Bindings.h), which both C++ and Slang include.
- **Warnings are errors** in project code.

These checks found a real bug on their first run: [The AABB layout bug](Lesson-Aabb-Layout).
