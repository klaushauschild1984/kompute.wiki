# Showcase

Ready-to-run examples in the `kompute-showcase` module that demonstrate Kompute's API against real compute problems.

## Monte Carlo π Approximation

Approximates π by sampling random points in the unit square and counting how many fall inside the unit circle (x² + y² ≤ 1). The ratio converges to π/4 — so π ≈ 4 × hits / samples. Each GPU thread evaluates one sample independently; an `AtomicCounter` accumulates hits safely across all parallel threads.

Convergence is O(1/√N) — roughly one additional correct decimal place per 100× more samples. The GPU advantage lies in parallelism: all samples are evaluated simultaneously rather than sequentially.

```kotlin
MonteCarloPiApproximation(samples = 1_000_000).use { monteCarlo ->
    val pi = monteCarlo.approximate()
    println("π ≈ $pi")
}
```

## Mandelbrot Renderer

Renders the Mandelbrot set entirely on the GPU — one thread per pixel. Each thread iterates z = z² + c until |z| > 2 or the iteration limit is reached; points that never escape are part of the set (rendered black). Colors are computed via smooth coloring — `iter - log₂(log₂(|z|))` — which eliminates visible iteration bands and produces continuous gradients across the boundary.

![Mandelbrot](https://raw.githubusercontent.com/klaushauschild1984/kompute/main/docs/mandelbrot.png)

The shader is compiled once; `dispatch()` can be called repeatedly with different `Config` values — enabling pan and zoom without recompilation.

```kotlin
MandelbrotRenderer().use { renderer ->
    val image = renderer.render(MandelbrotRenderer.Config(
        width = 800,
        height = 600,
        maxIterations = 256,
        centerX = -0.5,
        zoom = 1.0,
    ))
    ImageIO.write(image, "PNG", File("mandelbrot.png"))
}
```
