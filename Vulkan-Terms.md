# Vulkan terms

Vulkan is a low-level API (application programming interface) for graphics and compute on the GPU. The program must state everything: which GPU, which memory, which program, and when one step must wait for another. This is more code than older APIs need, but it gives full control and exact timings.

Helper libraries do the repeated parts: **vk-bootstrap** for start-up and **VMA** (Vulkan Memory Allocator) for memory. The rest of the program uses Vulkan only through the thin layer in [`src/gpu`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/tree/main/Renderer/src/gpu).

| Term | What it is | In the code |
|---|---|---|
| Instance | The connection from the program to the Vulkan driver | [`Context.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/gpu/Context.cpp) |
| Physical device | One GPU in the machine; we select the RTX 4070, not the integrated GPU | `Context.cpp` |
| Device, queue | The opened GPU, and the queue that takes its work | `gpu::Context` |
| Command buffer | A list of GPU commands, recorded first and then submitted at once | `Context::submitAndWait` |
| Buffer, image | Blocks of GPU memory | [`Buffer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/gpu/Buffer.cpp), [`Image.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/gpu/Image.cpp) |
| Pipeline | A compiled shader, ready to run | [`ComputeKernel.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/gpu/ComputeKernel.cpp) |
| Descriptor, binding | Which buffer sits at which numbered slot of a shader (slot 0 = rays, slot 1 = hits) | numbers in [`Bindings.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shared/include/thesis/shared/Bindings.h) |
| Push constants | A few bytes of parameters sent with a dispatch, for example the ray count | the `TraceParams` structs |
| Barrier | A rule that one GPU step waits until an earlier step has finished writing | [`Barriers.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/gpu/Barriers.cpp) |
| Fence | A signal that tells the CPU that the GPU has finished | `Context::submitAndWait` |
| Swapchain | The images that the window shows, used in turn | [`Swapchain.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/gpu/Swapchain.cpp) |
| Timestamp query | A time value that the GPU writes itself | [Timestamp query](Timestamp-Query) |
| Validation layer | A checker that reports each wrong use of the API | the `--validation` flag |

Related: [How a GPU runs a program](GPU-Execution), [Hardware ray tracing](Hardware-Ray-Tracing).
