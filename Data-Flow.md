# Data flow

This page shows how data moves through the whole project. It starts at a triangle mesh file and ends at a picture on the screen or a number in a results file.

Diagram 1 shows all parts on one page. Diagrams 2 to 8 each zoom into one part. Diagram 9 shows what each key in the window changes. Read them in order the first time.

The diagrams show the code of step 3 (commit `12d992c`, 2026-11-17).

## How to read the diagrams

The shape of a box tells what it is:

| Shape | What it is |
|---|---|
| Cylinder | A file on disk |
| Slanted box | Data in memory: a struct, a list or a GPU buffer |
| Rectangle | A step: code that reads data and writes new data |
| Hexagon | A choice that you make: a command-line option or a key in the window |
| Diamond | A question that the code asks, with one arrow for each answer |

The color tells where it is:

| Color | Where |
|---|---|
| Grey | On disk |
| Blue | On the CPU, in normal memory |
| Green | On the GPU, in GPU memory |
| Orange | A choice that you make |

A rectangle with a blue border runs on the CPU. A rectangle with a green border runs on the GPU. The text on an arrow says what moves along it.

## 1. The whole project on one page

```mermaid
flowchart TB
    subgraph OFFLINE["Offline, thesis_model"]
        PLY[("Mesh file .ply<br>triangles")]
        VOXELIZE["Voxelize"]
        VFILE[("Voxel file .voxels")]
    end

    subgraph LOAD["Load time, thesis_renderer"]
        ENCODE["Encode"]
        SCENE[/"Scene<br>one box for each brick<br>plus the brick buffers"/]
        PREPARE["Upload, then each tracer<br>builds its search structure"]
    end

    subgraph FRAME["Every frame, GPU"]
        RAYS[/"Ray list<br>one ray for each pixel"/]
        TRACE["Trace<br>the step we compare"]
        HITS[/"Hit list<br>one hit for each ray"/]
        SHADE["Shade"]
    end

    subgraph OUT["What comes out"]
        WINDOW["Window"]
        PNG[("PNG file")]
        JSON[("Results file .json")]
    end

    PLY -->|triangles| VOXELIZE -->|filled voxels| VFILE
    VFILE -->|voxel model| ENCODE -->|bricks in the 2012 format| SCENE
    SCENE --> PREPARE
    PREPARE -->|GPU scene and search structure| TRACE
    RAYS --> TRACE --> HITS --> SHADE
    SHADE -->|image| WINDOW
    SHADE -->|image| PNG
    TRACE -.->|time of each frame| JSON

    classDef file fill:#e5e7eb,stroke:#374151,color:#111
    classDef cpuData fill:#dbeafe,stroke:#1e40af,color:#111
    classDef gpuData fill:#dcfce7,stroke:#166534,color:#111
    classDef cpuStep fill:#ffffff,stroke:#1e40af,stroke-width:2px,color:#111
    classDef gpuStep fill:#ffffff,stroke:#166534,stroke-width:2px,color:#111
    class PLY,VFILE,PNG,JSON file
    class SCENE cpuData
    class RAYS,HITS gpuData
    class VOXELIZE,ENCODE,PREPARE,WINDOW cpuStep
    class TRACE,SHADE gpuStep
```

The project has three phases:

