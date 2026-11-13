# How a GPU runs a program

A GPU runs one small program, a **shader** (also called a kernel), many thousands of times at once, once per data item. In the renderer, one item is usually one [ray](Ray) or one pixel. Rays do not depend on each other, so they all run in parallel.

- **Compute shader:** a general shader that is not tied to drawing triangles. Every GPU step of the renderer is a compute shader.
- **Thread:** one run of the shader, for one item.
- **Workgroup:** a team of threads that start together. Ours have 64 threads (`[numthreads(64,1,1)]`).
- **Warp:** on NVIDIA GPUs, 32 threads that run the same instruction at the same time. If threads of one warp take different branches, the warp runs both branches one after the other. Rays that go in scattered directions cause this (step 5 of the [Roadmap](Roadmap)).
- **Dispatch:** the command "run this shader for N items".
- **Buffer and image:** GPU memory. A buffer is a plain array, for example the ray list. An image is a grid of pixels.

The CPU does not do the GPU work. The C++ code writes a list of commands, sends it to the GPU, and waits until it is done. See [Vulkan terms](Vulkan-Terms).

## Shader language

Our shaders are written in **Slang** (`.slang` files). At build time, `slangc` translates them into **SPIR-V** (`.spv`), the form that Vulkan reads. The build rules are in [`ThesisShaders.cmake`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/cmake/ThesisShaders.cmake).
