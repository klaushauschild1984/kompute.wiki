Kompute is a Kotlin library for GPU compute shaders. It provides a high-level API for managing GPU resources, executing compute operations, and handling data transfers between CPU and GPU.

## Setup

- [[Backends]] — backend modules, LWJGL natives per OS, headless operation
- [[Vulkan Backend]] — Vulkan setup, shader differences to OpenGL, device selection, macOS
- [[Tested Setups]] — which backend was verified on which OS, driver and hardware, and how to share yours

## API

- [[Shader Sources]] — loading shaders from code, file, or classpath
- [[Storage Buffer]] — primary data exchange between CPU and GPU
- [[Uniform Buffer Object]] — read-only configuration data via std140 layout
- [[Named Uniform]] — typed values passed by name (scalars, vectors, matrices)
- [[Atomic Counter]] — thread-safe shared counters across parallel invocations
- [[Image2D]] — GPU-side image generation via `image2D`
- [[Reading Results]] — retrieving output after dispatch
- [[Pipeline]] — multi-stage dispatch without CPU round-trips between stages
- [[Async Dispatch]] — non-blocking dispatch via Kotlin Coroutines (`kompute-coroutines`)
- [[Gpu Struct Serialization]] — compile-time `toByteArray()`/`fromByteArray()`/`sizeOf()` with std140/std430 alignment and fixed or dynamic array fields (`kompute-serialization`)

## Examples

- [[Showcase]] — ready-to-run examples (Monte Carlo π, Mandelbrot)

## Performance

- [[Benchmarks]] — JMH benchmark results
