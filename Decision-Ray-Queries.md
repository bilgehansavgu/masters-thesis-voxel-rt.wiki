# Decision: ray queries, not a ray tracing pipeline

Status: accepted (OptiX acceptability is an [open question](Open-Questions))
Date: 2026-11-10

## Context

The hardware tracer needs to run our primitive test for each candidate box that the [BVH](BVH) hardware returns. Vulkan offers two ways: ray queries and a ray tracing pipeline ([comparison](Ray-Query-vs-Pipeline)). The professor mentioned OptiX, which works like a pipeline.

## Decision

The first hardware tracer uses ray queries (`VK_KHR_ray_query`) from a compute shader.

## Rejected options

- **Ray tracing pipeline first.** It adds a separate shader stage with its own scheduling. Then a speed difference to the software tracer could come from the stage, not from the search structure.
- **OptiX first.** It needs CUDA next to Vulkan, and a change of the [tracer socket](Tracer-Socket), before any result exists.

## Consequences

- Both tracers are compute shaders that call the same primitive test, so only the search structure differs ([Thesis question](Thesis-Question)).
- A pipeline tracer comes in step 3 and an OptiX tracer in step 5, each as one more [tracer](Tracers) ([Roadmap](Roadmap)).