- Offline. The tool `thesis_model` turns a mesh into [voxels](The-2012-Format#voxel) once and saves them. A voxel is one small cube of a 3D grid.
- Load time. The renderer reads the voxels and stores them in the 2012 format ([Paper](Related-Work#reichl-et-al-2012)). Then it copies them to the GPU, and each [tracer](Renderer-Architecture#tracers) builds its [acceleration structure](Ray-Tracing-Basics#acceleration-structure). An acceleration structure is an index that tells a ray which bricks it can hit.
- Every frame. The GPU makes one [ray](Ray-Tracing-Basics#ray) for each pixel, finds the [hit](Ray-Tracing-Basics#hit) of each ray, and turns the hits into colors.

The thesis compares the tracers on one step only: Trace. Everything before and after it is the same for all tracers. That is the [tracer socket](Renderer-Architecture#tracer-socket).

## 2. Offline: from a mesh to a voxel file

```mermaid
flowchart TB
    PLY[("Mesh file .ply")]
    LOADPLY["loadPly<br>read positions and faces"]
    MESH[/"TriangleMesh<br>positions, three indices for each triangle"/]
    OPTS{{"--resolution: voxels along the longest side<br>--brick-size: 8, 16 or 32<br>--rule: sampled or conservative<br>--up-axis: y or z"}}
    VOXELIZE["voxelize<br>all CPU cores, one brick at a time"]
    MODEL[/"VoxelModel<br>grid: origin, voxel size, size<br>bricks: position, one bit for each voxel,<br>one normal for each filled voxel"/]
    SAVE["saveVoxelModel"]
    VFILE[("Voxel file .voxels<br>JSON header, then raw sections")]

    PLY --> LOADPLY --> MESH --> VOXELIZE
    OPTS -.-> VOXELIZE
    VOXELIZE --> MODEL --> SAVE --> VFILE

    classDef file fill:#e5e7eb,stroke:#374151,color:#111
    classDef cpuData fill:#dbeafe,stroke:#1e40af,color:#111
    classDef cpuStep fill:#ffffff,stroke:#1e40af,stroke-width:2px,color:#111
    classDef choice fill:#ffedd5,stroke:#c2410c,color:#111
    class PLY,VFILE file
    class MESH,MODEL cpuData
    class LOADPLY,VOXELIZE,SAVE cpuStep
    class OPTS choice
```

The command is `thesis_model voxelize`. The [voxelizer](The-2012-Format#voxelization) scales the mesh so that its longest side is `--resolution` voxels long. Then it marks which voxels the triangles fill.

The `VoxelModel` is the plainest form of the voxels. It is a list of [bricks](The-2012-Format#brick). A brick is a cube of N × N × N voxels (N is 8, 16 or 32). Each brick has one bit for each voxel (1 = filled) and one surface normal for each filled voxel. Only bricks with at least one filled voxel are stored.

The file holds this plain form, not the encoded bricks ([decision](The-2012-Format#decision-voxel-file-not-brick-file)). So one voxel file feeds every encoding.

A second command, `thesis_model report`, reads a voxel file, encodes it with every encoding, decodes it again, and compares the result with the input. It writes the size of every buffer to a results file.

Code: [`PlyLoader.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/mesh/PlyLoader.cpp), [`Voxelizer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/voxel/Voxelizer.cpp), [`VoxelModel.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/voxel/include/thesis/voxel/VoxelModel.h), [`VoxelFile.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/voxel/VoxelFile.cpp), [`tools/model/main.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tools/model/main.cpp).

## 3. Load time: from a voxel file to buffers on the GPU

```mermaid
flowchart TB
    VFILE[("Voxel file .voxels")]
    LOADV["loadVoxelModel<br>once at program start"]
    MODEL[/"VoxelModel<br>bricks of the size in the file"/]
    BSIZE{{"Brick size<br>--brick-size or key B"}}
    REBRICK["rebrick<br>only if the size differs"]
    MODEL2[/"VoxelModel<br>bricks of the chosen size"/]
    ENCCHOICE{{"Encoding<br>--encoding or key E"}}
    ENCODE["encode"]

    subgraph SCENE["Scene, on the CPU"]
        KIND[/"primitiveKind<br>= the name of the encoding"/]
        BOUNDS[/"primitiveBounds<br>one box of 32 bytes for each brick"/]
        DATA[/"primitiveData<br>header, brick table, cells, indirection<br>attributes: split layout only<br>mipmap: _mip encodings only"/]
    end

    UPLOAD["GpuScene::upload<br>copy each list into one GPU buffer"]
    GPUSCENE[/"GpuScene<br>the same lists as GPU buffers,<br>read-only, shared by every tracer"/]

    VFILE --> LOADV --> MODEL --> REBRICK --> MODEL2 --> ENCODE
    BSIZE -.-> REBRICK
    ENCCHOICE -.-> ENCODE
    ENCODE --> KIND
    ENCODE --> BOUNDS
    ENCODE --> DATA
    SCENE --> UPLOAD --> GPUSCENE

    classDef file fill:#e5e7eb,stroke:#374151,color:#111
    classDef cpuData fill:#dbeafe,stroke:#1e40af,color:#111
    classDef gpuData fill:#dcfce7,stroke:#166534,color:#111
    classDef cpuStep fill:#ffffff,stroke:#1e40af,stroke-width:2px,color:#111
    classDef choice fill:#ffedd5,stroke:#c2410c,color:#111
    class VFILE file
    class MODEL,MODEL2,KIND,BOUNDS,DATA cpuData
    class GPUSCENE gpuData
    class LOADV,REBRICK,ENCODE,UPLOAD cpuStep
    class BSIZE,ENCCHOICE choice
```

An encoding is one way to store the voxels for the GPU. The [encoding socket](Renderer-Architecture#encoding-socket) is the C++ interface that every encoding implements. There are four encodings now. All four use the 2012 format and differ in two choices:

| Encoding | Where the normals are | [Min/max mipmap](The-2012-Format#minmax-mipmap) |
|---|---|---|
| `brick2012_inline` | next to the runs, as in the paper | no |
| `brick2012_split` | in their own buffer | no |
| `brick2012_inline_mip` | next to the runs | yes |
| `brick2012_split_mip` | in their own buffer | yes |

The encoder turns each brick into one primitive. A primitive is one thing that a ray can hit. The tracers see only two facts about it: its box (an [axis-aligned bounding box](Ray-Tracing-Basics#aabb-and-slab-test), 32 bytes) and its index. What is inside the box stays in `primitiveData`. Only the shader of the encoding reads that data. So a new encoding needs no change in any tracer.

The buffers in `primitiveData`:

- Header: 48 bytes for the whole model: origin, voxel size, brick size, brick count, layout.
- Brick table: 16 bytes for each brick. Where the brick is and where its data starts in the other buffers.
- Cells: one cell for each column of the [primary grid](The-2012-Format#primary-grid) of each brick. A cell is empty, a [height cell](The-2012-Format#height-cell) (one voxel, stored in the cell), or a pointer into the indirection buffer.
- Indirection: the [runs](The-2012-Format#run) of columns with more than one voxel. See [indirection buffer](The-2012-Format#indirection-buffer).
- Attributes and mipmap: only in the encodings named in the table above.

If you start the renderer without `--model`, the scene is the box field of step 0 instead. Its kind is `box`, it has no `primitiveData`, and each primitive is a plain box.

Code: [`SceneSetup.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/SceneSetup.cpp), [`Rebrick.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/voxel/Rebrick.cpp), [`Brick2012Encoding.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/encodings/brick2012/Brick2012Encoding.cpp), [`Scene.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/core/include/thesis/core/Scene.h), [`GpuScene.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracing/GpuScene.cpp).

## 4. Load time: each tracer builds its search structure

```mermaid
flowchart TB
    BOUNDS[/"GPU scene: bounds buffer<br>one box for each brick"/]

    subgraph HW["hardware"]
        BLAS["GPU builds the BLAS<br>a BVH over the boxes"]
        TLAS["GPU builds the TLAS<br>one instance of the BLAS"]
        AS[/"Acceleration structure<br>format known only to the driver"/]
    end

    DOWN["downloadPrimitiveBounds<br>copy the boxes back to the CPU"]
    BOXES[/"List of boxes on the CPU"/]

    subgraph SW["software tracers"]
        BUILD["Build on the CPU<br>grid, octree or BVH"]
        UP["Upload"]
        OWN[/"The tracer's own buffers<br>grid: cells, items<br>octree: nodes, items<br>BVH: nodes"/]
    end

    NULLT["null<br>builds nothing"]

    BOUNDS --> BLAS --> TLAS --> AS
    BOUNDS --> DOWN --> BOXES --> BUILD --> UP --> OWN
    BOUNDS -.-> NULLT

    classDef cpuData fill:#dbeafe,stroke:#1e40af,color:#111
    classDef gpuData fill:#dcfce7,stroke:#166534,color:#111
    classDef cpuStep fill:#ffffff,stroke:#1e40af,stroke-width:2px,color:#111
    classDef gpuStep fill:#ffffff,stroke:#166534,stroke-width:2px,color:#111
    class BOXES cpuData
    class BOUNDS,AS,OWN gpuData
    class DOWN,BUILD,UP cpuStep
    class BLAS,TLAS,NULLT gpuStep
```

This is `ITracer::prepare`. Every tracer starts from the same list of boxes. The hardware tracer and the software tracers differ in who builds the structure and who walks it:

- `hardware`: the driver builds a [BVH](Ray-Tracing-Basics#bvh) on the GPU ([BLAS and TLAS](GPU-and-Hardware-RT#blas-and-tlas)). The ray tracing cores walk it. We cannot see its format.
- `software_grid`: a uniform grid. Each cell has a list of the bricks that touch it. The shader walks it with a [DDA](Ray-Tracing-Basics#uniform-grid-and-dda).
- `software_octree`: a sparse [octree](Ray-Tracing-Basics#octree). Large empty regions take one step.
- `software_bvh`: our own BVH, built on the CPU, walked in the shader.
- `null`: no structure. It only reads each ray and writes a miss. Its time is the lowest time that any tracer can reach ([decision](Measuring#decision-null-tracer-as-floor)).

`prepare` also returns a `PrepareReport`: the build time and the memory of the structure. The window shows it, and the benchmark writes it into the results file.

The search structure knows only boxes, not voxels. The voxels stay in the GPU scene.

Code: [`HardwareTracer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/hardware/HardwareTracer.cpp), [`GridTracer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software_grid/GridTracer.cpp), [`OctreeTracer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software_octree/OctreeTracer.cpp), [`BvhTracer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software_bvh/BvhTracer.cpp), [`NullTracer.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/null/NullTracer.cpp).

## 5. Build time: one shader file for each tracer and each encoding

```mermaid
flowchart TB
    TSRC[("Tracer shader<br>trace_software_grid.slang")]
    COMMON[("Shared shader code<br>shaders/common: types, closest,<br>brick2012, work")]
    PSRC[("primitive.slang of one kind<br>shaders/primitives/brick2012_inline")]
    SLANGC["slangc<br>at build time, CMake"]
    TIMED[("trace_software_grid.brick2012_inline.spv<br>timed variant")]
    COUNTING[("trace_software_grid.brick2012_inline.counting.spv<br>counting variant")]
    KERNELS["TraceKernels<br>loads the file for the kind of the scene"]

    TSRC --> SLANGC
    COMMON --> SLANGC
    PSRC --> SLANGC
    SLANGC --> TIMED
    SLANGC --> COUNTING
    TIMED --> KERNELS
    COUNTING -.->|only for views 6 to 11| KERNELS

    classDef file fill:#e5e7eb,stroke:#374151,color:#111
    classDef cpuStep fill:#ffffff,stroke:#1e40af,stroke-width:2px,color:#111
    class TSRC,COMMON,PSRC,TIMED,COUNTING file
    class SLANGC,KERNELS cpuStep
```

A tracer shader asks "what is inside this box?" with the line `import primitive;`. The build puts the folder of one primitive kind on the search path, so that line finds the brick test of that kind. The build does this for each pair of tracer and kind ([decision](Renderer-Architecture#decision-primitive-kinds-at-compile-time)).

So the GPU never asks at run time which encoding it reads. Each pair is its own compiled program. The counting variant also writes the [work counters](Measuring#work-counters) of each ray. It is slower, so its times are never results.

Code: [`ThesisShaders.cmake`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/cmake/ThesisShaders.cmake), [`TraceKernels.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracing/TraceKernels.cpp).

## 6. One frame

```mermaid
flowchart TB
    INPUT{{"Mouse in the window,<br>or the orbit path of the benchmark"}}
    CAMERA["Camera<br>position and view direction"]
    GENRAYS["camera_rays.slang<br>one GPU thread for each pixel"]
    RAYS[/"Ray list<br>32 bytes for each ray<br>1920 × 1080: about 66 MB"/]
    B1["Barrier: wait until all rays are written"]
    TRACE["Trace shader of the active tracer<br>one GPU thread for each ray"]
    SCENE[/"GPU scene and the tracer's<br>search structure, read-only"/]
    HITS[/"Hit list<br>16 bytes for each ray: distance,<br>primitive, face, attributes"/]
    WORK[/"Work list<br>24 bytes for each ray,<br>only for views 6 to 11"/]
    B2["Barrier: wait until all hits are written"]
    VIEW{{"View: keys 1 to 9, 0, - and ="}}
    SHADE["shade.slang or shade_work.slang"]
    IMAGE[/"Image, 8 bits for each color channel"/]
    PRESENT["Copy to the window,<br>draw the control panel on top"]
    PNG[("PNG file, with --screenshot")]
    TIMES[/"Three GPU times:<br>ray_generation, trace, shading"/]

    INPUT -.-> CAMERA --> GENRAYS --> RAYS --> B1 --> TRACE
    SCENE --> TRACE
    TRACE --> HITS --> B2
    TRACE -.-> WORK -.-> B2
    B2 --> SHADE --> IMAGE
    VIEW -.-> SHADE
    IMAGE --> PRESENT
    IMAGE --> PNG
    TRACE -.->|timestamp queries| TIMES

    classDef file fill:#e5e7eb,stroke:#374151,color:#111
    classDef cpuData fill:#dbeafe,stroke:#1e40af,color:#111
    classDef gpuData fill:#dcfce7,stroke:#166534,color:#111
    classDef cpuStep fill:#ffffff,stroke:#1e40af,stroke-width:2px,color:#111
    classDef gpuStep fill:#ffffff,stroke:#166534,stroke-width:2px,color:#111
    classDef choice fill:#ffedd5,stroke:#c2410c,color:#111
    class PNG file
    class TIMES cpuData
    class RAYS,SCENE,HITS,WORK,IMAGE gpuData
    class CAMERA,PRESENT cpuStep
    class GENRAYS,B1,TRACE,B2,SHADE gpuStep
    class INPUT,VIEW choice
```

The CPU computes only the camera. Everything else in a frame stays on the GPU. The rays and the hits never go to the CPU.

The ray list and the hit list have the same order: hit number i belongs to ray number i. The rays are in the order of the pixels, so the shader can turn hit i into pixel i. A tracer does not use that order. For a tracer, the rays are a flat list.

A barrier is a command that makes the GPU finish one step before the next step reads its output ([Vulkan terms](GPU-and-Hardware-RT#vulkan-terms)). A [timestamp query](Measuring#timestamp-query) measures the GPU time of a step. The benchmark runs this frame without Shade and without the window.

Code: [`FramePipeline.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/FramePipeline.cpp), [`camera_rays.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/workloads/shaders/camera_rays.slang), [`shade.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/resolve/shaders/shade.slang), [`GpuTypes.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/core/include/thesis/core/GpuTypes.h). More detail: [One frame, step by step](Renderer-Architecture#one-frame-step-by-step).

## 7. Inside the trace shader: one ray

```mermaid
flowchart TB
    RAY[/"One ray from the ray list"/]
    WALK["Walk the search structure, near to far<br>hardware: ray tracing cores walk the BVH<br>grid: DDA cell by cell<br>octree, BVH: our own loop"]
    CAND[/"Candidate: the index of one brick<br>whose box the ray passes through"/]
    TEST["ClosestHit.test<br>the ray ends at the closest hit so far"]
    BRICK["Brick test of the encoding<br>primitive.slang, then brick2012.slang"]
    READS[/"Reads: brick table record, header,<br>cells along the ray, runs in<br>the indirection buffer, mipmap"/]
    PHIT[/"PrimitiveHit: distance, face,<br>where in the brick"/]
    CLOSER{"Closer than<br>the hit so far?"}
    KEEP["Keep it as the closest hit"]
    FINISH["finish: read the normal of the<br>closest hit, once for each ray"]
    HIT[/"Hit, written to the hit list"/]

    RAY --> WALK --> CAND --> TEST --> BRICK
    READS --> BRICK
    BRICK -->|the ray hits a voxel| PHIT --> CLOSER
    CLOSER -->|yes| KEEP --> WALK
    CLOSER -->|no| WALK
    BRICK -->|no voxel hit| WALK
    WALK -->|no more candidates| FINISH --> HIT

    classDef gpuData fill:#dcfce7,stroke:#166534,color:#111
    classDef gpuStep fill:#ffffff,stroke:#166534,stroke-width:2px,color:#111
    class RAY,CAND,READS,PHIT,HIT gpuData
    class WALK,TEST,BRICK,CLOSER,KEEP,FINISH gpuStep
```

Two loops are nested here. The outer loop finds bricks: it belongs to the tracer. The inner loop finds voxels inside one brick: it is the [brick test](The-2012-Format#brick-test), and it belongs to the encoding. The same brick test runs inside every tracer, because every tracer calls it through `ClosestHit.test`.

The brick test walks the ray across the primary grid of the brick with a DDA. In each cell, it tests the ray against the voxels of that column. A height cell needs one test. A pointer cell needs one test for each run.

The normal of a voxel is read only once, for the closest hit, after the outer loop ends ([decision](The-2012-Format#decision-normal-read-once-per-ray)). It goes into the `attributes` field of the hit.

Code: [`closest.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/closest.slang), [`brick2012.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/shaders/common/brick2012.slang), [`trace_hardware.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/hardware/shaders/trace_hardware.slang), [`trace_software_grid.slang`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/tracers/software_grid/shaders/trace_software_grid.slang).

## 8. Measuring: from GPU times to a results file

```mermaid
flowchart TB
    OPTS{{"thesis_renderer --benchmark<br>--model, --encoding, --brick-size, --tracer"}}
    ONCE["Build and upload the scene once"]
    PREP["prepare the next tracer"]
    WARM["Warm-up: at least 10 s, at most 30 s,<br>until the GPU clock and the trace time are stable"]
    REPEAT["Repeats, by default 5 × 240 frames,<br>one orbit around the model for each repeat"]
    SAMPLE[/"FrameSample: repeat, frame,<br>ray count, time of each step"/]
    FAN["MetricFanout<br>gives each sample to every sink"]
    TRACY["TracySink<br>live view in the Tracy profiler"]
    FILESINK["JsonReportSink"]
    FACTS[/"Facts about the run: commit, GPU, driver,<br>clock, memory of each buffer,<br>PrepareReport, warm-up"/]
    JSON[("results folder, one file for each tracer<br>name: time, tracer, encoding")]

    OPTS -.-> ONCE --> PREP --> WARM --> REPEAT --> SAMPLE --> FAN
    FAN --> TRACY
    FAN --> FILESINK --> JSON
    FACTS --> FILESINK
    REPEAT -->|next tracer| PREP

    classDef file fill:#e5e7eb,stroke:#374151,color:#111
    classDef cpuData fill:#dbeafe,stroke:#1e40af,color:#111
    classDef cpuStep fill:#ffffff,stroke:#1e40af,stroke-width:2px,color:#111
    classDef choice fill:#ffedd5,stroke:#c2410c,color:#111
    class JSON file
    class SAMPLE,FACTS cpuData
    class ONCE,PREP,WARM,REPEAT,FAN,TRACY,FILESINK cpuStep
    class OPTS choice
```

Each tracer gets the same scene, the same rays and the same camera path. The warm-up exists because a new shader runs slower in its first seconds. The [benchmark protocol](Measuring#benchmark-protocol) has the full rules.

A sink is one place where numbers go. `MetricFanout` gives the same numbers to several sinks, so that the live view and the file always agree. Each results file names the commit of the code ([decision](Measuring#decision-results-name-their-commit)). Without the commit, a number cannot go into the thesis.

Code: [`Benchmark.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/Benchmark.cpp), [`MetricSink.h`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/metrics/include/thesis/metrics/MetricSink.h), [`JsonReportSink.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/metrics/JsonReportSink.cpp), [`SystemInfo.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/metrics/SystemInfo.cpp).

## 9. The window: what each key changes

```mermaid
stateDiagram-v2
    [*] --> Loading : the program starts
    Loading --> Showing : the scene is on the GPU and every tracer is prepared
    Showing --> Showing : Tab switches the tracer [no new data]
    Showing --> Showing : you drag or scroll [new camera only]
    Showing --> Loading : E switches the encoding, B switches the brick size
    Showing --> Counting : you press 6 to 9, 0, - or =, or right click a pixel
    Counting --> Showing : you press 1 to 5 (and Esc, if the ray inspector is on)
    Showing --> Measuring : you press M (Measure all)
    Measuring --> Showing : every tracer is measured, or you press M or Esc
    Showing --> [*] : you close the window

    Loading : Loading, encode the voxels, upload, prepare all tracers
    Showing : Showing, the timed trace shader runs each frame
    Counting : Counting, the counting shader runs and writes the work list and the ray log
    Measuring : Measuring, each tracer runs for some frames, the camera stays still
```

This diagram is a statechart. A statechart shows the states of a program and the events that move it from one state to the next.

The important fact: Tab is instant, but E and B are slow. When a scene loads, the window prepares every tracer for it at once. So Tab only picks another tracer that is already ready. E and B change the voxel data itself. Then the renderer encodes the voxels again, uploads them, and prepares every tracer again (diagrams 3 and 4).

In the Counting state, the trace time on the panel is not a result, because the counting shader is slower. A right click on a pixel starts the [ray inspector](Measuring#ray-inspector): the counting shader also writes every step of that one ray, and the panel lists them.

Code: [`Interactive.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/Interactive.cpp), [`ControlPanel.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/src/app/ControlPanel.cpp).

## How the data flow is checked

Two tests follow the same paths as the diagrams:

- Round trip. Each encoding must give back the same voxels: `decode(encode(model))` equals `model`. This checks diagram 3.
- Agreement. The same rays go through every tracer. The hit lists must agree, with at most 1 ray in 10,000 that differs. A CPU test of every voxel cube gives the reference ([decision](Measuring#decision-cube-by-cube-check)). This checks diagrams 4, 6 and 7.

See [Correctness checks](Measuring#correctness-checks). Code: [`TestEncodings.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestEncodings.cpp), [`TestAgreement.cpp`](https://github.com/bilgehansavgu/masters-thesis-voxel-rt/blob/main/Renderer/tests/TestAgreement.cpp).
