# Hit

A hit is the answer that a [tracer](Tracers) gives for one [ray](Ray). It has four parts:

- **Primitive:** which object the ray met first. For a voxel model, the object is a [brick](Brick).
- **Distance `t`:** how far along the ray the object is.
- **Face:** which side of the object the ray entered through. For a voxel model, it is the side of the voxel cube.
- **Attributes:** what the primitive kind stores for the hit point. For a voxel model, it is the stored normal of the voxel ([Voxel attributes](Voxel-Attributes)). The tracer reads it once for each ray ([decision](Decision-Attributes-Read-Once)).

If the ray meets nothing between `tMin` and `tMax`, the result is a miss.

The renderer stores a hit in 16 bytes ([`GpuTypes.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/core/include/thesis/core/GpuTypes.h)). All tracers must return the same hits for the same rays; the [agreement test](Correctness-Checks) checks this.

Related: [Tracer socket](Tracer-Socket).
