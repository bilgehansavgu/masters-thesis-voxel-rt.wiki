# Decision: primitive kinds selected at shader compile time

Status: accepted
Date: 2026-11-10

## Context

Every tracer must call the same primitive test: today the box [slab test](Slab-Test), later the [brick](Brick) test. The tracer shaders must not know which kind they trace.

## Decision

Each primitive kind is a Slang module `shaders/primitives/<kind>/primitive.slang`. A tracer shader says `import primitive;`, and the build compiles each tracer once per kind, with that kind's folder on the include path. The kind's data goes in `core::Scene::primitiveData` (bindings 9 to 15), which tracers pass through without reading.

## Rejected options

- **A runtime switch** in the shader over all kinds. It adds a branch and registers to every tracer, which changes the timing that we measure.
- **A copy of each tracer per kind.** Code would drift apart.

## Consequences

- Adding the 2012 brick is a new folder, not a change to the tracers ([Plug-in system](Plugin-System)).
- The number of compiled shaders is tracers × kinds.
