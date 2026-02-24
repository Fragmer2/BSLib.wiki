# BSLib Developer Documentation

## 1. General Project Description

**BSLib** is a framework for developing plugins on the [PaperMC](https://papermc.io/) platform (a fork of Bukkit/Spigot), aimed at radically simplifying and accelerating the plugin creation process. It provides a set of ready-to-use, reusable components and abstractions that solve common tasks, freeing developers from writing boilerplate code.

The key objective of the framework is to provide a structured, modern, and safe approach to development, similar to popular web frameworks. BSLib takes over the management of the plugin lifecycle, command handling, GUI creation, configuration management, state management, and much more.

### Key Features

- **Automatic Scanning and Dependency Injection (DI):** Annotations like `@AutoScan`, `@Service`, and `@Inject` allow for the automatic discovery, registration, and injection of services, commands, and event listeners without manual initialization.
- **Declarative Command System:** Create complex, nested commands using annotations (`@Command`, `@Subcommand`), with automatic argument parsing, permission checks, and cooldowns.
- **Reactive GUIs:** Build dynamic menus (`Menu`, `Button`) using reactive variables (`Reactive`) that automatically update the interface when data changes.
- **State Management:** A simple and powerful system for saving and loading data (`@State`, `States`), supporting asynchronous operations, dirty tracking, and auto-saving.
- **Simplified Scheduler API:** A convenient API (`Tasks`) for creating synchronous and asynchronous tasks with chainable calls.
- **Safety and Lifecycle:** `FrameworkPlugin` extends the standard `JavaPlugin`, ensuring correct handling of plugin enabling, disabling, and reloading, while automatically cleaning up resources.
- **Live Reloading:** The ability to reload configurations and even plugin logic without restarting the entire server (`/bslib reload <plugin>`).

## 2. Project Structure

The project has a multi-module Maven structure, consisting of two main modules: `bslib-api` and `bslib-paper`. This separation allows other plugins to depend only on the API without including the implementation for a specific platform (Paper).

```
BSLib/
├── docs/                  # Folder with existing documentation (in English)
├── pom.xml                 # Root Maven file that aggregates the modules
├── bslib-api/              # The framework's API module
│   ├── pom.xml             # Maven file for the API module
│   └── src/main/java/io/github/fragmer2/bslib/api/
│       ├── BSLib.java      # Central class for accessing the framework's API
│       ├── FrameworkPlugin.java # Base class for plugins using BSLib
│       ├── GuiManagerProvider.java # Provider for the GUI manager
│       ├── animation/      # Classes for creating GUI animations
│       ├── annotation/     # Custom framework annotations
│       ├── button/         # Classes for creating GUI buttons (Button, ButtonBuilder)
│       ├── command/        # API for creating commands (@Command, CommandRegistry)
│       ├── config/         # Utilities for working with configuration files (Config.java)
│       ├── cooldown/       # Cooldown system for actions
│       ├── debug/          # Tools for debugging and inspection
│       ├── di/             # Classes for dependency injection (@Inject, @Service)
│       ├── event/          # Utilities for working with events (Events, Bus)
│       ├── feature/        # (empty) Reserved for future use
│       ├── interaction/    # (empty) Reserved for future use
│       ├── item/           # Convenient builder for ItemStack (Item.java)
│       ├── lifecycle/      # Lifecycle annotations and classes (@OnEnable, @AutoScan)
│       ├── menu/           # API for creating menus (Menu, MenuView)
│       ├── message/        # Utilities for formatting and sending messages (Msg.java)
│       ├── messaging/      # Message bus for inter-plugin communication
│       ├── module/         # Module system for extending the framework
│       ├── placeholder/    # API for working with placeholders
│       ├── reactive/       # Classes for reactive programming (Reactive, ReactiveBinding)
│       ├── service/        # Global service registry (Services.java)
│       ├── session/        # Player session management (Sessions.java)
│       ├── state/          # API for state management and persistence (@State, States)
│       ├── task/           # Simplified API for the scheduler (Tasks.java)
│       └── thread/         # (empty) Reserved for future use
└── bslib-paper/            # Module with the implementation for PaperMC
    ├── pom.xml             # Maven file for the implementation module
    ├── src/main/java/io/github/fragmer2/bslib/paper/
    │   ├── BSLibPlugin.java  # Main plugin class that initializes all systems
    │   ├── command/        # CommandRegistry implementation for Paper
    │   ├── gui/            # GUI system implementation for Paper
    │   ├── module/         # Module manager implementation for Paper
    │   └── placeholder/    # PlaceholderRegistry implementation for Paper
    └── src/main/resources/
        └── plugin.yml      # Standard plugin description file for Paper/Bukkit
```

## 3. Imports

This section details all imported modules and libraries for each project file. Imports are grouped by their origin: internal (part of BSLib), external (Bukkit, Paper, Kyori Adventure), and standard (Java SE).

### Module: `bslib-api`

#### `io.github.fragmer2.bslib.api.BSLib.java`

| Import                                                     | Type      | Purpose                                                                    |
| ---------------------------------------------------------- | --------- | -------------------------------------------------------------------------- |
| `io.github.fragmer2.bslib.api.command.CommandRegistry`     | Internal  | API for command registration.                                              |
| `io.github.fragmer2.bslib.api.command.CommandRegistryFactory`| Internal  | Factory for creating `CommandRegistry` instances.                          |
| `io.github.fragmer2.bslib.api.di.ServiceContainer`         | Internal  | Container for dependency injection.                                        |
| `io.github.fragmer2.bslib.api.module.BSModule`             | Internal  | Base interface for framework modules.                                      |
| `io.github.fragmer2.bslib.api.module.ModuleManager`        | Internal  | Manager that controls the lifecycle of modules.                            |
| `io.github.fragmer2.bslib.api.module.ModuleRegistry`       | Internal  | Central registry of all available modules.                                 |
| `org.bukkit.plugin.Plugin`                                 | External  | Base plugin interface in the Bukkit API.                                   |

#### `io.github.fragmer2.bslib.api.FrameworkPlugin.java`

| Import                                                     | Type      | Purpose                                                                    |
| ---------------------------------------------------------- | --------- | -------------------------------------------------------------------------- |
| `io.github.fragmer2.bslib.api.command.CommandRegistry`     | Internal  | API for command registration.                                              |
| `io.github.fragmer2.bslib.api.config.Config`               | Internal  | API for working with configuration files.                                  |
| `io.github.fragmer2.bslib.api.di.Inject`                   | Internal  | Annotation to mark fields for dependency injection.                        |
| `io.github.fragmer2.bslib.api.di.Service`                  | Internal  | Annotation to mark service classes for auto-registration.                  |
| `io.github.fragmer2.bslib.api.di.ServiceContainer`         | Internal  | Container for dependency injection.                                        |
| `io.github.fragmer2.bslib.api.lifecycle.*`                 | Internal  | Lifecycle annotations and classes (`@OnEnable`, `@AutoScan`, etc.).        |
| `io.github.fragmer2.bslib.api.module.BSModule`             | Internal  | Base interface for framework modules.                                      |
| `io.github.fragmer2.bslib.api.reactive.ReactiveBinding`    | Internal  | API for binding reactive variables to GUI elements.                        |
| `org.bukkit.Bukkit`                                        | External  | Main Bukkit API class for server access.                                   |
| `org.bukkit.event.HandlerList`                             | External  | Manages the list of event handlers.                                        |
| `org.bukkit.event.Listener`                                | External  | Marker interface for classes containing event handlers.                    |
| `org.bukkit.plugin.java.JavaPlugin`                        | External  | Base class for Bukkit plugins.                                             |
| `java.lang.reflect.Method`                                 | Standard  | For reflective invocation of methods marked with lifecycle annotations.    |
| `java.util.ArrayList`, `java.util.List`                    | Standard  | For storing lists of managed objects, configurations, and listeners.       |

#### `io.github.fragmer2.bslib.api.GuiManagerProvider.java`

| Import                                                     | Type      | Purpose                                                                    |
| ---------------------------------------------------------- | --------- | -------------------------------------------------------------------------- |
| `io.github.fragmer2.bslib.api.menu.Menu`                   | Internal  | Base class for creating GUI menus.                                         |
| `org.bukkit.entity.Player`                                 | External  | Represents a player on the server.                                         |

#### `io.github.fragmer2.bslib.api.animation`

##### `Animation.java`

| Import                                                     | Type      | Purpose                                                                    |
| ---------------------------------------------------------- | --------- | -------------------------------------------------------------------------- |
| `io.github.fragmer2.bslib.api.item.Item`                   | Internal  | Builder for creating `ItemStack`.                                          |
| `java.util.ArrayList`, `java.util.Arrays`, `java.util.List`| Standard  | For storing the list of animation frames.                                  |

##### `Frame.java`

| Import                                                     | Type      | Purpose                                                                    |
| ---------------------------------------------------------- | --------- | -------------------------------------------------------------------------- |
| `io.github.fragmer2.bslib.api.item.Item`                   | Internal  | Builder for creating `ItemStack`.                                          |

#### `io.github.fragmer2.bslib.api.button`

##### `Button.java`

| Import                                                     | Type      | Purpose                                                                    |
| ---------------------------------------------------------- | --------- | -------------------------------------------------------------------------- |
| `io.github.fragmer2.bslib.api.item.Item`                   | Internal  | Builder for creating `ItemStack`.                                          |
| `io.github.fragmer2.bslib.api.menu.MenuView`               | Internal  | Represents the view of an open menu for a player.                          |
| `io.github.fragmer2.bslib.api.reactive.Reactive`           | Internal  | A wrapper for a value that tracks changes.                                 |
| `org.bukkit.inventory.ItemStack`                           | External  | Represents a stack of items in an inventory.                               |
| `java.util.function.Consumer`, `java.util.function.Function`| Standard  | Functional interfaces for click handlers and dynamic rendering.            |

##### `ButtonBuilder.java`

| Import                                                     | Type      | Purpose                                                                    |
| ---------------------------------------------------------- | --------- | -------------------------------------------------------------------------- |
| `io.github.fragmer2.bslib.api.item.Item`                   | Internal  | Builder for creating `ItemStack`.                                          |
| `org.bukkit.event.inventory.ClickType`                     | External  | Enum representing the type of click in an inventory.                       |
| `org.bukkit.inventory.ItemStack`                           | External  | Represents a stack of items in an inventory.                               |
| `java.util.function.Consumer`                              | Standard  | Functional interface for click handlers.                                   |

##### `ClickContext.java`

| Import                                                     | Type      | Purpose                                                                    |
| ---------------------------------------------------------- | --------- | -------------------------------------------------------------------------- |
| `io.github.fragmer2.bslib.api.menu.Menu`                   | Internal  | Base class for creating GUI menus.                                         |
| `org.bukkit.entity.Player`                                 | External  | Represents a player on the server.                                         |
| `org.bukkit.event.inventory.ClickType`                     | External  | Enum representing the type of click in an inventory.                       |
| `org.bukkit.event.inventory.InventoryClickEvent`           | External  | The event fired when a player clicks in an inventory.                      |

#### `io.github.fragmer2.bslib.api.command`

This package contains the API for creating commands. The classes mainly use annotations, so they have few direct imports beyond standard Java types and other internal BSLib annotations.

#### `io.github.fragmer2.bslib.api.config`

##### `Config.java`

| Import                                                     | Type      | Purpose                                                                    |
| ---------------------------------------------------------- | --------- | -------------------------------------------------------------------------- |
| `com.google.common.io.Files`                               | External  | Google Guava utility for file operations.                                  |
| `org.bukkit.configuration.file.FileConfiguration`          | External  | Bukkit's base class for file-based configurations.                         |
| `org.bukkit.configuration.file.YamlConfiguration`          | External  | Bukkit's implementation for YAML file configurations.                      |
| `org.bukkit.plugin.Plugin`                                 | External  | Base plugin interface in the Bukkit API.                                   |
| `java.io.File`, `java.io.IOException`                      | Standard  | For file system operations and handling I/O errors.                        |
| `java.util.List`, `java.util.Set`, `java.util.concurrent.*`| Standard  | For collections and managing the file watcher thread.                      |
| `java.util.function.Consumer`                              | Standard  | Functional interface for the auto-reload callback.                         |

#### `io.github.fragmer2.bslib.api.cooldown`

##### `Cooldowns.java`

| Import                                                     | Type      | Purpose                                                                    |
| ---------------------------------------------------------- | --------- | -------------------------------------------------------------------------- |
| `org.bukkit.entity.Player`                                 | External  | Represents a player on the server.                                         |
| `java.util.Map`, `java.util.UUID`, `java.util.concurrent.*`| Standard  | For storing cooldown data and managing thread-safe access.                 |

## 4. Classes and Functions

### Module: `bslib-api`

#### `io.github.fragmer2.bslib.api.BSLib.java`

**Responsibility:**
`BSLib` is the central static access point to the framework's core components. It acts as a facade, providing global access to the `ServiceContainer`, `CommandRegistry`, and `ModuleManager`.

**Key Methods (static):**

| Method | Parameters | Return Value | Description |
|---|---|---|---|
| `getPlugin()` | - | `Plugin` | Returns the instance of the plugin that initialized BSLib (`bslib-paper`). |
| `getContainer()` | - | `ServiceContainer` | Returns the dependency injection container. |
| `getCommandRegistry()` | - | `CommandRegistry` | Returns the command registration manager. |
| `getModuleManager()` | - | `ModuleManager` | Returns the module lifecycle manager. |
| `getModuleRegistry()` | - | `ModuleRegistry` | Returns the central registry of all available modules. |
| `initialize(...)` | `Plugin`, `CommandRegistryFactory`, `ModuleManager` | `void` | Initializes the framework. Called internally by `BSLibPlugin`. |

#### `io.github.fragmer2.bslib.api.FrameworkPlugin.java`

**Responsibility:**
`FrameworkPlugin` is the base class that all plugins using BSLib **must** extend instead of `JavaPlugin`. It hooks into the Bukkit lifecycle to manage BSLib's features like dependency injection, lifecycle annotations, and resource cleanup.

**Key Attributes:**

| Attribute | Type | Description |
|---|---|---|
| `serviceContainer` | `ServiceContainer` | The DI container specific to this plugin. |
| `commandRegistry` | `CommandRegistry` | The command manager specific to this plugin. |
| `managedListeners` | `List<Listener>` | A list of event listeners managed by the framework for automatic unregistration. |
| `managedConfigs` | `List<Config>` | A list of configuration files managed for automatic shutdown of file watchers. |

**Key Methods (protected, for overriding):**

| Method | Parameters | Return Value | Description |
|---|---|---|---|
| `enable()` | - | `void` | Called after BSLib is initialized. Put your plugin's startup logic here instead of `onEnable()`. |
| `disable()` | - | `void` | Called before BSLib shuts down. Put your plugin's cleanup logic here instead of `onDisable()`. |
| `reload()` | - | `void` | Called when the plugin is reloaded via `/bslib reload`. |

**Key Methods (public):**

| Method | Parameters | Return Value | Description |
|---|---|---|---|
| `config(String fileName)` | `String` | `Config` | Loads or creates a configuration file from the plugin's data folder. A managed instance is returned. |
| `getServiceContainer()` | - | `ServiceContainer` | Returns the plugin's specific DI container. |

**Example Usage:**
```java
@AutoScan // Enable automatic scanning for @Service, @Command, etc.
public class MyPlugin extends FrameworkPlugin {

    @Override
    protected void enable() {
        getLogger().info("MyPlugin has been enabled with BSLib!");
        // Register commands, listeners, etc. here if not using @AutoScan
    }

    @Override
    protected void disable() {
        getLogger().info("MyPlugin has been disabled.");
    }
}
```

#### `io.github.fragmer2.bslib.api.GuiManagerProvider.java`

**Responsibility:**
This class acts as a service locator for the `GuiManager`. Since the `GuiManager` implementation is in the `bslib-paper` module, the API module cannot access it directly. This provider holds the concrete implementation, allowing the API (e.g., `Menu.open()`) to call it without a direct dependency.

**Key Methods (static):**

| Method | Parameters | Return Value | Description |
|---|---|---|---|
| `get()` | - | `GuiManager` | Returns the singleton instance of the GUI manager. |
| `set(GuiManager manager)` | `GuiManager` | `void` | Sets the GUI manager instance. Called by `BSLibPlugin` on startup. |

### Package: `io.github.fragmer2.bslib.api.animation`

#### `Animation.java`

**Responsibility:**
Represents a sequence of frames (`Item`) to be displayed in a GUI, creating an animation effect.

**Key Methods:**

| Method | Parameters | Return Value | Description |
|---|---|---|---|
| `of(Frame... frames)` | `Frame...` | `Animation` | Static factory method to create an animation from a series of frames. |
| `getFrames()` | - | `List<Frame>` | Returns the list of frames in the animation. |

**Example Usage:**
```java
Animation loadingAnimation = Animation.of(
    Frame.of(Item.of(Material.CLOCK).name("Loading."), 20),   // 20 ticks duration
    Frame.of(Item.of(Material.CLOCK).name("Loading.."), 20),
    Frame.of(Item.of(Material.CLOCK).name("Loading..."), 20)
);

// In a menu
setButton(4, Button.animated(loadingAnimation));
```

#### `Frame.java`

**Responsibility:**
Represents a single frame in an animation, consisting of an `Item` and a duration in ticks.

**Key Methods:**

| Method | Parameters | Return Value | Description |
|---|---|---|---|
| `of(Item item, int ticks)` | `Item`, `int` | `Frame` | Static factory method to create a frame. |
| `getItem()` | - | `Item` | Returns the item to be displayed for this frame. |
| `getTicks()` | - | `int` | Returns the duration of this frame in server ticks. |

### Package: `io.github.fragmer2.bslib.api.button`

#### `Button.java`

**Responsibility:**
`Button` is a core class representing a clickable item in a `Menu`. It encapsulates the `ItemStack` to display and the actions to perform on click. It supports static, dynamic, and animated items.

**Key Methods (static factory):**

| Method | Parameters | Return Value | Description |
|---|---|---|---|
| `of(Item item)` | `Item` | `ButtonBuilder` | Creates a builder for a static button with a fixed item. |
| `of(ItemStack item)` | `ItemStack` | `ButtonBuilder` | Creates a builder for a static button from an existing `ItemStack`. |
| `dynamic(Function<MenuView, ItemStack> renderer)` | `Function<MenuView, ItemStack>` | `Button` | Creates a button whose item is dynamically rendered each time the menu is updated. |
| `animated(Animation animation)` | `Animation` | `Button` | Creates a button that plays an animation. |

**Key Methods (instance):**

| Method | Parameters | Return Value | Description |
|---|---|---|---|
| `click(Consumer<ClickContext> handler)` | `Consumer<ClickContext>` | `Button` | Sets the handler for any type of click. |
| `click(ClickType type, Consumer<ClickContext> handler)` | `ClickType`, `Consumer<ClickContext>` | `Button` | Sets the handler for a specific click type (e.g., `LEFT`, `RIGHT`). |
| `closeOnClick()` | - | `Button` | A shortcut to close the menu when the button is clicked. |
| `bind(Reactive<?>... reactives)` | `Reactive<?>...` | `Button` | Binds this button to one or more `Reactive` variables. The button will be re-rendered automatically when any of them change. |
| `render(MenuView view)` | `MenuView` | `ItemStack` | Renders the button's `ItemStack` for the given menu view. Called internally by the `GuiManager`. |

#### `ButtonBuilder.java`

**Responsibility:**
Provides a fluent API for constructing a `Button` instance.

**Key Methods:**

| Method | Parameters | Return Value | Description |
|---|---|---|---|
| `click(Consumer<ClickContext> handler)` | `Consumer<ClickContext>` | `ButtonBuilder` | Sets the general click handler. |
| `leftClick(Consumer<ClickContext> handler)` | `Consumer<ClickContext>` | `ButtonBuilder` | Sets the handler specifically for left clicks. |
| `rightClick(Consumer<ClickContext> handler)` | `Consumer<ClickContext>` | `ButtonBuilder` | Sets the handler specifically for right clicks. |
| `closeOnClick()` | - | `ButtonBuilder` | Configures the button to close the menu on click. |
| `build()` | - | `Button` | Constructs the final `Button` instance. |

#### `ClickContext.java`

**Responsibility:**
An immutable object that provides context about a click event within a menu. It is passed to all button click handlers.

**Key Methods:**

| Method | Parameters | Return Value | Description |
|---|---|---|---|
| `player()` | - | `Player` | Returns the player who clicked. |
| `menu()` | - | `Menu` | Returns the menu instance where the click occurred. |
| `clickType()` | - | `ClickType` | Returns the type of click (e.g., `LEFT`, `RIGHT`, `SHIFT_LEFT`). |
| `rawEvent()` | - | `InventoryClickEvent` | Returns the original Bukkit event. |
| `close()` | - | `void` | Closes the player's current inventory view. |
| `open(Menu newMenu)` | `Menu` | `void` | Opens a new menu for the player, adding to the navigation history. |
| `back()` | - | `void` | Navigates to the previous menu in the history, if available. |

## 5. Component Interaction

The BSLib architecture is built on a clear separation of responsibilities and loose coupling of components, which interact through central managers and APIs.

```mermaid
graph TD
    subgraph UserPlugin
        A[MyPlugin] -->|uses| B[MyCommands]
        A -->|uses| C[MyListener]
        A -->|uses| D[MyMenu]
    end

    subgraph BSLibCore
        E[BSLib] --> F[CommandRegistry]
        E --> G[ServiceContainer]
        E --> H[ModuleManager]
    end

    subgraph GUISystem
        D -- calls --> I[Menu open]
        I -- uses --> J[GuiManagerProvider]
        J -- holds --> K[GuiManager Paper]
        K -- creates --> L[MenuView]
        L -- contains --> M[Button]
        M -- triggers --> N[ClickContext]
    end

    subgraph CommandSystem
        B -- registered in --> F
        F -- managed by --> O[PaperCommandRegistry]
    end

    subgraph DILifecycle
        A -- scanned by --> G
        G -- injects into --> B
        G -- injects into --> C
        H -- manages --> P[BSModule]
    end

    A -- calls --> E
```

**Key Interaction Flows:**

1.  **Plugin Initialization:**
    -   The user's plugin `MyPlugin` extends `FrameworkPlugin`.
    -   On enable, `FrameworkPlugin` interacts with `BSLib.java` to get access to the `ServiceContainer` and `CommandRegistry`.
    -   If `@AutoScan` is used, the `ServiceContainer` scans the plugin's packages, finds classes with `@Service`, `@Command`, and `Listener` annotations, and registers them.

2.  **Opening a GUI:**
    -   The plugin's code (e.g., a command) creates an instance of `MyMenu extends Menu`.
    -   `myMenu.open(player)` is called.
    -   `Menu.open()` delegates the call to `GuiManagerProvider.get().openMenu(...)`.
    -   `GuiManagerProvider` returns the concrete `GuiManager` implementation from `bslib-paper`.
    -   The `GuiManager` creates an inventory, renders all `Button`s, and shows it to the player, creating a `MenuView` to track its state.

3.  **GUI Reactivity:**
    -   A `Button` is created with a binding to a `Reactive` variable (`.bind(myReactive)`).
    -   The `GuiManager` starts a background task that periodically checks if the bound `Reactive` variables have changed (`hasValueChanged()`).
    -   If a value has changed, the `GuiManager` calls the button's renderer (`dynamic(...)`) and updates the `ItemStack` in the player's inventory.

4.  **Command Execution:**
    -   A player enters a command.
    -   Paper/Bukkit passes control to the `PaperCommandRegistry`, registered by the `bslib-paper` plugin.
    -   `PaperCommandRegistry` finds the appropriate method annotated with `@Command` or `@Subcommand` in the `MyCommands` class.
    -   The framework parses arguments, checks permissions (`@Permission`), cooldowns (`@Cooldown`), and invokes the method, passing it the prepared parameters.

## 6. Typical Usage Scenarios

### Scenario 1: Creating a Simple Command

**Task:** Create a `/heal [player]` command that restores health and saturation.

```java
// File: com.myplugin.command.HealCommand.java

@Command(name = "heal", permission = "myplugin.heal", description = "Restore health and saturation")
public class HealCommand {

    @Subcommand
    public void healSelf(Player sender) {
        sender.setHealth(sender.getAttribute(Attribute.GENERIC_MAX_HEALTH).getValue());
        sender.setFoodLevel(20);
        Msg.send(sender, "&aYou have been healed!");
    }

    @Subcommand(permission = "myplugin.heal.others")
    public void healOther(CommandSender sender, @Arg(name = "player") Player target) {
        target.setHealth(target.getAttribute(Attribute.GENERIC_MAX_HEALTH).getValue());
        target.setFoodLevel(20);
        Msg.send(target, "&aYou have been healed by an administrator!");
        Msg.send(sender, "&aYou healed player &e" + target.getName());
    }
}

// File: com.myplugin.MyPlugin.java
@AutoScan
public class MyPlugin extends FrameworkPlugin {
    // BSLib will automatically find and register HealCommand
}
```

### Scenario 2: Creating a Simple Menu

**Task:** Create a menu with two buttons: one gives a diamond, the other closes the menu.

```java
// File: com.myplugin.gui.SimpleMenu.java

public class SimpleMenu extends Menu {

    public SimpleMenu() {
        super("Simple Menu", 1); // Title and 1 row
    }

    @Override
    protected void setup() {
        // Button to give a diamond
        setButton(3, Button.of(Item.of(Material.DIAMOND).name("§bGet Diamond"))
            .click(ctx -> {
                ctx.player().getInventory().addItem(new ItemStack(Material.DIAMOND));
                Msg.send(ctx.player(), "&bYou received a diamond!");
                ctx.close(); // Close the menu after click
            }));

        // Button to close
        setButton(5, Button.of(Item.of(Material.BARRIER).name("§cClose"))
            .closeOnClick());
    }
}

// Somewhere in a command or event handler:
new SimpleMenu().open(player);
```

### Scenario 3: Working with Configuration

**Task:** Read a welcome message from `config.yml`.

```yaml
# File: resources/config.yml
welcome-message: "&eWelcome to our server, {player_name}!"
```

```java
// File: com.myplugin.MyPlugin.java

@AutoScan
public class MyPlugin extends FrameworkPlugin {

    private Config mainConfig;

    @Override
    protected void enable() {
        // Load the config. It will be automatically created from resources if it doesn't exist.
        this.mainConfig = config("config.yml");
    }

    public Config getMainConfig() {
        return mainConfig;
    }
}

// File: com.myplugin.listeners.PlayerJoinListener.java

@Service // Mark as a service for auto-registration and dependency injection
public class PlayerJoinListener implements Listener {

    @Inject
    private MyPlugin plugin;

    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        Player player = event.getPlayer();
        String welcomeMessage = plugin.getMainConfig().node("welcome-message").asString();
        
        // Apply placeholders (if PlaceholderAPI is installed)
        welcomeMessage = Placeholders.apply(player, welcomeMessage);

        Msg.send(player, welcomeMessage);
    }
}
```

## 7. Important Notes

-   **Dependencies:** BSLib requires a **PaperMC**-based server, as it uses Paper-specific APIs. Regular Spigot or Bukkit is not supported.
-   **Licensing:** The code is distributed under the **MIT License**, which grants broad freedom to use, modify, and distribute it, including in commercial projects, provided the original license text is retained.
-   **Initialization:** It is crucial that your plugin extends `FrameworkPlugin`, not `JavaPlugin`. Otherwise, the magic of BSLib (DI, lifecycle, reloading) will not work.
-   **Thread Safety:** Most BSLib APIs (e.g., `Tasks`, `Cooldowns`, `Reactive`) are designed to be thread-safe. However, when interacting with the Bukkit API directly (e.g., modifying the world or entities), you should always ensure the code is executed on the main server thread (use `Tasks.sync()`).

## 8. Frequently Asked Questions (FAQ)

**Q: Can I use BSLib with a plugin that is already written using the standard `JavaPlugin`?**

A: Yes, but it will require refactoring. You will need to change your plugin's main class to extend `FrameworkPlugin` and move your logic from `onEnable`/`onDisable` to `enable()`/`disable()`. After that, you can gradually introduce BSLib components.

**Q: What if I need a dependency that is not in the BSLib DI container (e.g., from another plugin)?**

A: You can get it the standard Bukkit way (`Bukkit.getServicesManager().getRegistration(...)`) and register it in the BSLib container manually:
`BSLib.getContainer().register(MyExternalApi.class, apiInstance);`
After that, you will be able to inject it using `@Inject`.

**Q: How does BSLib handle server reloads (`/reload`)?**

A: `FrameworkPlugin` correctly handles a standard reload by calling `disable()` and then `enable()`. However, the standard `/reload` in Bukkit/Paper often leads to memory leaks and is not recommended. BSLib offers a safer alternative—a live reload of a specific plugin via `/bslib reload <plugin>`, which works much more reliably.

**Q: What is the difference between `Menu`, `ReactiveMenu`, and `LayoutMenu`?**

A: 
- `Menu` is the base class for static or simple dynamic menus where you manually place buttons in slots.
- `ReactiveMenu` extends `Menu` and adds automatic updating of the entire menu when a bound `Reactive` variable changes. This is useful when the whole menu depends on a single state (e.g., a page in a list).
- `LayoutMenu` is the most advanced option, allowing you to define an inventory layout using characters and automatically populate it with buttons. It is ideal for complex interfaces like shops or auction houses.


---

### Package: `io.github.fragmer2.bslib.api.config`

#### `Config.java`

**Responsibility:**
`Config` is a convenient wrapper around Bukkit's standard `YamlConfiguration`. It provides a clean, dot-notation API for reading and writing values, and supports automatic reloading of the file when it changes on disk.

**Key Methods (static, factory):**

| Method | Description | Return Value |
|---|---|---|
| `of(Plugin plugin, String fileName)` | Loads or creates a configuration file in the plugin's folder. If the file exists in the plugin's resources, it will be copied. | `Config` |
| `fromFile(Plugin plugin, File file)` | Loads a configuration from an arbitrary path, not necessarily in the plugin's folder. | `Config` |

**Key Methods (instance):**

| Method | Description | Return Value |
|---|---|---|
| `node(String path)` | Returns a `Node` object to access the value at a dot-notation path (e.g., `"boss.hp"`). | `Config.Node` |
| `load()` | Reloads the configuration from disk. | `void` |
| `reload()` | Reloads the configuration and calls the registered callback. | `void` |
| `save()` | Saves the current state of the configuration to disk. | `void` |
| `autoReload(Consumer<Config> callback)` | Enables file change tracking and automatic reloading. | `Config` |
| `has(String path)` | Checks if a key exists at the specified path. | `boolean` |
| `keys()` / `keys(String path)` | Returns a set of top-level keys or keys at the specified path. | `Set<String>` |
| `raw()` | Returns the "raw" `FileConfiguration` for advanced use. | `FileConfiguration` |
| `shutdown()` | Stops the file watcher thread. Should be called when the plugin is disabled. | `void` |

**Nested Class `Config.Node`:**

`Node` is an object representing a specific path in the configuration. It provides typed methods for getting and setting values.

| Method | Description | Return Value |
|---|---|---|
| `asString(String def)` | Returns the string at the path or `def` if the path does not exist. | `String` |
| `asInt(int def)` | Returns the integer or `def`. | `int` |
| `asDouble(double def)` | Returns the double or `def`. | `double` |
| `asBool(boolean def)` | Returns the boolean value or `def`. | `boolean` |
| `asLong(long def)` | Returns the long integer or `def`. | `long` |
| `asStringList()` | Returns a list of strings. | `List<String>` |
| `set(Object value)` | Sets the value at the path. Requires calling `config.save()` to persist. | `void` |
| `child(String sub)` | Returns a child `Node` (e.g., `node("boss").child("hp")` is equivalent to `node("boss.hp")`). | `Config.Node` |
| `exists()` | Checks if a value exists at the path. | `boolean` |

**Example Usage:**
```java
Config config = Config.of(plugin, "settings.yml");

// Read with default values
int maxPlayers = config.node("arena.max-players").asInt(10);
String arenaName = config.node("arena.name").asString("Arena");
List<String> worlds = config.node("enabled-worlds").asStringList();

// Write and save
config.node("arena.max-players").set(20);
config.save();

// Auto-reload
config.autoReload(cfg -> {
    getLogger().info("Config reloaded! New name: " + cfg.node("arena.name").asString());
});
```

> **Important:** The `autoReload()` method starts a background thread (`BSLib-ConfigWatcher-...`). Remember to call `config.shutdown()` when your plugin is disabled to correctly stop this thread.

---

### Package: `io.github.fragmer2.bslib.api.cooldown`

#### `Cooldowns.java`

**Responsibility:**
`Cooldowns` is a static utility class for managing time-based restrictions (cooldowns) on actions. It supports both player-specific and global cooldowns, as well as permission checks to bypass cooldowns.

**Key Methods (static):**

| Method | Description | Return Value |
|---|---|---|
| `of(Player player)` | Creates a cooldown builder tied to a specific player. | `CooldownBuilder` |
| `global()` | Creates a builder for a global cooldown (not tied to a player). | `CooldownBuilder` |
| `isOnCooldown(Player player, String key)` | Quick check: is the player on cooldown for the given key? | `boolean` |
| `clear()` | Clears all cooldowns in the system. Called when the plugin is disabled. | `void` |

**Nested Class `CooldownBuilder`:**

A cooldown builder using the fluent API pattern.

| Method | Description | Return Value |
|---|---|---|
| `key(String key)` | Sets the cooldown key (e.g., `"shop.buy"`). Required. | `CooldownBuilder` |
| `seconds(int seconds)` | Sets the duration in seconds. | `CooldownBuilder` |
| `minutes(int minutes)` | Sets the duration in minutes. | `CooldownBuilder` |
| `duration(long amount, TimeUnit unit)` | Sets the duration with an explicit time unit. | `CooldownBuilder` |
| `bypass(String permission)` | Sets a permission that, if present, ignores the cooldown. | `CooldownBuilder` |
| `check()` | Checks if the player is not on cooldown. If not, it applies the cooldown and returns `true`. If on cooldown, it returns `false`. | `boolean` |
| `remaining()` | Returns the remaining cooldown time in seconds. | `long` |
| `remaining(TimeUnit unit)` | Returns the remaining time in the specified unit. | `long` |
| `set(long amount, TimeUnit unit)` | Manually sets a cooldown. | `void` |
| `clear()` | Manually resets a cooldown. | `void` |

**Example Usage:**
```java
// In a /heal command handler
if (Cooldowns.of(player).key("heal").seconds(30).bypass("myplugin.heal.bypass").check()) {
    // No cooldown, perform the action
    player.setHealth(20);
    Msg.send(player, "&aYou have been healed! Next heal in 30 seconds.");
} else {
    long remaining = Cooldowns.of(player).key("heal").remaining();
    Msg.send(player, "&cWait " + remaining + " more seconds.");
}
```

---

### Package: `io.github.fragmer2.bslib.api.event`

#### `Events.java`

**Responsibility:**
`Events` is a static utility class providing a fluent API for registering Bukkit event listeners. It solves the problem of manually managing listener lifecycles by offering automatic unsubscription when conditions are met (call count expires, player quits).

**Key Methods (static):**

| Method | Description | Return Value |
|---|---|---|
| `listen(Class<T> eventType, Consumer<T> handler)` | Starts building a listener for an event of type `T`. | `ListenerBuilder<T>` |
| `unregisterAll(Plugin plugin)` | Unregisters all managed listeners belonging to the given plugin. | `void` |
| `clear()` | Unregisters all managed listeners. | `void` |

**Nested Class `ListenerBuilder<T>`:**

| Method | Description | Return Value |
|---|---|---|
| `priority(EventPriority priority)` | Sets the event processing priority. | `ListenerBuilder<T>` |
| `ignoreCancelled()` | Skips already cancelled events. | `ListenerBuilder<T>` |
| `filter(Predicate<T> filter)` | Adds a filter: the handler is only called if the predicate returns `true`. | `ListenerBuilder<T>` |
| `forPlayer(Player player)` | Restricts the listener to a single player. Automatically unregisters when the player quits. | `ListenerBuilder<T>` |
| `expireAfter(int times)` | Automatically unregisters after N calls. | `ListenerBuilder<T>` |
| `register(Plugin plugin)` | Registers the listener. | `ManagedListener<T>` |

**Example Usage:**
```java
// A listener that fires only once for a specific player
Events.listen(PlayerInteractEvent.class, e -> {
    e.getPlayer().sendMessage("You clicked a block!");
})
.forPlayer(player)
.expireAfter(1)
.register(plugin);

// A listener with a filter
Events.listen(PlayerMoveEvent.class, e -> handleArenaMove(e))
    .filter(e -> e.getPlayer().getWorld().getName().equals("arena"))
    .register(plugin);
```

#### `Bus.java`

**Responsibility:**
`Bus` is a simple Event Bus for internal communication between plugin components. Unlike the Bukkit event system, it does not require registration with the `PluginManager` and operates synchronously. It allows publishing and subscribing to custom events (POJO classes).

**Key Methods (static):**

| Method | Description | Return Value |
|---|---|---|
| `subscribe(Class<T> type, Consumer<T> handler)` | Subscribes to events of type `T`. | `Subscription` |
| `publish(T event)` | Publishes an event to all subscribers of that type. | `void` |
| `clear()` | Removes all subscriptions. | `void` |

---

### Package: `io.github.fragmer2.bslib.api.task`

#### `Tasks.java`

**Responsibility:**
`Tasks` is a static utility class that provides a clean and convenient API for working with the Bukkit scheduler. It abstracts the low-level `BukkitScheduler`, offering a fluent interface and automatic task tracking.

**Key Methods (static):**

| Method | Description | Return Value |
|---|---|---|
| `init(Plugin plugin)` | Initializes the task system. Called automatically by `BSLibPlugin`. | `void` |
| `sync()` | Creates a builder for a synchronous task (runs on the main thread). | `TaskBuilder` |
| `async()` | Creates a builder for an asynchronous task (runs in a separate thread). | `TaskBuilder` |
| `timer(long intervalTicks)` | Creates a builder for a repeating synchronous task with the specified interval. | `TaskBuilder` |
| `compute(Supplier<T> supplier)` | Creates an asynchronous computation chain (`AsyncChain`). | `AsyncChain<T>` |
| `trackedTaskCount()` | Returns the number of active tracked tasks. | `int` |

**Nested Class `TaskBuilder`:**

| Method | Description | Return Value |
|---|---|---|
| `delay(long ticks)` | Sets the delay before the first execution in ticks. | `TaskBuilder` |
| `repeat(long ticks)` | Sets the repetition interval in ticks. | `TaskBuilder` |
| `runTracked(Runnable runnable)` | Runs the task and returns a `FrameworkTask` to manage it. | `FrameworkTask` |
| `run(Runnable runnable)` | Runs the task, returning a `BukkitTask` (for backward compatibility). | `BukkitTask` |

**Example Usage:**
```java
// One-time synchronous task with a 5-second delay (100 ticks)
Tasks.sync().delay(100).runTracked(() -> {
    player.sendMessage("5 seconds have passed!");
});

// Repeating asynchronous task every 30 seconds
FrameworkTask task = Tasks.async().repeat(600).runTracked(() -> {
    // Perform heavy computations in the background
    saveDataToDatabase();
});

// Cancel the task
task.cancel();

// Asynchronous computation with the result returned to the main thread
Tasks.compute(() -> fetchDataFromDatabase())
    .thenSync(data -> player.sendMessage("Data: " + data))
    .run();
```

---

### Package: `io.github.fragmer2.bslib.api.module`

This package contains the module system for extending BSLib's functionality.

#### `BSModule.java` (interface)

**Responsibility:**
Base interface that every BSLib module must implement. It defines the contract for managing the module's lifecycle.

| Method | Description | Return Value |
|---|---|---|
| `getId()` | Unique ID of the module (e.g., `"bslib-gui"`). | `String` |
| `getName()` | Display name of the module. Defaults to `getId()`. | `String` |
| `getVersion()` | Version of the module. Defaults to `"1.0.0"`. | `String` |
| `getDependencies()` | Array of IDs of modules this module depends on. | `String[]` |
| `onEnable(ModuleContext context)` | Called when the module is enabled. Services, listeners, and commands are registered here. | `void` |
| `onDisable()` | Called when the module is disabled. Resources are released here. | `void` |

#### `AbstractModule.java`

**Responsibility:**
A convenient abstract class that implements `BSModule` and provides basic functionality for subclasses (access to `Plugin`, `Logger`, `ServiceContainer`).

#### `ModuleManager.java`

**Responsibility:**
Manages the lifecycle of all registered modules. It ensures dependency resolution and the correct order of enabling/disabling using topological sorting.

| Method | Description | Return Value |
|---|---|---|
| `register(BSModule module)` | Registers a module. | `void` |
| `registerFromRegistry()` | Registers all modules from the `ModuleRegistry`. | `void` |
| `enable(String moduleId)` | Enables a module, enabling its dependencies first. | `boolean` |
| `enableAll()` | Enables all registered modules in the correct order. | `void` |
| `disable(String moduleId)` | Disables a module. | `void` |
| `disableAll()` | Disables all modules in the reverse order of enabling. | `void` |
| `isEnabled(String moduleId)` | Checks if a module is enabled. | `boolean` |

#### `ModuleRegistry.java`

**Responsibility:**
Central registry of all available BSLib modules. It is the single place where a new module needs to be added to be automatically picked up by the `ModuleManager`.

---

### Package: `io.github.fragmer2.bslib.api.reactive`

This package implements the reactive programming concept for BSLib.

#### `Reactive.java`

**Responsibility:**
`Reactive<T>` is a wrapper around a value of type `T` that tracks changes. When the value changes, all subscribers are notified. This is a key component for creating "live" GUIs that update automatically when data changes.

| Method | Description | Return Value |
|---|---|---|
| `of(T value)` | Static factory method to create a reactive variable. | `Reactive<T>` |
| `get()` | Returns the current value. | `T` |
| `set(T value)` | Sets a new value and notifies subscribers. | `void` |
| `update(UnaryOperator<T> updater)` | Updates the value using a function. | `void` |
| `subscribe(Consumer<T> listener)` | Subscribes to value changes. | `Subscription` |
| `version()` | Returns the version counter (incremented on each `set()`). Used for tracking changes in the GUI. | `long` |

**Example Usage:**
```java
Reactive<Integer> coins = Reactive.of(0);

// Subscribe to changes
coins.subscribe(newValue -> {
    player.sendMessage("Your coins: " + newValue);
});

// Change the value (notifies subscribers)
coins.set(100);
coins.update(v -> v + 50); // Now 150

// Bind to a button in a menu (the button will update automatically)
setButton(4, Button.dynamic(view ->
    Item.of(Material.GOLD_INGOT).name("§e" + coins.get() + " coins").build()
).bind(coins));
```

#### `ReactiveBinding.java`

**Responsibility:**
`ReactiveBinding` is a system class that manages the bindings of `Reactive` variables to open GUI menus. It runs a background task that periodically checks all active bindings and updates the menus when values change.

| Method | Description | Return Value |
|---|---|---|
| `activePlayerCount()` | Number of players with active reactive bindings. | `int` |
| `activeBindingCount()` | Total number of active bindings. | `int` |
| `clear()` | Clears all bindings. | `void` |

---

### Package: `io.github.fragmer2.bslib.api.state`

#### `State.java` (annotation)

**Responsibility:**
The `@State` annotation is used to mark fields in data classes (POJOs) that should be serialized and persisted. It tells the `States` system which fields to include in the save/load process.

#### `StateManager.java`

**Responsibility:**
`StateManager` manages the loading, saving, and caching of state objects. It supports multiple backends for data storage (file system, database) and provides asynchronous operations.

| Method | Description | Return Value |
|---|---|---|
| `load(UUID id, Class<T> type)` | Loads a state object for the specified UUID. | `CompletableFuture<T>` |
| `save(UUID id, Object state)` | Saves a state object. | `CompletableFuture<Void>` |
| `get(UUID id, Class<T> type)` | Returns the cached state object or `null`. | `T` |
| `getOrCreate(UUID id, Class<T> type)` | Returns the cached object or creates a new one. | `T` |

---

### Package: `io.github.fragmer2.bslib.api.placeholder`

#### `Placeholders.java`

**Responsibility:**
`Placeholders` is a static facade for the placeholder system. It supports a built-in registry (format `{key}`) and can integrate with external systems like PlaceholderAPI.

| Method | Description | Return Value |
|---|---|---|
| `register(String key, Function<Player, String> replacer)` | Registers a player-dependent placeholder. | `void` |
| `register(String key, Supplier<String> supplier)` | Registers a static placeholder (no player). | `void` |
| `asPlaceholder(String key, Reactive<T> reactive)` | Binds a `Reactive` variable as a placeholder. | `void` |
| `apply(Player player, String text)` | Replaces all placeholders in the text for a specific player. | `String` |
| `apply(String text)` | Replaces static placeholders in the text. | `String` |

---

### Package: `io.github.fragmer2.bslib.api.di`

#### `ServiceContainer.java`

**Responsibility:**
`ServiceContainer` is a simple DI (Dependency Injection) container. It stores service instances and can inject them into fields of objects marked with the `@Inject` annotation.

| Method | Description | Return Value |
|---|---|---|
| `register(Class<T> type, T instance)` | Registers a service instance by its type. | `void` |
| `get(Class<T> type)` | Returns the registered instance or `null`. | `T` |
| `inject(Object target)` | Injects dependencies into the fields of an object marked with `@Inject`. | `void` |
| `clear()` | Clears all registered services. | `void` |

---

### Package: `io.github.fragmer2.bslib.api.service`

#### `Services.java`

**Responsibility:**
`Services` is a global service registry accessible from anywhere. Unlike `ServiceContainer` (which is a DI container for a specific plugin), `Services` is intended for publishing and retrieving services between different plugins.

| Method | Description | Return Value |
|---|---|---|
| `register(Class<T> type, T instance)` | Publishes a service in the global registry. | `void` |
| `get(Class<T> type)` | Retrieves a service from the registry. | `T` |
| `registeredCount()` | Number of registered services. | `int` |
| `clear()` | Clears the registry. | `void` |

---

### Package: `io.github.fragmer2.bslib.api.session`

#### `Sessions.java`

**Responsibility:**
`Sessions` is a system for storing temporary data tied to a player's session (from login to logout). The data is automatically deleted when the player logs out. It is ideal for storing UI state, temporary flags, etc.

| Method | Description | Return Value |
|---|---|---|
| `init(Plugin plugin)` | Initializes the session system. | `void` |
| `of(Player player)` | Returns the session for the player. | `PlayerSession` |
| `clear()` | Clears all sessions. | `void` |

---

### Package: `io.github.fragmer2.bslib.api.item`

#### `Item.java`

**Responsibility:**
`Item` is a builder for creating `ItemStack`s. It provides a fluent API for setting all item properties: name, lore, enchantments, flags, metadata, etc.

| Method | Description | Return Value |
|---|---|---|
| `of(Material material)` | Creates a builder for an item of the specified material. | `Item` |
| `name(String name)` | Sets the display name of the item. Supports `&` color codes. | `Item` |
| `lore(String... lines)` | Sets the item's description. | `Item` |
| `amount(int amount)` | Sets the number of items in the stack. | `Item` |
| `enchant(Enchantment enchant, int level)` | Adds an enchantment. | `Item` |
| `flag(ItemFlag... flags)` | Adds item flags (e.g., `HIDE_ENCHANTS`). | `Item` |
| `glow()` | Adds a visual glow effect (enchantment + hide flag). | `Item` |
| `skullOwner(Player player)` | Sets the texture of a player's skull. | `Item` |
| `build()` | Builds and returns the final `ItemStack`. | `ItemStack` |

**Example Usage:**
```java
ItemStack sword = Item.of(Material.DIAMOND_SWORD)
    .name("&b&lSword of Destiny")
    .lore("&7A legendary weapon", "&e+50 damage")
    .enchant(Enchantment.DAMAGE_ALL, 5)
    .flag(ItemFlag.HIDE_ENCHANTS)
    .glow()
    .build();
```

---

### Module: `bslib-paper`

#### `BSLibPlugin.java`

**Responsibility:**
`BSLibPlugin` is the main class of the `bslib-paper` plugin, which extends `JavaPlugin`. It is the entry point for the entire BSLib system on the server side and is responsible for initializing all framework components in a strictly defined order.

**Initialization Order in `onEnable()`:**

1. A `ServiceContainer` is created and passed to `BSLib`.
2. `Tasks` (task scheduler) is initialized.
3. `Async` (asynchronous operation safety) is initialized.
4. `GuiManager` (GUI system) is created and registered.
5. `PaperPlaceholderRegistry` is created and set.
6. `BSLib.initialize()` is called (initialization of the command framework and module manager).
7. `Sessions` (player session management) is initialized.
8. `Interact` (API for interactions) is initialized.
9. Key services are registered in the DI container.
10. `PaperModuleManager` (internal Paper modules) is created and started.

**The `/bslib` Command:**

The plugin registers a built-in `/bslib` command for server administrators.

| Subcommand | Permission | Description |
|---|---|---|
| `/bslib debug` | `bslib.debug` | Displays a system report: memory, TPS, number of plugins. |
| `/bslib doctor` | `bslib.debug` | Runs a deep diagnostic of the framework. |
| `/bslib inspect <gui\|reactive\|services>` | `bslib.debug` | Targeted diagnostics of a specific subsystem. |
| `/bslib dev` | `bslib.dev` | Toggles GUI inspector mode for the player. |
| `/bslib reload <plugin>` | `bslib.reload` | Performs a "soft" reload of a plugin. |
| `/bslib reload hard <plugin>` | `bslib.reload` | Performs a full reload of a plugin with re-initialization. |
| `/bslib plugins` | `bslib.debug` | Lists all plugins using `FrameworkPlugin`. |
| `/bslib modules` | `bslib.debug` | Lists all active BSLib Paper modules. |

---

### Package: `io.github.fragmer2.bslib.paper.command`

#### `PaperCommandRegistry.java`

**Responsibility:**
Concrete implementation of `CommandRegistry` for the Paper platform. It uses reflection to scan classes with `@Command` and `@Subcommand` annotations and then registers them in Bukkit's `CommandMap`. It handles argument parsing, permission checks, cooldowns, and tab completion.

---

### Package: `io.github.fragmer2.bslib.paper.gui`

#### `GuiManager.java` (implementation)

**Responsibility:**
Concrete implementation of the GUI manager for Paper. It manages the opening and closing of menus, handles inventory events (`InventoryClickEvent`, `InventoryCloseEvent`), runs a task to update reactive buttons and animations, and manages the navigation history for each player.
