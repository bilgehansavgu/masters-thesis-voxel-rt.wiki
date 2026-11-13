# GPU timestamp query

A timestamp query makes the GPU write its own clock value into memory when it reaches a point in the command list. The difference of two timestamps is the GPU time of the work between them.

A CPU clock would also count the time to record and submit commands, and the time the CPU waits. Timestamps count only the GPU work. All tracer times in this thesis are timestamp differences.

Code: [`GpuTimer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/gpu/GpuTimer.cpp). See [Benchmark protocol](Benchmark-Protocol).
