# Reading Results

After `dispatch()`, results are retrieved by passing the output object as a key into the result map:

```kotlin
val data: FloatArray       = result[output]    // StorageBuffer
val count: Int             = result[counter]   // AtomicCounter
val image: Image2DResult   = result[image2D]   // Image2D
```

Only objects declared as output are readable. Input-only `StorageBuffer` instances are not present in the result.

## Full Example

```kotlin
Kompute.openGL().use { openGL ->
    val input   = StorageBuffer<FloatArray>(0).data(floatArrayOf(1f, 2f, 3f))
    val output  = StorageBuffer<FloatArray>(1).size(3).asOutput()
    val counter = AtomicCounter(2)

    val result = openGL
        .shader(ShaderSource.Code(glslCode))
        .compile()
        .use { it.dispatch(3, input, output, counter) }

    println(result[output].contentToString())
    println(result[counter])
}
```
