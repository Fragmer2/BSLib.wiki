# BSLib: A Modern Paper Plugin Framework

BSLib is a comprehensive framework designed to accelerate the development of modern Minecraft Paper plugins. It provides a rich set of APIs and tools that handle common boilerplate, allowing developers to focus on building unique features. This document provides an overview of the library, its core modules, and how to use them effectively.

## Features

- **Declarative GUIs**: Build complex, reactive inventory menus with a React-style component system.
- **Command Framework**: Create powerful commands with subcommands, tab-completion, and argument parsing using annotations.
- **Reactive State Management**: Use observable values (`Reactive<T>`) that automatically update GUIs, scoreboards, and other components when the state changes.
- **Persistent State Engine**: Automatically save and load player or server data to YAML or JSON with a simple `@State` annotation.
- **Dependency Injection**: Manage services and dependencies with a lightweight, annotation-based DI container.
- **Fluent Event Handling**: Create event listeners with a clean, chainable API that supports filters and auto-cleanup.
- **And much more**: Cooldowns, message localization, async tasks, and more.

## Project Structure

The corrected project follows a standard Maven structure:

- `pom.xml`: The parent POM file for the project.
- `bslib-api/`: The main API module.
  - `pom.xml`: The module's POM file.
  - `src/main/java/`: Source code for the library.
  - `src/main/resources/`: Resources (not used in this project).

## Getting Started

To use BSLib in your project, you would typically add it as a dependency in your `pom.xml` and shade it into your plugin's JAR file.

```xml
<dependency>
    <groupId>io.github.fragmer2</groupId>
    <artifactId>bslib-api</artifactId>
    <version>1.0.0</version>
    <scope>compile</scope>
</dependency>
```

Then, in your main plugin class, you can initialize the library:

```java
import io.github.fragmer2.bslib.api.BSLib;

public class MyPlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        BSLib.init(this);
    }

    @Override
    public void onDisable() {
        BSLib.shutdown(this);
    }
}
```

