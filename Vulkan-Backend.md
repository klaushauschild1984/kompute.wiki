# Vulkan Backend

The Vulkan backend (`kompute-vulkan`) runs compute shaders through Vulkan via LWJGL. It supports Linux, Windows and macOS (via MoltenVK) and is the way to use Kompute on macOS, where the OpenGL backend cannot run (see [[Backends]]). It implements the same API as the OpenGL backend, so application code only changes in how the backend is created — shaders need a few Vulkan-specific adjustments, see [Shader differences](#shader-differences).

## Setup

Add `kompute-vulkan` and the LWJGL natives matching your target platform.

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    implementation("com.github.klaushauschild1984.kompute:kompute-core:v1.0.0")
    runtimeOnly("com.github.klaushauschild1984.kompute:kompute-vulkan:v1.0.0")

    implementation(platform("org.lwjgl:lwjgl-bom:3.4.3"))
    runtimeOnly("org.lwjgl:lwjgl::natives-linux")        // natives-windows, natives-macos, natives-macos-arm64
    runtimeOnly("org.lwjgl:lwjgl-shaderc::natives-linux")
    runtimeOnly("org.lwjgl:lwjgl-spvc::natives-linux")
    runtimeOnly("org.lwjgl:lwjgl-vma::natives-linux")
    // macOS only: ships the MoltenVK loader
    // runtimeOnly("org.lwjgl:lwjgl-vulkan::natives-macos-arm64")
}
```

On Linux and Windows the Vulkan loader and driver come from the system, so there is no `lwjgl-vulkan` natives dependency. Only macOS needs it, because it provides the MoltenVK loader that translates Vulkan to Metal.

### Vulkan driver

| Platform | What is needed |
|---|---|
| Linux | `libvulkan1` plus a driver for your GPU (e.g. Mesa `mesa-vulkan-drivers`, or the NVIDIA proprietary driver) |
| Windows | the Vulkan-capable GPU driver |
| macOS | nothing, MoltenVK is part of the `lwjgl-vulkan` natives |

For headless systems such as CI runners, Mesa's CPU rasterizer lavapipe is sufficient:

```bash
sudo apt-get install -y mesa-vulkan-drivers libvulkan1
```

## Usage

```kotlin
Kompute.vulkan().use { vulkan ->
    val input = StorageBuffer<FloatArray>(0).data(floatArrayOf(1f, 2f, 3f))
    val output = StorageBuffer<FloatArray>(1).size(3).asOutput()

    vulkan.shader(ShaderSource.Glsl.Code(SHADER)).compile().use { shader ->
        shader.dispatch(3, input, output).use { result ->
            println(result[output].toList())
        }
    }
}
```

The backend targets Vulkan 1.3. If several devices are present, it picks the best one by device type, memory and API version; see [Device selection](#device-selection-and-diagnostics) to influence that.

## Shader differences

GLSL is compiled to SPIR-V with shaderc, and the descriptor bindings are reflected from the SPIR-V and validated against the data passed to `dispatch()`. Compared to OpenGL:

- **GLSL dialect:** use `#version 450`, and give every resource an explicit `binding`:
  ```glsl
  #version 450
  layout(local_size_x = 64) in;
  layout(std430, binding = 0) readonly buffer In { float values[]; } inBuffer;
  layout(std430, binding = 1) writeonly buffer Out { float values[]; } outBuffer;
  layout(std140, binding = 2) uniform Params { float factor; };
  layout(binding = 3, rgba8) uniform writeonly image2D img;
  ```
- **SPIR-V:** precompiled shaders can be passed directly via `ShaderSource.Spirv.Bytecode`, `.File` or `.Stream`. The OpenGL backend rejects them.
- **Atomic counters:** Vulkan has no `atomic_uint`. An [[Atomic Counter]] is a storage buffer with an atomic operation, see the Vulkan variant on that page.
- **Named uniforms:** not supported, [[Named Uniform]] is OpenGL-only. Use a [[Uniform Buffer Object]] instead.
- **Images:** the format qualifier must match the Kotlin `Format`, as in OpenGL. `R8` additionally needs the `shaderStorageImageExtendedFormats` feature, which Kompute enables when the device offers it.

