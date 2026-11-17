# Build and run

The full instructions are in [`Renderer/README.md`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/README.md). This page is the short form.

## Needs

Visual Studio 2022, CMake 3.28 or newer, the Vulkan SDK (for `slangc` and the validation layer), vcpkg with the environment variable `VCPKG_ROOT` set, and a GPU with hardware ray tracing.

## Build and test

Run these in `Renderer/`:

```bash
cmake --preset vs2022
cmake --build --preset release
ctest --preset release
```

The first configure builds the dependencies through vcpkg, which takes a few minutes. To fix formatting: `cmake --build --preset release --target format`.

## Run

```bash
build/src/app/Release/thesis_renderer.exe                 # window
build/src/app/Release/thesis_renderer.exe --benchmark     # writes results/<time>_<tracer>.json
build/src/app/Release/thesis_renderer.exe --model ../Models/lucy-2048.voxels                        # a voxel model
build/src/app/Release/thesis_renderer.exe --model ../Models/lucy-2048.voxels --screenshot lucy.png  # one frame to a PNG file
build/src/app/Release/thesis_renderer.exe --list-tracers
build/src/app/Release/thesis_renderer.exe --help
```

Useful options: `--tracer`, `--encoding`, `--camera` (yaw, pitch, distance factor), `--view` (1 to 9, for a screenshot), `--grid` (box count), `--width`, `--height`, `--repeats`, `--frames`, `--warmup`, `--warmup-max`, `--validation`.

In the window, Tab switches the tracer, E switches the encoding, and the keys 1 to 9 switch the view.

## Live profiling

Start the [Tracy](https://github.com/wolfpld/tracy/releases) profiler **v0.11.1** (it must match the client version in vcpkg), then start the renderer and click Connect. Tracy shows the steps of each frame on a timeline.

Related: [Benchmark protocol](Measuring#benchmark-protocol), [Code map](Renderer-Architecture#code-map).
