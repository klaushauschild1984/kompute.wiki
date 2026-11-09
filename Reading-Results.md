# Reading Results

`ShaderResult` implements `AutoCloseable` — always use it in a `use {}` block to ensure GPU resources are released.

After `dispatch()`, results are retrieved by passing the output object as a key inside the `use` block:

```kotlin
shader.dispatch(3, input, output, counter).use { result ->
    val data: FloatArray       = result[output]    // StorageBuffer
    val count: Int             = result[counter]   // AtomicCounter
    val image: Image2DResult   = result[image2D]   // Image2D
}
```

Only objects declared as output are readable. Input-only `StorageBuffer` instances are not present in the result.

## Full Example

```kotlin
Kompute.openGL().use { openGL ->
    val input   = StorageBuffer<FloatArray>(0).data(floatArrayOf(1f, 2f, 3f))
    val output  = StorageBuffer<FloatArray>(1).size(3).asOutput()
    val counter = AtomicCounter(2)

    val (data, count) = openGL
        .shader(ShaderSource.Glsl.Code(glslCode))
        .compile()
        .use { shader ->
            shader.dispatch(3, input, output, counter)
                .use { it[output] to it[counter] }
        }

    println(data.contentToString())
    println(count)
}
```
