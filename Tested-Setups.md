# Tested Setups

Kompute talks to the GPU through the driver, and drivers differ — in the supported features, in limits and sometimes in plain bugs. This page lists the setups the test suites were run on, so you can see whether yours is covered. Setups marked **CI** are tested by GitHub Actions on every change; setups marked **manual** were run by hand on a developer machine.

## Vulkan backend (`kompute-vulkan`)

| OS | Device and driver | API | Source | Result |
|---|---|---|---|---|
| Ubuntu 24.04 | llvmpipe (LLVM 20.1.2), Mesa software rasterizer | Vulkan 1.4.318 | CI | all tests pass |
| Windows | llvmpipe (LLVM 18.1.8), Mesa software rasterizer | Vulkan 1.3.289 | CI | all tests pass |
| macOS | Apple Paravirtual device, MoltenVK (virtualized runner) | Vulkan 1.3.350 | CI | all tests pass, `DoubleArray` is not available, see [[Vulkan Backend]] |
| Ubuntu 24.04.5, kernel 6.17 | AMD Radeon 890M Graphics (RADV GFX1150, integrated), Mesa 25.2.8 | Vulkan 1.4.318 | manual | all tests pass |

The Vulkan tests run twice per setup: once with direct memory access where the device has memory for it, and once through staging buffers only (the Gradle task `testWithStaging`), so both paths are covered on every device. The Linux Vulkan CI job runs the tests with the Khronos validation layer (`VK_LAYER_KHRONOS_validation`), and a validation error fails the tests. A run with the layer on the AMD setup reported no validation messages either.

## OpenGL backend (`kompute-opengl`)

| OS | Device and driver | API | Source | Result |
|---|---|---|---|---|
| Ubuntu 24.04 | llvmpipe (LLVM 20.1.2) via Xvfb, Mesa 25.2.8 | OpenGL 4.5 | CI | all tests pass |
| Windows | D3D12 (Microsoft Basic Render Driver), Mesa 24.2.3 | OpenGL 4.6 | CI | all tests pass |
| Ubuntu 24.04.5, kernel 6.17 | AMD Radeon 890M Graphics (radeonsi), Mesa 25.2.8 | OpenGL 4.6 | manual | all tests pass |

## Not tested yet

Everything in the CI is a software rasterizer or a virtualized device, and the manual setup is a single integrated AMD GPU. Not covered yet:

- discrete GPUs (AMD, NVIDIA, Intel Arc), including the NVIDIA proprietary driver
- Intel integrated GPUs
- real Apple hardware (M-series) with MoltenVK
- Windows with a real GPU driver

## Share your setup

You do not need to write code to help. If you can run the tests on hardware that is not listed above, please open an issue with your results:

```bash
./gradlew :kompute-vulkan:test
./gradlew :kompute-opengl:test
```

Please include
- the operating system and version
- the GPU and the driver version
- the log line `Vulkan Backend initialized with device: ...` or `OpenGL Backend initialized with renderer: ...` from the test output
- the test result, and the names of failing tests if there are any

If the Khronos validation layer is installed (e.g. the `vulkan-validationlayers` package), run the Vulkan tests with it. Validation errors then fail the tests:

```bash
./gradlew :kompute-vulkan:test -PvulkanValidation=true
```

On a machine with several GPUs, the Vulkan backend picks the best one by default. To test a specific device, pass the system property from [[Vulkan Backend]] to the test JVM, for example:

```bash
JAVA_TOOL_OPTIONS="-Dkompute.backend.vulkan.device=radv" ./gradlew :kompute-vulkan:test
```
