# Ray casting

Ray casting makes an image by sending one [ray](Ray) from the camera through each pixel and finding the first object it hits (the closest [hit](Hit)). The pixel gets a color from that hit. Ray tracing is the wider term: it also sends more rays from the hit points, for example shadow rays toward a light.

## Why it is expensive

At 1920 × 1080 there are 2,073,600 rays per frame. The step 0 scene has 382 boxes, so a test of each ray against each box is about 792 million tests per frame. A voxel model has millions of pieces, so this brute-force method costs `O(rays × primitives)` and is far too slow.

An [acceleration structure](Acceleration-Structure) brings the cost down to about `O(rays × log primitives)`.

Related: [Thesis question](Thesis-Question).
