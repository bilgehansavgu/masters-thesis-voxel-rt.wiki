# Hit

A hit is the answer that a [tracer](Tracers) gives for one [ray](Ray). It has three parts:

- **Primitive:** which object the ray met first.
- **Distance `t`:** how far along the ray the object is.
- **Face:** which side of the object the ray entered through.

If the ray meets nothing between `tMin` and `tMax`, the result is a miss.

The renderer stores a hit in 16 bytes ([`GpuTypes.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/core/include/thesis/core/GpuTypes.h)). All tracers must return the same hits for the same rays; the [agreement test](Correctness-Checks) checks this.

Related: [Tracer socket](Tracer-Socket).
