# Decision: the file on disk holds voxels, not encoded bricks

Status: accepted
Date: 2026-11-15

## Context

The plan for step 1 named a scene file that holds the bricks in the 2012 format. The window must also switch between encodings while it runs ([Encoding socket](Encoding-Socket)). [Voxelization](Voxelization) of a large mesh takes seconds. Encoding takes less time than that: about 0.1 s for Lucy at 2048 voxels and 1.5 to 3 s at 8192 voxels.

## Decision

The tool writes a voxel file (`.voxels`). It holds the voxel model before any encoding: one bit for each voxel of each stored brick, and one normal for each filled voxel. The renderer reads this file and applies the selected encoding when it loads the model.

The file starts with a header in JSON text that names the grid, the source mesh, and each data section. A text editor can read the header.

## Rejected options

- **One scene file for each encoding.** The window then needs one file for each encoding of each model, and a new encoding needs a new run of the tool for every model.
- **A scene file and a voxel file.** The scene file adds nothing yet, because encoding is fast. It becomes useful when bricks are loaded from disk on demand, which is not part of the thesis plan so far.
- **A known container format such as HDF5.** It adds a large library for four arrays.

## Consequences

- One file for each model and resolution. Every encoding, present and future, reads the same file.
- The voxel model stays in main memory while the window runs, so that a switch needs no file read. For Lucy at 8192 voxels this is about 0.5 GB.
- The file is the reference for the round trip check: an encoding is correct when its decoded voxels equal the file.
- The file is large (477 MiB for Lucy at 8192 voxels) and stays out of git, in `Thesis/Models/`.
