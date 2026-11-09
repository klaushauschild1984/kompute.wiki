# Async Dispatch

The `kompute-coroutines` module provides asynchronous dispatch via Kotlin Coroutines. The `.async()` extension wraps a `CompiledShader` in an `AsyncCompiledShader` whose `dispatch()` overloads are `suspend` functions.

## Dependency

```kotlin
dependencies {
    implementation("com.github.klaushauschild1984.kompute:kompute-coroutines:v0.9.0")
}
```

## Usage

`.async()` is called on a compiled shader. The returned `AsyncCompiledShader` has the same `dispatch()` overloads (1-D, 2-D, 3-D) as `CompiledShader`, but each suspends the caller instead of blocking the thread.

```kotlin
Kompute.openGL().use { openGL ->
    val output = StorageBuffer<FloatArray>(1).size(128).asOutput()
    val result = openGL
        .shader(ShaderSource.Glsl.Code(glslCode))
        .compile()
        .async()
        .use { it.dispatch(64, StorageBuffer<FloatArray>(0).data(input), output) }
    println(result[output].contentToString())
}
```

`AsyncCompiledShader` implements `AutoCloseable` and delegates `close()` to the underlying `CompiledShader`.

## Threading

Dispatch runs on `Dispatchers.IO`. Concurrent dispatches on the OpenGL backend are not supported — OpenGL requires all calls to happen on the context thread. Issue concurrent dispatches sequentially or use `async()` solely for suspending the caller while the GPU works.
