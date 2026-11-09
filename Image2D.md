# Image2D

`image2D` allows compute shaders to write directly to a 2D texture — enabling GPU-side image generation without transferring intermediate data back to the CPU. The shader writes pixel data via `imageStore`; after dispatch the raw bytes are read back as an `Image2DResult`.

## Shader

```glsl
layout(binding = 0, rgba8) uniform writeonly image2D outputImage;

void main() {
    ivec2 pos = ivec2(gl_GlobalInvocationID.xy);
    imageStore(outputImage, pos, vec4(1.0, 0.0, 0.0, 1.0)); // red pixel
}
```

## Kotlin

```kotlin
val image = Image2D(0).dimension(1024, 768)                            // RGBA8 by default
val image = Image2D(0).dimension(1024, 768).format(Image2D.Format.R8)  // grayscale
```

## Formats

| Format            | GLSL qualifier | Bytes/pixel | `toBufferedImage()` |
|-------------------|----------------|-------------|---------------------|
| `RGBA8` (default) | `rgba8`        | 4           | `TYPE_INT_ARGB`     |
| `R8`              | `r8`           | 1           | `TYPE_BYTE_GRAY`    |

The GLSL format qualifier in the `layout` declaration must match the Kotlin `Format`.

With the [[Vulkan Backend]], `R8` additionally needs the `shaderStorageImageExtendedFormats` device feature, which Kompute enables when the device supports it.

## Reading Results

```kotlin
val result: Image2DResult = result[image]
val bytes: ByteArray      = result.data                  // raw bytes, always available
val img: BufferedImage?   = result.toBufferedImage()     // null if format is not supported
```

> **Note:** `toBufferedImage()` depends on `java.awt` (`java.desktop` module). It is not available on minimal JRE distributions built with `jlink` without that module. The raw `Image2DResult.data` bytes are always accessible as a fallback.
