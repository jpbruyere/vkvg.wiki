vkvg has a tripple buffering system. First, points and pathes are emitted with path commands like `MoveTo`, `LineTo`, `CurveTo`, etc...
Draw commands (`Fill`, `Stroke`) construct vertices with indices and output result in buffers on the cpu side. They also record draw commands in the recording command buffer.
On flushing, cpu caches with vertices and indices are copied into vulkan buffer and command buffers are swapped. The `FlushFence` ensure drawing is complete before this operation.

![buffering](buffering.png  "buffering")