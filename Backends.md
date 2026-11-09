# Backends

Kompute separates the API from its runtime backends. The `kompute-core` artifact contains only the API and has no runtime dependencies — it is sufficient for compiling code against Kompute. To actually run compute shaders, a backend module must be added.

## Available Backends

| Module | Technology | Platforms |
|---|---|---|
| `kompute-opengl` | OpenGL 4.3 via LWJGL | Linux, Windows |
| `kompute-vulkan` | Vulkan 1.3 via LWJGL | Linux, Windows, macOS (MoltenVK) |

See [[Vulkan Backend]] for the Vulkan backend, including setup and the differences to OpenGL.

## OpenGL Backend

Add `kompute-opengl` and the LWJGL native bindings matching your target platform.

### Gradle (Kotlin DSL)

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    implementation("com.github.klaushauschild1984.kompute:kompute-core:v0.9.0")
    runtimeOnly("com.github.klaushauschild1984.kompute:kompute-opengl:v0.9.0")

    implementation(platform("org.lwjgl:lwjgl-bom:3.3.4"))
    runtimeOnly("org.lwjgl:lwjgl::natives-linux")       // or natives-windows
    runtimeOnly("org.lwjgl:lwjgl-glfw::natives-linux")
    runtimeOnly("org.lwjgl:lwjgl-opengl::natives-linux")
}
```

### Maven

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.lwjgl</groupId>
            <artifactId>lwjgl-bom</artifactId>
            <version>3.3.4</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>com.github.klaushauschild1984.kompute</groupId>
        <artifactId>kompute-core</artifactId>
        <version>v0.9.0</version>
    </dependency>
    <dependency>
        <groupId>com.github.klaushauschild1984.kompute</groupId>
        <artifactId>kompute-opengl</artifactId>
        <version>v0.9.0</version>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.lwjgl</groupId>
        <artifactId>lwjgl</artifactId>
        <classifier>natives-linux</classifier>  <!-- or natives-windows -->
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.lwjgl</groupId>
        <artifactId>lwjgl-glfw</artifactId>
        <classifier>natives-linux</classifier>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.lwjgl</groupId>
        <artifactId>lwjgl-opengl</artifactId>
        <classifier>natives-linux</classifier>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

### Native classifiers

| Platform | Classifier |
|---|---|
| Linux x64 | `natives-linux` |
| Windows x64 | `natives-windows` |

## Headless Operation

The OpenGL backend requires a display server and an OpenGL-capable GPU. On headless systems — such as CI runners — use `xvfb-run` to provide a virtual framebuffer:

```bash
xvfb-run ./gradlew build
```

### GitHub Actions

```yaml
- name: Install Xvfb
  run: sudo apt-get install -y xvfb

- name: Build
  run: xvfb-run ./gradlew build
```

`xvfb-run` starts a virtual X display, executes the given command, and shuts down the display afterwards. No real GPU is required — the virtual framebuffer satisfies LWJGL's display requirement and OpenGL rendering is handled by a software rasterizer (Mesa/llvmpipe).

> **Note:** macOS is not supported by the OpenGL backend. OpenGL on macOS is capped at version 4.1; compute shaders require 4.3. Use the [[Vulkan Backend]] on macOS.
