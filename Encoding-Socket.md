# Encoding socket

The encoding socket is the interface `IEncoding`. An encoding turns a voxel model (the output of [voxelization](Voxelization)) into the buffers that the GPU reads, and it can turn those buffers back into the voxel model.

The socket has one rule: decoding the encoded data gives back the input voxels exactly. A test checks this for every encoding on several models. The tool `thesis_model report` checks it for a whole model.

## What an encoding provides

- `encode`: voxel model in, scene out. The scene has one primitive for each [brick](Brick): a box around the filled voxels of the brick, plus the buffers of the encoding.
- `decode`: scene in, voxel model out. It uses only the buffers.
- `analyze`: extra numbers for reports that are too slow for every `encode`.
- A name. The name is also the primitive kind: the folder `shaders/primitives/<name>/` holds the shader code that reads the buffers ([decision](Decision-Primitive-Kinds)).

## The encodings today

| Name | What it is |
|---|---|
| `brick2012_inline` | The 2012 format with the attributes next to the heights, as in the paper |
| `brick2012_split` | The 2012 format with the attributes in their own buffer |

The bits of both are on the page [Decision: brick layouts](Decision-Brick-Layouts).

## How the renderer uses it

The renderer reads a voxel file and keeps the voxel model in memory. It encodes the model with the selected encoding and uploads the buffers. In the window, the key E or the panel selects another encoding. The renderer then frees the old buffers, encodes again, and builds the search structures again. The panel shows the size of each buffer and the bits for each voxel of the encoding on screen.

A new encoding is a plug-in, like a tracer ([Plug-in system](Plugin-System)). The test, the report tool, the benchmark and the panel find it through the registry.

## State after step 1

The shader code of both brick kinds stops at the box of each brick. The image shows the bricks, not the voxels. Step 2 of the [Roadmap](Roadmap) adds the test inside a brick.

## In the code

- [`Encoding.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/encoding/include/thesis/encoding/Encoding.h): the socket
- [`Brick2012Encoding.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/encodings/brick2012/Brick2012Encoding.cpp): both layouts
- [`SceneSetup.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/SceneSetup.cpp): where the renderer encodes
- [`TestEncodings.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestEncodings.cpp): the tests
