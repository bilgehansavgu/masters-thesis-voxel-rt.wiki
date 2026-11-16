# Ray query vs ray tracing pipeline

Vulkan offers two ways to trace rays with the [hardware](Hardware-Ray-Tracing).

## Ray query (`VK_KHR_ray_query`)

Our own shader, for example a compute shader, runs a loop. In each loop step, the hardware returns the next candidate box. Our code tests it and, if the ray hits, commits the hit distance. The hardware then skips everything farther away.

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

The software tracer calls the same `intersectPrimitive`, for the primitives in the cells of its own grid.

## Ray tracing pipeline

The GPU itself calls separate shaders of ours: a ray generation shader, an **intersection shader** for each candidate box, and hit and miss shaders. The GPU can reorder and schedule this work. OptiX, the ray tracing library of NVIDIA, works this way.

## Which one we use

Ray queries, so that both tracers are compute shaders and only the search structure differs. A pipeline tracer is planned as a second hardware tracer in step 3. See [Ray queries, not a ray tracing pipeline](Decision-Ray-Queries).
