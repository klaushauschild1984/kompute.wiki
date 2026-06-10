# Uniform Buffer Object

UBOs pass read-only configuration data from CPU to shader — ideal for parameters like viewport dimensions, zoom levels, or transformation matrices. Unlike storage buffers, the shader cannot write UBOs. They are bound via `layout(std140, binding = N)`.

## Type Mapping

| Kotlin      | GLSL                          |
|-------------|-------------------------------|
| `ByteArray` | struct (std140 memory layout) |

## std140 Layout

UBOs use std140 memory layout. The most common footgun: `vec3` is aligned to **16 bytes**, not 12. Manual padding is required.

Shader:
```glsl
layout(std140, binding = 0) uniform Params {
    vec3  center;   // 12 bytes — but std140 pads vec3 to 16 bytes
    float zoom;     // starts at offset 16, not 12
};
```

Kotlin:
```kotlin
val data = ByteBuffer.allocate(Float.SIZE_BYTES * 4 + Float.SIZE_BYTES)
    .order(ByteOrder.nativeOrder())
    .putFloat(centerX)
    .putFloat(centerY)
    .putFloat(centerZ)
    .putFloat(0f)       // padding — vec3 occupies 16 bytes in std140
    .putFloat(zoom)
    .array()
UniformBufferObject(0).data(data)
```

> A typed builder that handles std140 alignment automatically is planned — see [issue #9](https://github.com/klaushauschild1984/kompute/issues/9).
