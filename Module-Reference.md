How to read type signatures:\
`PortName :: InputType -> OutputType`

### Audio IO
***

#### AudioIO
`Input :: Vec<Vec<f32>> -> usize`\
`Output :: usize -> Vec<Vec<f32>>`

This module currently implements real time Audio IO via the JACK Audio Connection Kit on Linux. Its type signature is currently less than ideal, both for cache coherence and usability, and its semantics will likely change. The outer `Vec`s hold channels (currently 2), and the inner `Vec`s hold samples (currently filled to the buffer size). The `usize` types are currently just used as markers to signal when data is requested.

It writes out the value `1` to `Input` when it is ready to receive an input frame, which it will read when available and write to the JACK client. If the frame is not received within the buffer period, silence will instead be written out to JACK.

Upon `Output` receiving an arbitrary `usize` value, it will write a single frame when one becomes available. If no value is received before the buffer period expires, the frame will be dropped.