## 64 bit types

`LongArray` and `DoubleArray` storage buffers need the device features `shaderInt64` and `shaderFloat64`. Kompute enables them when the device supports them, and rejects a shader that needs a missing feature with a `KomputeConfigurationException` before the pipeline is created:

```
The shader uses `double`, but the Vulkan device lacks shaderFloat64 (Metal on macOS has no `double`)
```

- **macOS:** Metal has no `double`, so `DoubleArray` buffers and `double` in shaders do not work with MoltenVK. `LongArray` works.
- `LongArray` needs `#extension GL_ARB_gpu_shader_int64 : enable` in the shader.

## Buffers and lifetime

As in the OpenGL backend, `StorageBuffer` and `AtomicCounter` are **persistent**: the GPU memory is allocated for the first dispatch and reused by all following dispatches with the same object, so state like particle positions survives between dispatches. The memory is released when the object is garbage collected or the backend is closed. Changed data of the same size is not uploaded again, only a changed size replaces the buffer. An `AtomicCounter` is reset to its start value on every dispatch.

`UniformBufferObject` and `Image2D` are created per dispatch and released when the result is read or closed — always use the result in a `use {}` block, see [[Reading Results]].

Because the buffers are persistent, a [[Pipeline]] works as with OpenGL: the intermediate buffers of the stages stay on the GPU.

Closing the backend releases everything that belongs to it, including compiled shaders and results that were never closed and the persistent buffers. It is still good practice to close shaders and results yourself, because they hold GPU memory until then.

## Performance

A dispatch is kept cheap, because for small dispatches the submission to the GPU costs more than the shader:

- the uploads, the dispatch and the readbacks of a dispatch share submissions, and all outputs of a result are read in one go
- descriptor sets are reused as long as a dispatch binds the same persistent buffers (`StorageBuffer`, `AtomicCounter`), so loops that only use those are the cheapest case; a `UniformBufferObject` or an `Image2D` is created per dispatch and always needs a new descriptor set
- on devices with unified memory, persistent buffers are accessed directly: reading their contents needs no submission at all, and uploads need no staging copy

Whether the direct access is used depends on the memory types of the device, it is only used for memory that is device-local, host-visible and host-cached. Devices without such memory, e.g. discrete GPUs, are expected to keep the buffers in device memory and copy through staging buffers; this is not verified on a discrete GPU yet, see [[Tested Setups]]. Set `kompute.backend.vulkan.directAccess` to `false` to force staging.

## Device selection and diagnostics

System properties, set as JVM arguments (`-Dname=value`):

| Property | Effect |
|---|---|
| `kompute.backend.vulkan.device` | only devices whose name contains the value (case-insensitive) are considered; initialization fails if none match |
| `kompute.backend.vulkan.dedicatedComputeQueue` | `true` prefers a compute queue family without graphics capabilities, falling back to a combined family |
| `kompute.backend.vulkan.validation` | `true` enables the Khronos validation layer (`VK_LAYER_KHRONOS_validation`) and routes its messages to the logger; initialization fails if the layer is not installed |
| `kompute.backend.vulkan.timeout` | the number of seconds to wait for the GPU to finish a submission, `0` or unset waits forever. When it elapses a `VulkanTimeoutException` is thrown, the backend is unusable afterwards and has to be closed. Meant to abort hung shaders |
| `kompute.backend.vulkan.directAccess` | `true` by default. On devices with unified memory (e.g. integrated GPUs) persistent buffers are then read and written directly, without staging copies. `false` always uses staging buffers |

The validation layer checks every Vulkan call and slows the backend down, so use it for development only. Install it with the `vulkan-validationlayers` package (Ubuntu) or the LunarG Vulkan SDK.

In a checkout of Kompute, `./gradlew :kompute-vulkan:test -PvulkanValidation=true` runs the test suite with the layer enabled and fails every test during which the layer reports an error.

## Limits

Before a dispatch, Kompute validates the work group counts, the image size and the storage and uniform buffer ranges against the limits of the device and throws a `KomputeConfigurationException` with the limit in the message.
