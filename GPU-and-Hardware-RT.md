# GPU and hardware ray tracing

This page explains how a GPU runs our programs, the Vulkan terms that the code uses, and how the ray tracing hardware of the GPU works with our brick test.

Thesis chapter: background (GPU, Vulkan, hardware ray tracing), design (ray queries).

**On this page:** [How a GPU runs a program](#how-a-gpu-runs-a-program) · [Vulkan terms](#vulkan-terms) · [Hardware ray tracing](#hardware-ray-tracing) · [BLAS and TLAS](#blas-and-tlas) · [Ray query or ray tracing pipeline](#ray-query-or-ray-tracing-pipeline) · [Decisions](#decisions)

## How a GPU runs a program

A GPU runs one small program, a **shader** (also called a kernel), many thousands of times at once, once per data item. In the renderer, one item is usually one ray or one pixel. Rays do not depend on each other, so they all run in parallel.

- **Compute shader:** a general shader that is not tied to drawing triangles. Every GPU step of the renderer is a compute shader.
- **Thread:** one run of the shader, for one item.
- **Workgroup:** a team of threads that start together. Ours have 64 threads (`[numthreads(64,1,1)]`).
- **Warp:** on NVIDIA GPUs, 32 threads that run the same instruction at the same time. If threads of one warp take different branches, the warp runs both branches one after the other. Rays that go in scattered directions cause this (step 5 of the [Roadmap](Roadmap)).
- **Dispatch:** the command "run this shader for N items".
- **Buffer and image:** GPU memory. A buffer is a plain array, for example the ray list. An image is a grid of pixels.

The CPU does not do the GPU work. The C++ code writes a list of commands, sends it to the GPU, and waits until it is done.

**Shader language.** Our shaders are written in **Slang** (`.slang` files). At build time, `slangc` translates them into **SPIR-V** (`.spv`), the form that Vulkan reads. The build rules are in [`ThesisShaders.cmake`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/cmake/ThesisShaders.cmake).

## Vulkan terms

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
| Timestamp query | A time value that the GPU writes itself | [Timestamp query](Measuring#timestamp-query) |
| Validation layer | A checker that reports each wrong use of the API | the `--validation` flag |

## Hardware ray tracing

The RTX 4070 has **RT cores**: circuits that walk a [BVH](Ray-Tracing-Basics#bvh) and test rays against its boxes. The program gives the GPU a list of boxes, and the driver builds the tree. In Vulkan the tree is called an acceleration structure and has two levels: [BLAS and TLAS](#blas-and-tlas).

The hardware can test rays against triangles by itself. For any other kind of object, a **procedural primitive**, it knows only the bounding [AABB](Ray-Tracing-Basics#aabb-and-slab-test). When a ray enters such a box, the hardware gives the box to our code as a **candidate**, and our code decides if and where the ray hits the object inside.

This is exactly the thesis setup: the GPU does the coarse search over boxes, and our code finds the hit inside a [brick](The-2012-Format#brick).

Vulkan offers two ways to run our code for each candidate ([next section](#ray-query-or-ray-tracing-pipeline)). We use ray queries ([decision](#decision-ray-queries-first)).

Code:

- BVH build: `HardwareTracer::prepare()` in [`HardwareTracer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/hardware/HardwareTracer.cpp). For the 382 boxes of step 0, the build takes about 0.1 ms.
- Traversal loop: [`trace_hardware.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/hardware/shaders/trace_hardware.slang).

## BLAS and TLAS

Vulkan builds its BVH in two levels:

- **Bottom-level acceleration structure (BLAS):** a BVH over the objects of one model. Its leaves are triangles or AABBs. In step 0 the leaves were 382 boxes; for a voxel model they are bricks.
- **Top-level acceleration structure (TLAS):** a list of instances. An instance is a BLAS with a position and orientation. One BLAS can appear many times without a copy of its data.

We use one TLAS with one instance that is not moved.

The leaf boxes must be in the format `VkAabbPositionsKHR`: six packed floats. See [The AABB layout bug](Lessons#the-aabb-layout-bug).

Code: `HardwareTracer::prepare()` in [`HardwareTracer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/hardware/HardwareTracer.cpp).

## Ray query or ray tracing pipeline

Vulkan offers two ways to trace rays with the hardware.

**Ray query (`VK_KHR_ray_query`).** Our own shader, for example a compute shader, runs a loop. In each loop step, the hardware returns the next candidate box. Our code tests it and, if the ray hits, commits the hit distance. The hardware then skips everything farther away.

From [`trace_hardware.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/hardware/shaders/trace_hardware.slang), shortened:

```hlsl
query.TraceRayInline(gScene, RAY_FLAG_NONE, 0xFF, desc);
while (query.Proceed())
{
    uint id = query.CandidatePrimitiveIndex();
    PrimitiveHit candidate;
    if (intersectPrimitive(ray, id, candidate) && candidate.t < best.t)
    {
        best.t = candidate.t;  best.primitive = id;  best.face = candidate.face;
        query.CommitProceduralPrimitiveHit(candidate.t);
    }
}
```

The software tracers call the same `intersectPrimitive`, for the primitives that their own structure gives them.

**Ray tracing pipeline.** The GPU itself calls separate shaders of ours: a ray generation shader, an **intersection shader** for each candidate box, and hit and miss shaders. The GPU can reorder and schedule this work. OptiX, the ray tracing library of NVIDIA, works this way.

## Decisions

### Decision: ray queries first

Status: accepted · Date: 2026-11-10

**Context.** The hardware tracer needs to run our primitive test for each candidate box that the BVH hardware returns. Vulkan offers two ways: ray queries and a ray tracing pipeline. The professor mentioned OptiX, which works like a pipeline. Whether OptiX numbers are needed is an open question for the professor.

**Decision.** The first hardware tracer uses ray queries (`VK_KHR_ray_query`) from a compute shader.

**Rejected:**

- *Ray tracing pipeline first.* It adds a separate shader stage with its own scheduling. Then a speed difference to the software tracer could come from the stage, not from the search structure.
- *OptiX first.* It needs CUDA next to Vulkan, and a change of the [tracer socket](Renderer-Architecture#tracer-socket), before any result exists.

**Consequences:**

- All tracers are compute shaders that call the same primitive test, so only the search structure differs ([the thesis question](Home#the-thesis-question)).
- A pipeline tracer and an OptiX tracer come later, each as one more tracer. Both are in step 5 ([decision](#decision-pipeline-tracer-in-step-5)).

### Decision: pipeline tracer in step 5

Status: accepted · Date: 2026-11-16 · Step 3 work, not on `main` yet

**Context.** The first [Roadmap](Roadmap) put a second hardware tracer into step 3: a ray tracing pipeline with intersection shaders. Step 3 also got two new software tracers, the min/max mipmap and the brick sizes.

A ray tracing pipeline is not a compute shader. It needs several shader stages, a shader binding table (the table that tells the GPU which shader belongs to which geometry), and its own kind of pipeline object. The GPU layer of the renderer has one kind of GPU program today: the compute kernel. All tracers share the code that loads and runs a compute kernel (`TraceKernels`).

**Decision.** The pipeline tracer is not part of step 3. It moves to step 5, next to the OptiX tracer. The two belong together for two reasons:

- OptiX works like a ray tracing pipeline: the GPU calls an intersection program for each candidate box. Both tracers answer the same question: does it matter how the hardware calls our [brick test](The-2012-Format#brick-test)?
- Both need a new part in the GPU layer, and the tracer socket must change for OptiX in each case.

That question is not the question of step 3. Step 3 asks which search structure is fastest, and all its tracers are compute shaders.

**Rejected:**

- *Build the pipeline tracer in step 3.* The step then mixes two comparisons, and the ablation table gets rows that differ in the shader stage and not in the search structure.
- *Drop the pipeline tracer.* The professor named OptiX. A pipeline tracer in Vulkan is the closest thing to OptiX that runs inside this renderer, so it stays on the roadmap.

**Consequences:**

- The hardware side of step 3 is the ray query tracer only. If a pipeline is faster than ray queries on this GPU, the step 3 numbers show the hardware side slower than it can be. The result says so.
- Step 5 starts with the GPU layer: a ray tracing pipeline object next to the compute kernel.
- The [ray query decision](#decision-ray-queries-first) still holds for the first hardware tracer.
