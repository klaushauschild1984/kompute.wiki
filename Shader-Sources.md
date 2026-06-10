# Shader Sources

Shaders can be loaded from different sources:

```kotlin
// Inline GLSL
ShaderSource.Code("...")

// File on disk
ShaderSource.File(Path.of("shaders/multiply.glsl"))

// Classpath resource
ShaderSource.Stream(MyClass::class.java.getResourceAsStream("shader.glsl")!!)
```

The shader source is passed to `backend.shader(...)` and compiled once. The compiled shader can be dispatched multiple times without recompilation.

```kotlin
openGL.shader(ShaderSource.File(Path.of("shaders/multiply.glsl"))).compile().use { shader ->
    repeat(10) { i ->
        val result = shader.dispatch(64, input, output)
    }
}
```
