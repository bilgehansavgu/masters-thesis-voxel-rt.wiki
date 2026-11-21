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
build/src/app/Release/thesis_renderer.exe --model ../Models/lucy-2048.voxels --self-test --validation              # uses every control of the window once, checks Copy as command
python scripts/run_benchmarks.py scripts/ablation_step3.json                                                          # the whole step 3 ablation, one table
build/src/app/Release/thesis_renderer.exe --list-tracers
build/src/app/Release/thesis_renderer.exe --help
```

Useful options: `--tracer`, `--encoding`, `--brick-size` (8, 16 or 32), `--ray-order` (rows or tiles, see [Ray order](Measuring#ray-order)), `--camera` (yaw, pitch, distance factor), `--exact-camera` (target x y z, yaw, pitch, distance), `--view` (1 to 12), `--scale-max` and `--log-scale` (count views), `--light` (azimuth, elevation in degrees), `--distance-range` (near, far), `--inspect` (x y of a pixel), `--grid` (box count), `--width`, `--height`, `--repeats`, `--frames`, `--warmup`, `--warmup-max`, `--validation`. `--list-encodings` prints each encoding with its settings.

**Your own model.** Turn a PLY mesh into a voxel file once, into `../Models`. The window then lists it under Scene > Model:

```bash
build/src/tools/model/Release/thesis_model.exe voxelize --mesh ../Models/your.ply --up-axis z --resolution 2048 --output ../Models/your.voxels
```

**The window.** Docked areas sit around the image: Settings on the left (Scene, Encoding, Rays, Search, Output, in the order a ray meets them), the Inspector on the right (search structure, the walk of one ray, its ray log), Measurements under the image (Timing, Work per ray, Compare view, Memory, Command), and a status bar with every setting of the frame on screen. Every setting of the experiment can be switched there: model, encoding settings (layout, mipmap), brick size, ray order, camera preset, tracer, view. A model loads in the background; one that cannot be built shows why. The Command tab copies the `thesis_renderer` command that makes the frame on screen (screenshot) or measures its scene (benchmark), see [Reproducing a frame](Measuring#reproducing-a-frame).

Keys: Tab switches the tracer, E the encoding, B the brick size (with Shift: the one before). The keys 1 to 9, 0, - and = switch the view. M measures every tracer at the current camera. R resets the camera. A right click on the image starts the [ray inspector](Measuring#ray-inspector), the arrow keys step along that ray, V shows it from the side, Esc stops it. S shows the search structure.

## Live profiling

Start the [Tracy](https://github.com/wolfpld/tracy/releases) profiler **v0.11.1** (it must match the client version in vcpkg), then start the renderer and click Connect. Tracy shows the steps of each frame on a timeline.

Related: [Benchmark protocol](Measuring#benchmark-protocol), [Code map](Renderer-Architecture#code-map).
