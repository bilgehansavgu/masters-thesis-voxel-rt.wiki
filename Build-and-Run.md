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
build/src/app/Release/thesis_renderer.exe --model ../Models/lucy-2048.voxels --screenshot ray.png --inspect 960 540  # also prints every step of one ray
build/src/app/Release/thesis_renderer.exe --model ../Models/lucy-2048.voxels --self-test --validation              # uses every control of the window once
python scripts/run_benchmarks.py scripts/ablation_step3.json                                                          # the whole step 3 ablation, one table
build/src/app/Release/thesis_renderer.exe --list-tracers
build/src/app/Release/thesis_renderer.exe --help
```

Useful options: `--tracer`, `--encoding`, `--brick-size` (8, 16 or 32), `--camera` (yaw, pitch, distance factor), `--view` (1 to 12, for a screenshot), `--inspect` (x y of a pixel), `--grid` (box count), `--width`, `--height`, `--repeats`, `--frames`, `--warmup`, `--warmup-max`, `--validation`.

In the window, Tab switches the tracer, E the encoding, B the brick size (with Shift: the one before). The keys 1 to 9, 0, - and = switch the view. M measures every tracer at the current camera. R resets the camera. A right click on the image starts the [ray inspector](Measuring#ray-inspector), Esc stops it.

## Live profiling

Start the [Tracy](https://github.com/wolfpld/tracy/releases) profiler **v0.11.1** (it must match the client version in vcpkg), then start the renderer and click Connect. Tracy shows the steps of each frame on a timeline.

Related: [Benchmark protocol](Measuring#benchmark-protocol), [Code map](Renderer-Architecture#code-map).
