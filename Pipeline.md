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
val intermediate = StorageBuffer<FloatArray>(1).size(128)
    .asReadWrite(floatArrayOf()) // placeholder — GPU fills this in stage 1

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

`Stage` implements `AutoCloseable by shader` — the compiled shader is closed automatically after its dispatch completes.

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
    val intermediate = StorageBuffer<FloatArray>(1).size(4).asReadWrite(floatArrayOf())
    val output       = StorageBuffer<FloatArray>(2).size(4).asOutput()

    val stage1 = Stage(
        shader = openGL.shader(ShaderSource.fromClasspath("double.glsl")).compile(),
        x = 4,
        data = listOf(input, intermediate)
    )
    val stage2 = Stage(
        shader = openGL.shader(ShaderSource.fromClasspath("negate.glsl")).compile(),
        x = 4,
        data = listOf(intermediate, output)
    )

    Pipeline().execute(stage1, stage2).use { result ->
        println(result[output].contentToString()) // [-2.0, -4.0, -6.0, -8.0]
    }
}
```

## GPU Synchronisation

A `glMemoryBarrier` is issued after every dispatch. This ensures that writes from one stage are visible to the next before it begins reading.
