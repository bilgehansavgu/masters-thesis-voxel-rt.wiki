# Ray

A ray is a start point (the origin) and a direction. Each point on the ray is `origin + t × direction`. The number `t` is the distance along the ray, if the direction has length 1.

Each ray also has `tMin` and `tMax`: the nearest and the farthest distance that count. A [hit](Hit) outside this range is ignored.

## In the code

The renderer stores a ray in 32 bytes. The same layout exists twice, once for C++ and once for the shaders, and a test checks that both agree ([Correctness checks](Correctness-Checks)):

- C++: [`GpuTypes.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/core/include/thesis/core/GpuTypes.h)
- Slang: [`types.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/types.slang)

Camera rays are made by [`camera_rays.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/workloads/shaders/camera_rays.slang), one per pixel. See [One frame, step by step](Frame-Pipeline).

Related: [Ray casting](Ray-Casting), [Hit](Hit).
