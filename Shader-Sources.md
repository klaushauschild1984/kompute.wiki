# Shader Sources

Shaders can be loaded from different sources:

```kotlin
// Inline GLSL
ShaderSource.Glsl.Code("...")

// File on disk
ShaderSource.Glsl.File(Path.of("shaders/multiply.glsl"))

// Classpath resource
ShaderSource.Glsl.Stream(MyClass::class.java.getResourceAsStream("shader.glsl")!!)
```

Precompiled SPIR-V is available in the same three variants — `ShaderSource.Spirv.Bytecode`, `ShaderSource.Spirv.File` and `ShaderSource.Spirv.Stream`. Only the [[Vulkan Backend]] accepts SPIR-V, the OpenGL backend rejects it with a `KomputeConfigurationException`.

The shader source is passed to `backend.shader(...)` and compiled once. The compiled shader can be dispatched multiple times without recompilation.

```kotlin
openGL.shader(ShaderSource.Glsl.File(Path.of("shaders/multiply.glsl"))).compile().use { shader ->
    repeat(10) { i ->
        val result = shader.dispatch(64, input, output)
    }
}
```
