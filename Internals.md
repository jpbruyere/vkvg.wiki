# Internals

### Buffering
**VKVG** has a tripple buffering system. First, points and pathes are emitted with path commands (`MoveTo`, `LineTo`, `CurveTo`, etc..). Draw commands (`Fill`, `Stroke`) construct vertices with indices and output result in buffers on the cpu side and depending on the *Preserve* suffix presence for the draw command, point and path arrays are preserve or not. They also record draw commands in the recording command buffer.
On flushing, cpu caches with vertices and indices are copied into vulkan buffers and command buffers are swapped. The `FlushFence` ensure drawing is complete before this operation.

![buffering](buffering.png  "buffering")

This architecture allows drawing while the gpu is working.
### The path array
The path array holds the subpath topology to pass to the draw commands (fill, stroke).
While the point array is a list of 2d coordinates, the path array keep track of the sections begin/end points. The array is composed of 32 bit integers with only **30**  bits coding point indices, the remaining 2 bits of each begin/end couples are use for additional informations on the path topology.  This make **4**  bits to store additional details on the subpath.

The most significant bit of the subpath start point is the Close/open state of the path.

The path array also holds subpath curved segments begin/end points. Curve points are computed by the path command (CurvedTo, Arc) and stored in the buffer as multiple straight segments with enough resolution to give the illusion of a curve. Curved lines must not be affected by the line join parameter during a stroke or fill command. When a draw command is computing stroke or fill for a curved segment, the line join parameter must be ignored.

The second most significant bit of the start point holds if the subpath contains at least one curve. If true, the next start/stop couples are segments in the subpath with the most significant bit of the segment start used to tell if the segment is a curve or not. When the end point index of the segment is the same index as the subpath end point, we can process the next subpath.

![pathes](pathes.png  "pathes")

One path with three sub pathes without curves, the second subpath is closed:

![pathes](subpathes.png  "pathes")

An open sub path containing one curved segment and one straight segment:

![pathes](segments.png "pathes")










