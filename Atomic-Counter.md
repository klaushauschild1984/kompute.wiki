# Atomic Counter

Atomic counters allow threads to increment a shared counter safely across parallel invocations — useful for algorithms like Monte Carlo sampling where multiple threads accumulate a result. They are declared in GLSL with `layout(binding = N) uniform atomic_uint` and always operate in read-write mode: an initial value is uploaded before dispatch and the result is read back afterwards.

## Shader

```glsl
layout(binding = 0) uniform atomic_uint hits;
```

Vulkan has no `atomic_uint`. With the [[Vulkan Backend]] the counter is a storage buffer holding a single `uint`, incremented with an atomic operation:

```glsl
layout(std430, binding = 0) buffer Counter { uint hits; };

void main() {
    atomicAdd(hits, 1u);
}
```

## Kotlin

```kotlin
val counter = AtomicCounter(0)           // starts at 0
val counter = AtomicCounter(0).start(42) // starts at 42
```

## Reading Results

```kotlin
val result = shader.dispatch(64, counter)
val count: Int = result[counter]
```

See [[Reading Results]] for all result types.
