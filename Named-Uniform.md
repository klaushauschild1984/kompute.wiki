# Named Uniform

Named uniforms pass typed values by name directly to the shader — no binding index required. Unlike UBOs, they are declared as plain `uniform` variables in the shader source.

> **Note:** Named uniforms are OpenGL-only. Vulkan has no lookup by name, use a [[Uniform Buffer Object]] with the [[Vulkan Backend]].

## Scalars

Shader:
```glsl
uniform float zoom;
uniform int maxIterations;
uniform bool highQuality;
uniform uint flags;
```

Kotlin:
```kotlin
NamedUniform<Float>("zoom").value(1.5f)
NamedUniform<Int>("maxIterations").value(256)
NamedUniform<Boolean>("highQuality").value(true)
NamedUniform<Int>("flags").value(0xFF).asUnsigned()
```

| Kotlin                 | GLSL      |
|------------------------|-----------|
| `Int`                  | `int`     |
| `Int` + `asUnsigned()` | `uint`    |
| `Float`                | `float`   |
| `Double`               | `double`  |
| `Boolean`              | `bool`    |

## Vectors

Shader:
```glsl
uniform vec3 center;
uniform ivec2 offset;
uniform dvec4 color;
```

Kotlin:
```kotlin
NamedUniform<FloatArray>("center").value(floatArrayOf(0f, 0f, 1f))
NamedUniform<IntArray>("offset").value(intArrayOf(10, 20))
NamedUniform<DoubleArray>("color").value(doubleArrayOf(1.0, 0.5, 0.0, 1.0))
```

| Kotlin                                 | GLSL                        |
|----------------------------------------|-----------------------------|
| `FloatArray` (size 2–4)                | `vec2` / `vec3` / `vec4`    |
| `IntArray` (size 2–4)                  | `ivec2` / `ivec3` / `ivec4` |
| `IntArray` + `asUnsigned()` (size 2–4) | `uvec2` / `uvec3` / `uvec4` |
| `DoubleArray` (size 2–4)               | `dvec2` / `dvec3` / `dvec4` |

## Matrices

Shader:
```glsl
uniform mat4 transform;
uniform mat3x2 projection;
uniform dmat3 rotation;
```

Kotlin:
```kotlin
NamedUniform<FloatArray>("transform").value(floatArrayOf(...)).asMatrix(4, 4)
NamedUniform<FloatArray>("projection").value(floatArrayOf(...)).asMatrix(3, 2)
NamedUniform<DoubleArray>("rotation").value(doubleArrayOf(...)).asMatrix(3, 3)
```

| Kotlin                                 | GLSL                        |
|----------------------------------------|-----------------------------|
| `FloatArray` + `asMatrix(N, N)`        | `mat2` / `mat3` / `mat4`    |
| `FloatArray` + `asMatrix(rows, cols)`  | `mat{cols}x{rows}`          |
| `DoubleArray` + `asMatrix(N, N)`       | `dmat2` / `dmat3` / `dmat4` |
| `DoubleArray` + `asMatrix(rows, cols)` | `dmat{cols}x{rows}`         |

> Matrices are stored in column-major order, matching OpenGL's default convention.
