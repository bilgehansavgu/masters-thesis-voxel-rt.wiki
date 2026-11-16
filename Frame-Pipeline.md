# One frame, step by step

[`FramePipeline.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/FramePipeline.cpp) runs these steps. Steps marked **timed** are measured with [timestamp queries](Timestamp-Query).

1. **Camera.** The CPU computes the camera position: from the mouse in the window, or from a fixed orbit in the benchmark. Code: [`ControlPanel.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/ControlPanel.cpp), [`Camera.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/core/Camera.cpp).
2. **Make the rays (timed).** One GPU thread per pixel writes one [ray](Ray) of 32 bytes into the ray buffer: about 66 MB per frame at 1920 × 1080. Code: [`camera_rays.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/workloads/shaders/camera_rays.slang).
3. **Barrier.** The next step waits until all rays are written ([Vulkan terms](Vulkan-Terms)).
4. **Trace (timed).** The active tracer reads the rays and writes one [hit](Hit) of 16 bytes per ray. This is the only step that differs between tracers, and the number the thesis is about. See [Tracer socket](Tracer-Socket).
5. **Barrier.** The next step waits until all hits are written.
6. **Shade (timed, window only).** Each hit becomes a color. The keys 1 to 5 select the view: lit with the stored normal, distance, object id, stored normal, lit with the voxel face. The keys 6 to 9 show the [work counters](Work-Counters). For these views the tracer runs its counting variant, so the trace time of such a frame is not a result. Code: [`shade.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/resolve/shaders/shade.slang), [`shade_work.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/resolve/shaders/shade_work.slang).
7. **Show (window only).** Copy the image to the window, draw the control panel (Dear ImGui) on top, and present it. Code: [`Presenter.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/Presenter.cpp), [`Gui.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/Gui.cpp).

The benchmark runs steps 1 to 5 only. The option `--screenshot` runs steps 1 to 6 once and writes the image to a PNG file.
