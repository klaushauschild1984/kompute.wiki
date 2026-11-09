# Pipeline

A `Pipeline` executes a sequence of compute shader stages without CPU round-trips between them. Intermediate `StorageBuffer`s are kept on the GPU — their handles are reused across stage boundaries and no read-back occurs until the final result is explicitly accessed.

## When to use

Use a `Pipeline` when multiple shader passes share data:

- Stage 1 writes results into a `StorageBuffer`
- Stage 2 reads that buffer and writes to another
- Only the output of the last stage is needed on the CPU

Without a pipeline, each `dispatch()` would read back all outputs to the CPU even if they are only consumed by the next stage.

## Building Stages

Each `Stage` combines a compiled shader with its dispatch dimensions and data:

```kotlin
// read-write buffer: the initial zeros are a placeholder, the GPU fills them in stage 1
val intermediate = StorageBuffer<FloatArray>(1).data(FloatArray(128)).asOutput()

val stage1 = Stage(
    shader = shader1,
    x = 64,
    data = listOf(input, intermediate)
)

val stage2 = Stage(
    shader = shader2,
    x = 64,
    data = listOf(intermediate, output)
)
```

A `Stage` does not close its shader — the lifetime of a compiled shader is yours, so it can be reused across pipeline executions. Close the shaders (e.g. with `use {}`) once the pipeline is no longer needed. `y` and `z` default to 1.

## Executing a Pipeline

```kotlin
val pipeline = Pipeline()
pipeline.execute(stage1, stage2).use { result ->
    val data: FloatArray = result[output]
    println(data.contentToString())
}
```

`execute()` dispatches all stages in order and returns a `PipelineResult`. Closing the `PipelineResult` releases all intermediate GPU resources accumulated across all stages.

## Full Example

```kotlin
Kompute.openGL().use { openGL ->
    val input        = StorageBuffer<FloatArray>(0).data(floatArrayOf(1f, 2f, 3f, 4f))
    val intermediate = StorageBuffer<FloatArray>(1).data(FloatArray(4)).asOutput()
    val output       = StorageBuffer<FloatArray>(2).size(4).asOutput()

    val double = openGL.shader(ShaderSource.Glsl.File(Path.of("shaders/double.glsl"))).compile()
    val negate = openGL.shader(ShaderSource.Glsl.File(Path.of("shaders/negate.glsl"))).compile()

    val stage1 = Stage(shader = double, x = 4, data = listOf(input, intermediate))
    val stage2 = Stage(shader = negate, x = 4, data = listOf(intermediate, output))

    Pipeline().execute(stage1, stage2).use { result ->
        println(result[output].contentToString()) // [-2.0, -4.0, -6.0, -8.0]
    }

    double.close()
    negate.close()
}
```

## GPU Synchronisation

Every stage is finished before the next one starts, so the writes of one stage are visible to the next. The OpenGL backend issues a `glMemoryBarrier` after every dispatch, the [[Vulkan Backend]] waits for each dispatch to complete.

The intermediate buffers stay on the GPU between the stages because `StorageBuffer`s are persistent: the same object always refers to the same GPU memory, in both backends.
