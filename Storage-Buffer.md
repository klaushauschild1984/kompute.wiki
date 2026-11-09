# Storage Buffer

Storage buffers are the primary data exchange mechanism between CPU and GPU. They are bound in the shader via `layout(std430, binding = N)`.

## Type Mapping

| Kotlin        | GLSL                               | Hint                                                                      |
|---------------|------------------------------------|---------------------------------------------------------------------------|
| `IntArray`    | `int` / `ivec*` / `uint` / `uvec*` |                                                                           |
| `LongArray`   | `int64_t` / `uint64_t`             | Extension `#extension GL_ARB_gpu_shader_int64 : require` required in GLSL (Vulkan: needs the `shaderInt64` feature) |
| `FloatArray`  | `float` / `vec*` / `mat*`          |                                                                           |
| `DoubleArray` | `double` / `dvec*`                 | Vulkan: needs `shaderFloat64`, not available on macOS (Metal has no `double`) |
| `ByteArray`   | struct                             | manual layout                                                             |

## Modes

```kotlin
val input  = StorageBuffer<FloatArray>(0).data(floatArrayOf(1f, 2f, 3f))  // input
val output = StorageBuffer<FloatArray>(1).size(128).asOutput()             // output
val inout  = StorageBuffer<FloatArray>(2).data(existing).asOutput()        // read-write
```

- **Input** — data uploaded before dispatch, not read back
- **Output** — allocated on the GPU, read back after dispatch
- **Read-write** — data uploaded before dispatch and read back afterwards

## Reading Results

After dispatch, retrieve the result by passing the output buffer as a key:

```kotlin
val result = shader.dispatch(64, input, output)
val data: FloatArray = result[output]
```

See [[Reading Results]] for all result types.
