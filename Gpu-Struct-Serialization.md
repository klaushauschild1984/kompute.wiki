# GPU Struct Serialization

The `kompute-serialization` module generates `toByteArray()`, `fromByteArray()`, and `sizeOf()` extension functions at compile time via [KSP](https://github.com/google/ksp). Annotate a Kotlin data class with `@GpuStruct` and its fields with `@GpuField` — the processor writes and reads a correctly aligned `ByteArray` with no runtime reflection.

## Dependency

```kotlin
plugins {
    id("com.google.devtools.ksp") version "2.x.y-1.0.z"
}

dependencies {
    implementation("com.github.klaushauschild1984.kompute:kompute-serialization:x.y.z")
    ksp("com.github.klaushauschild1984.kompute:kompute-serialization-processor:x.y.z")
}
```

> **Note:** `kompute-serialization` requires Kotlin and KSP. There is no Java annotation processor equivalent.

## Annotations

| Annotation      | Target   | Purpose                                                                          |
|-----------------|----------|-----------------------------------------------------------------------------------|
| `@GpuStruct`    | class    | Marks a class for code generation                                                |
| `@GpuField`     | property | Marks a property for serialization; properties without it are skipped           |
| `@Align(n)`     | class    | Declares the base alignment of a nested struct or array element type            |
| `@FixedSize(n)` | property | Declares a statically-sized array field with `n` elements — may appear anywhere in the struct |

`@GpuField` and `@GpuStruct` are pure markers; `@Align` and `@FixedSize` each take an `Int` value.

## Supported Field Types

| Kotlin type                                | GLSL equivalent  | Notes                                                                  |
|---------------------------------------------|------------------|-------------------------------------------------------------------------|
| `Int`                                       | `int`            | 4 bytes, 4-byte aligned                                                |
| `Float`                                     | `float`          | 4 bytes, 4-byte aligned                                                |
| `Boolean`                                   | `bool`           | 4 bytes, 4-byte aligned                                                |
| `@GpuStruct` class                          | struct           | Requires `@Align` on the nested class                                 |
| `FloatArray` / `IntArray` / `BooleanArray`  | array of scalars | Dynamically sized unless annotated with `@FixedSize(n)` — see [Array Fields](#array-fields) |
| `Array<T>` where `T : @GpuStruct`           | array of structs | Same sizing rules as above; `T` requires `@Align`                     |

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

The memory layout standard is chosen at the call site, not on the annotation. `toByteArray()`, `fromByteArray()`, and `sizeOf()` each accept an optional `layout` parameter whenever the struct's memory layout actually differs between std140 and std430 — for example, when it contains a primitive array whose element stride diverges:

```kotlin
// UBO — std140 (default)
val uboBytes = FloatBuffer(floatArrayOf(1f, 2f, 3f)).toByteArray()

// SSBO — std430 (compact stride)
val ssboBytes = FloatBuffer(floatArrayOf(1f, 2f, 3f)).toByteArray(Layout.STD430)
```

When both layouts produce identical output (e.g. a struct whose nested types all have `@Align(16)`), the processor generates a single overload without the parameter.

The generated layout for `DirectionalLight` under std140:

| Field       | Offset | Size | Padding before |
|-------------|--------|------|----------------|
| `direction` | 0      | 12   | 0              |
| `intensity` | 16     | 4    | 4 (vec3 → 16)  |
| `color`     | 32     | 12   | 12             |
| `ambient`   | 48     | 4    | 4              |
| *(trailing)*| —      | 12   | —              |

Total: 64 bytes.

## Size and Deserialization

`sizeOf()` is generated as an extension on `KClass<T>` rather than on an instance — there is no `this` to serialize, so the struct type is identified explicitly:

```kotlin
val size = DirectionalLight::class.sizeOf() // 64
```

`fromByteArray()` mirrors `toByteArray()` in reverse: it reads fields at their statically known offsets and constructs the target type via its primary constructor — every `@GpuField` must therefore be a primary constructor parameter, or the processor emits a compiler error.

```kotlin
val restored = bytes.fromByteArray(DirectionalLight::class)
```

If the struct ends in a dynamically sized (non-`@FixedSize`) array, `sizeOf()` additionally requires an `elementCount: Int` parameter, since there is no instance to read a length from:

```kotlin
val size = LightList::class.sizeOf(elementCount = 4)
```

`fromByteArray()` never needs this parameter — for a dynamic trailing array it derives the element count from the remaining byte array length instead.

## Array Fields

Array fields come in two flavors, mirroring GLSL's own std140/std430 distinction between an unsized array (`float data[];`) and a fixed-size array (`float data[16];`).

### Dynamic arrays (unsized)

`FloatArray`, `IntArray`, `BooleanArray`, or `Array<T>` without `@FixedSize` are dynamically sized — the array's length is only known at runtime, from `.size`.

```kotlin
@GpuStruct
data class LightList(
    @GpuField val count: Int,
    @GpuField val lights: Array<DirectionalLight>,
)
```

Generated buffer size expression: `4 + lights.size * <stride>`.

Because the size is only known at runtime:

- at most one field may be a dynamic array, and it **must be the last field** in the struct;
- a struct shaped like this cannot be nested inside another `@GpuStruct` — neither as a plain field nor as an array element — since its total size isn't known at KSP-compile-time; the processor rejects this with a compiler error.

### Fixed-size arrays (`@FixedSize`)

Annotate an array field with `@FixedSize(n)` to declare its element count at compile time:

```kotlin
@GpuStruct
@Align(16)
class Particle(
    @GpuField @FixedSize(8) val history: Array<Vector3f>,
    @GpuField val velocity: Vector3f,
)
```

With a declared length, the field has a real, compile-time-known size (`n * elementStride`), so:

- it no longer needs to be the last field in the struct;
- it can be nested inside another `@GpuStruct` — as a plain field or as an array element — as long as that struct itself has `@Align`;
- `sizeOf()` returns a correct value directly, without an `elementCount` parameter;
- the generated `toByteArray()` validates the array's actual length against `n` at runtime and throws `IllegalArgumentException` on mismatch, e.g. `Expected 8 elements for 'history', but was 7`.

`fromByteArray()` always reconstructs exactly `n` elements, so no equivalent runtime check is needed on that side.

## Limitations

- **Kotlin only** — KSP runs only on Kotlin sources; Java classes cannot be annotated.
- **One dynamic array field** — at most one field may be a dynamically sized (non-`@FixedSize`) array, and it must be the last field. `@FixedSize` arrays have no such restriction and may appear anywhere, including nested structs.
- **No `vec2` / `vec4` built-in** — multi-component vectors must be modelled as nested `@GpuStruct` with an explicit `@Align`.
