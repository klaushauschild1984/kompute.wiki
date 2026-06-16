# GPU Struct Serialization

The `kompute-serialization` module generates `toByteArray()` extension functions at compile time via [KSP](https://github.com/google/ksp). Annotate a Kotlin data class with `@GpuStruct` and its fields with `@GpuField` — the processor writes a correctly aligned `ByteArray` with no runtime reflection.

## Dependency

```kotlin
plugins {
    id("com.google.devtools.ksp") version "2.x.y-1.0.z"
}

dependencies {
    implementation("com.github.klaushauschild1984.kompute:kompute-serialization:v0.10.0")
    ksp("com.github.klaushauschild1984.kompute:kompute-serialization-processor:v0.10.0")
}
```

> **Note:** `kompute-serialization` requires Kotlin and KSP. There is no Java annotation processor equivalent.

## Annotations

| Annotation       | Target     | Purpose                                                                 |
|------------------|------------|-------------------------------------------------------------------------|
| `@GpuStruct`     | class      | Marks a class for code generation                                       |
| `@GpuField`      | property   | Marks a property for serialization; properties without it are skipped   |
| `@Align(n)`      | class      | Declares the base alignment of a nested struct or array element type    |

All three are pure marker annotations without parameters.

## Supported Field Types

| Kotlin type                 | GLSL equivalent | Notes                                              |
|-----------------------------|-----------------|----------------------------------------------------|
| `Int`                       | `int`           | 4 bytes, 4-byte aligned                            |
| `Float`                     | `float`         | 4 bytes, 4-byte aligned                            |
| `Boolean`                   | `bool`          | 4 bytes, 4-byte aligned                            |
| `@GpuStruct` class          | struct          | Requires `@Align` on the nested class              |
| `FloatArray` / `IntArray` / `BooleanArray` | array of scalars | Must be the last field; element count is runtime-dynamic |
| `Array<T>` where `T : @GpuStruct` | array of structs | Must be the last field; `T` requires `@Align`  |

## Memory Layout Rules

### std140

- Scalars: 4-byte alignment  
- `vec3` / nested struct with 3 floats: typically 16-byte alignment (set via `@Align(16)`)  
- Array element stride: `max(element base alignment, 16)`  
- Trailing padding aligns the struct size to the largest member alignment

### std430

- Scalars: 4-byte alignment  
- Array element stride equals the element's natural alignment (no 16-byte minimum)  
- Otherwise identical to std140

## Usage

```kotlin
@Align(16)
@GpuStruct
data class Vector3f(
    @GpuField val x: Float,
    @GpuField val y: Float,
    @GpuField val z: Float,
)

@GpuStruct
data class DirectionalLight(
    @GpuField val direction: Vector3f,
    @GpuField val intensity: Float,
    @GpuField val color: Vector3f,
    @GpuField val ambient: Float,
)

val bytes = DirectionalLight(
    direction = Vector3f(1f, 0f, 0f),
    intensity = 0.8f,
    color = Vector3f(1f, 1f, 1f),
    ambient = 0.1f,
).toByteArray()

UniformBufferObject(0).data(bytes)
```

### Layout selection

The memory layout standard is chosen at the call site, not on the annotation. The generated `toByteArray()` accepts an optional `layout` parameter whenever the struct's memory layout actually differs between std140 and std430 — for example, when it contains a primitive array whose element stride diverges:

```kotlin
// UBO — std140 (default)
val uboBytes = FloatBuffer(floatArrayOf(1f, 2f, 3f)).toByteArray()

// SSBO — std430 (compact stride)
val ssboBytes = FloatBuffer(floatArrayOf(1f, 2f, 3f)).toByteArray(Layout.STD430)
```

When both layouts produce identical output (e.g. a struct whose nested types all have `@Align(16)`), the processor generates a single `toByteArray()` without the parameter.

The generated layout for `DirectionalLight` under std140:

| Field       | Offset | Size | Padding before |
|-------------|--------|------|----------------|
| `direction` | 0      | 12   | 0              |
| `intensity` | 16     | 4    | 4 (vec3 → 16)  |
| `color`     | 32     | 12   | 12             |
| `ambient`   | 48     | 4    | 4              |
| *(trailing)*| —      | 12   | —              |

Total: 64 bytes.

## Array Fields

Arrays are always dynamic in length — the `ByteArray` size is computed at runtime from the array's `.size`. An array field **must be the last field** in the struct; the processor emits a compile error otherwise.

```kotlin
@GpuStruct
data class LightList(
    @GpuField val count: Int,
    @GpuField val lights: Array<DirectionalLight>,
)
```

Generated buffer size expression: `4 + lights.size * <stride>`.

## Limitations

- **Kotlin only** — KSP runs only on Kotlin sources; Java classes cannot be annotated.
- **One array field** — only the last field may be an array; multiple arrays are not supported.
- **No `vec2` / `vec4` built-in** — multi-component vectors must be modelled as nested `@GpuStruct` with an explicit `@Align`.
