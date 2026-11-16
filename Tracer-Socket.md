# Tracer socket

The tracer socket is the one C++ interface that every tracer implements: `ITracer` in [`Tracer.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracing/include/thesis/tracing/Tracer.h). Its rule: **a list of [rays](Ray) goes in, a list of [hits](Hit) comes out.**

```cpp
class ITracer {
    virtual PrepareReport prepare(const GpuScene& scene) = 0;           // build the search structure once
    virtual void trace(VkCommandBuffer cmd, const RayBatch& batch) = 0; // rays in, hits out
    virtual std::uint64_t memoryBytes() const = 0;                     // for memory tables
    virtual bool findsHits() const { return true; }                    // false only for the null baseline

    // For diagnosis, never timed: the same search, and the work of each ray goes to `work`.
    virtual bool countsWork() const { return false; }
    virtual void traceCounting(VkCommandBuffer cmd, const RayBatch& batch, const gpu::Buffer& work);
};
```

## Why one socket

- All tracers get the same rays and are timed the same way, so a speed difference comes only from the tracer.
- All tracers call the same primitive test: the [slab test](Slab-Test) for a box, the [brick test](Brick-Test) for a voxel brick. So a speed difference comes only from the search structure, which is the [thesis question](Thesis-Question).
- The [correctness checks](Correctness-Checks) run on every tracer without extra code.

## What prepare reports

`prepare` returns the cost of the search structure: the build time on the GPU, the build time on the CPU, and the memory. The hardware tracer builds its [BVH](BVH) on the GPU. The software tracer builds its grid on the CPU.

## Known limit

`trace` takes a Vulkan command buffer. An OptiX tracer runs on CUDA, so the socket must change before an OptiX tracer is built ([Roadmap](Roadmap) step 5).

Related: [Tracers](Tracers), [Plug-in system](Plugin-System).
