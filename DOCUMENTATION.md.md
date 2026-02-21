# BSLib: Comprehensive Documentation

## Introduction

BSLib is a powerful and comprehensive framework designed to streamline the development of plugins for Minecraft Paper servers. It introduces modern reactive programming paradigms, dependency injection, and a robust set of utilities to simplify common plugin development tasks, reduce boilerplate code, and enhance maintainability.

### Core Philosophy

BSLib is built around the concept of **state-driven development** and **modularity**. By leveraging reactive values, developers can create dynamic and responsive in-game elements that automatically update when underlying data changes. The framework promotes a clean, organized codebase through its dependency injection system and automatic component scanning.

### Key Features

*   **Reactive Programming**: `Reactive`, `ReactiveList`, and `ReactiveMap` for dynamic data management.
*   **Dependency Injection**: `@Inject` and `@AutoScan` for automatic service management and component discovery.
*   **Asynchronous Task Management**: `AsyncChain` and `Tasks` for safe and efficient multi-threading.
*   **State Persistence**: `StateManager` and `StateSerializer` for easy saving and loading of plugin data.
*   **Declarative GUI System**: `ReactiveMenu` and `LayoutMenu` for creating dynamic and interactive inventories.
*   **Command System**: Annotation-driven command registration with argument parsing, cooldowns, and permissions.
*   **Placeholder API Integration**: Seamless integration with Paper's Placeholder API.
*   **Live Reload**: Support for reloading configurations and services without a full server restart.

## 1. Getting Started

To integrate BSLib into your project, you need to declare a dependency on the `BSLib-paper` plugin in your `plugin.yml` file and add the BSLib library dependency to your build configuration. Replace `LATEST_SNAPSHOT_TAG` with the actual latest commit hash or release tag from the BSLib GitHub repository.

### 1.1. Plugin Dependency (plugin.yml)

For your plugin to correctly utilize BSLib-paper, you **must** declare it as a dependency in your `plugin.yml` file. This ensures that BSLib-paper is loaded before your plugin and its services are available.

```yaml
name: YourPluginName
version: 1.0.0
main: com.yourplugin.YourPluginMainClass
author: YourName
depend: [BSLib] # This is crucial for BSLib to load correctly
```

Alternatively, if your plugin can function with reduced features when BSLib is not present, you can use `softdepend` instead of `depend`.

```yaml
name: YourPluginName
version: 1.0.0
main: com.yourplugin.YourPluginMainClass
author: YourName
softdepend: [BSLib]
```

### 1.2. Library Dependency (Build System)

#### Gradle (Groovy DSL)

**Step 1. Add the JitPack repository to your `settings.gradle`:**

```groovy
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        mavenCentral()
        maven { url 'https://jitpack.io' }
    }
}
```

**Step 2. Add the dependency to your `build.gradle`:**

```groovy
dependencies {
    implementation 'com.github.Fragmer2:BSLib:LATEST_SNAPSHOT_TAG'
}
```

#### Gradle (Kotlin DSL)

**Step 1. Add the JitPack repository to your `settings.gradle.kts`:**

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}
```

**Step 2. Add the dependency to your `build.gradle.kts`:**

```kotlin
dependencies {
    implementation("com.github.Fragmer2:BSLib:LATEST_SNAPSHOT_TAG")
}
```

#### Maven

**Step 1. Add the JitPack repository to your `pom.xml`:**

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

**Step 2. Add the dependency to your `pom.xml`:**

```xml
<dependency>
    <groupId>com.github.Fragmer2</groupId>
    <artifactId>BSLib</artifactId>
    <version>LATEST_SNAPSHOT_TAG</version>
</dependency>
```

#### SBT

**Step 1. Add the JitPack resolver to your `build.sbt`:**

```scala
resolvers += "jitpack" at "https://jitpack.io"
```

**Step 2. Add the dependency to your `build.sbt`:**

```scala
libraryDependencies += "com.github.Fragmer2" % "BSLib" % "LATEST_SNAPSHOT_TAG"
```

#### Leiningen

**Step 1. Add the JitPack repository to your `project.clj`:**

```clojure
:repositories [["jitpack" "https://jitpack.io"]]
```

**Step 2. Add the dependency to your `project.clj`:**

```clojure
:dependencies ["com.github.Fragmer2/BSLib" "LATEST_SNAPSHOT_TAG"]
```

## 2. Compatibility

This section outlines the supported Java versions, Minecraft versions, and server cores for the BSLib framework. Adhering to these specifications is crucial for the stable and correct operation of your BSLib-powered plugins.

### 2.1. Java Version

BSLib leverages modern Java language features and APIs, requiring a recent Java Development Kit (JDK) for compilation and execution.

*   **Minimum Required:** Java 17
*   **Recommended:** Java 21 (or the latest LTS version)

Using older Java versions may result in compilation errors or runtime issues due to missing language features or API changes.

### 2.2. Minecraft Version

BSLib is specifically designed for modern Minecraft server environments that utilize the Adventure API for text components and other advanced features.

*   **Minimum Required:** Minecraft 1.20.x (e.g., 1.20.1, 1.20.4)
*   **Recommended:** Minecraft 1.21.x

While BSLib might function on some earlier versions of Minecraft that support Adventure API, it is primarily developed and tested against the latest stable releases to ensure full compatibility with new features and optimizations.

### 2.3. Server Cores

BSLib is built upon the PaperMC API, which extends the functionality of Spigot and Bukkit. Therefore, it is optimized for and highly recommended to be used with PaperMC-based servers.

*   **Primary Supported:** PaperMC (and its forks like Purpur, Pufferfish, etc.)
*   **Potentially Compatible:** Spigot, Bukkit (though full functionality, especially Paper-specific optimizations and APIs, may not be available or guaranteed).

**Note:** The `bslib-paper` module explicitly uses PaperMC-specific APIs (e.g., `com.destroystokyo.paper.profile.PlayerProfile`). While the core `bslib-api` module is more generic, the full BSLib experience, including GUI and command features, relies heavily on PaperMC. Using Spigot or Bukkit directly may lead to missing features or runtime errors if PaperMC-specific functionalities are invoked.

## 3. Core API Modules

### 3.1. FrameworkPlugin and Lifecycle

Every BSLib-powered plugin should extend `io.github.fragmer2.bslib.api.FrameworkPlugin`. This class provides the foundational structure and integrates with BSLib's lifecycle management, dependency injection, and automatic component scanning.

*   **`FrameworkPlugin`**: The base class for your plugin. It handles the initialization of BSLib's core systems.
*   **`@AutoScan`**: An annotation used to mark classes that BSLib should automatically discover and manage. This includes services, commands, event listeners, and configuration classes.
*   **Lifecycle Annotations**: BSLib provides annotations for specific lifecycle events:
    *   `@OnEnable`: Methods annotated with this will be called when the plugin enables.
    *   `@OnDisable`: Methods annotated with this will be called when the plugin disables.
    *   `@OnReload`: Methods annotated with this will be called when the plugin reloads.

**Example:**

```java
package com.yourplugin.example;

import io.github.fragmer2.bslib.api.FrameworkPlugin;
import io.github.fragmer2.bslib.api.lifecycle.AutoScan;
import io.github.fragmer2.bslib.api.lifecycle.OnEnable;
import io.github.fragmer2.bslib.api.lifecycle.OnDisable;
import io.github.fragmer2.bslib.api.lifecycle.OnReload;
import org.bukkit.Bukkit;

@AutoScan
public final class MyAwesomePlugin extends FrameworkPlugin {

    @Override
    public void onEnable() {
        getLogger().info("MyAwesomePlugin has been enabled!");
    }

    @OnEnable
    public void onPluginEnable() {
        Bukkit.getLogger().info("Custom OnEnable method called!");
    }

    @OnDisable
    public void onPluginDisable() {
        Bukkit.getLogger().info("Custom OnDisable method called!");
    }

    @OnReload
    public void onPluginReload() {
        Bukkit.getLogger().info("Custom OnReload method called!");
    }
}
```

### 3.2. Dependency Injection (DI)

BSLib features a simple yet powerful dependency injection system, allowing you to easily manage and inject services and configurations throughout your plugin.

*   **`@Inject`**: Use this annotation on fields or constructor parameters to automatically inject instances of services or configuration classes.
*   **`@Service`**: An annotation to mark classes as services that can be injected. By default, classes annotated with `@AutoScan` are also treated as services.
*   **`ServiceContainer`**: The core component managing service instances.

**Example:**

```java
package com.yourplugin.example;

import io.github.fragmer2.bslib.api.di.Inject;
import io.github.fragmer2.bslib.api.lifecycle.AutoScan;
import org.bukkit.Bukkit;

@AutoScan
public class ExampleService {
    public void doSomething() {
        Bukkit.getLogger().info("ExampleService is doing something!");
    }
}

@AutoScan
public class AnotherService {
    @Inject
    private ExampleService exampleService;

    public void performAction() {
        exampleService.doSomething();
        Bukkit.getLogger().info("AnotherService performed an action!");
    }
}

// In your FrameworkPlugin or another @AutoScan class:
// @Inject
// private AnotherService anotherService;
//
// @OnEnable
// public void startServices() {
//     anotherService.performAction();
// }
```

### 3.3. Reactive Values

BSLib's reactive system is a cornerstone for building dynamic and responsive plugin components. It allows you to define values that automatically notify listeners when they change, simplifying UI updates and data synchronization.

*   **`Reactive<T>`**: A wrapper for a single value of type `T`. When its value changes, all registered listeners are notified.
*   **`ReactiveList<T>`**: A reactive wrapper around a `List<T>`. It notifies listeners when elements are added, removed, or modified.
*   **`ReactiveMap<K, V>`**: A reactive wrapper around a `Map<K, V>`. It notifies listeners when entries are added, removed, or updated.
*   **`ReactiveBinding`**: A utility to bind reactive values to UI elements or other reactive values, ensuring automatic synchronization.

**Example:**

```java
package com.yourplugin.example;

import io.github.fragmer2.bslib.api.reactive.Reactive;
import io.github.fragmer2.bslib.api.reactive.ReactiveList;
import io.github.fragmer2.bslib.api.reactive.ReactiveMap;
import org.bukkit.Bukkit;

import java.util.UUID;

public class ReactiveExample {

    private final Reactive<Integer> counter = new Reactive<>(0);
    private final ReactiveList<String> messages = new ReactiveList<>();
    private final ReactiveMap<UUID, Double> playerScores = new ReactiveMap<>();

    public ReactiveExample() {
        // Listen to changes in a Reactive value
        counter.onChange(newValue -> {
            Bukkit.getLogger().info("Counter changed to: " + newValue);
        });

        // Listen to changes in a ReactiveList
        messages.onAdd(message -> {
            Bukkit.getLogger().info("New message added: " + message);
        });
        messages.onRemove(message -> {
            Bukkit.getLogger().info("Message removed: " + message);
        });

        // Listen to changes in a ReactiveMap
        playerScores.onPut((uuid, score) -> {
            Bukkit.getLogger().info("Player " + uuid + " score updated to: " + score);
        });

        // Modify reactive values
        counter.set(1);
        counter.set(2);

        messages.add("Hello world!");
        messages.add("Another message.");

        UUID player1 = UUID.randomUUID();
        playerScores.put(player1, 100.0);
        playerScores.put(player1, 150.0); // Updates existing entry
    }
}
```

### 3.4. Asynchronous Task Management (`Tasks` and `AsyncChain`)

BSLib provides a robust API for managing asynchronous tasks, preventing server lag and ensuring thread safety. `AsyncChain` allows you to sequence asynchronous and synchronous operations with error handling.

*   **`Tasks.async()`**: Starts an asynchronous task on a BSLib-managed thread pool.
*   **`Tasks.sync()`**: Executes a task on the main server thread.
*   **`Tasks.compute(Supplier<T>)`**: Executes a computation asynchronously and returns an `AsyncChain`.
*   **`AsyncChain<T>`**: Represents a sequence of operations. Methods include:
    *   `thenAsync(Function<T, R>)`: Continues with an asynchronous operation.
    *   `thenSync(Consumer<T>)`: Continues with a synchronous operation on the main thread.
    *   `onError(Consumer<Throwable>)`: Handles exceptions in the chain.
    *   `repeat(long ticks)`: Repeats the task at a given interval.
    *   `delay(long ticks)`: Delays the execution of the next step.

**Example:**

```java
package com.yourplugin.example;

import io.github.fragmer2.bslib.api.task.Tasks;
import org.bukkit.Bukkit;

public class AsyncTaskExample {

    public AsyncTaskExample() {
        // Simple async task
        Tasks.async().run(() -> {
            Bukkit.getLogger().info("This runs asynchronously!");
        });

        // Async computation with chain
        Tasks.compute(() -> {
            Bukkit.getLogger().info("Starting heavy computation asynchronously...");
            Thread.sleep(2000); // Simulate work
            return "Result of computation";
        })
        .thenSync(result -> {
            Bukkit.getLogger().info("Computation finished on main thread: " + result);
        })
        .onError(e -> {
            Bukkit.getLogger().severe("An error occurred in async chain: " + e.getMessage());
            e.printStackTrace();
        });

        // Repeating async task
        Tasks.async().repeat(20 * 5) // Every 5 seconds
             .run(() -> {
                 Bukkit.getLogger().info("Repeating async task every 5 seconds.");
             });
    }
}
```

### 3.5. State Persistence

BSLib provides a flexible and easy-to-use system for persisting plugin data to YAML or JSON files, with automatic dirty tracking and configurable autosave intervals.

*   **`@State`**: Annotation to mark a class as a state object that can be managed by `StateManager`.
*   **`StateKey<T>`**: A unique identifier for a state object.
*   **`StateManager`**: Manages loading, saving, and tracking changes for state objects.
*   **`StateSerializer`**: Handles the serialization and deserialization of state objects (e.g., using Gson for JSON).

**Example:**

```java
package com.yourplugin.example;

import io.github.fragmer2.bslib.api.state.State;
import io.github.fragmer2.bslib.api.state.StateManager;
import io.github.fragmer2.bslib.api.state.StateKey;
import io.github.fragmer2.bslib.api.lifecycle.AutoScan;
import io.github.fragmer2.bslib.api.di.Inject;
import org.bukkit.Bukkit;

import java.util.HashMap;
import java.util.Map;
import java.util.UUID;

@State(name = "player_data", autosaveInterval = 600) // Autosave every 30 seconds (600 ticks)
public class PlayerData {
    public Map<UUID, Integer> kills = new HashMap<>();
    public Map<UUID, Integer> deaths = new HashMap<>();

    public void addKill(UUID playerUuid) {
        kills.put(playerUuid, kills.getOrDefault(playerUuid, 0) + 1);
    }

    public void addDeath(UUID playerUuid) {
        deaths.put(playerUuid, deaths.getOrDefault(playerUuid, 0) + 1);
    }
}

@AutoScan
public class PlayerDataManager {

    @Inject
    private StateManager stateManager;

    private StateKey<PlayerData> playerDataKey;

    public PlayerDataManager() {
        playerDataKey = new StateKey<>(PlayerData.class);
    }

    public PlayerData getPlayerData() {
        return stateManager.getOrCreate(playerDataKey, PlayerData::new);
    }

    public void savePlayerData() {
        stateManager.save(playerDataKey);
    }

    // Example usage:
    // @EventHandler
    // public void onPlayerKill(PlayerDeathEvent event) {
    //     PlayerData data = getPlayerData();
    //     data.addKill(event.getEntity().getKiller().getUniqueId());
    //     data.addDeath(event.getEntity().getUniqueId());
    // }
}
```

### 3.6. Configuration

BSLib simplifies configuration management by allowing you to define configuration classes that are automatically loaded and reloaded.

*   **`@Config`**: Annotation to mark a class as a configuration object. Specify the file name and whether it's reloadable.

**Example:**

```java
package com.yourplugin.example;

import io.github.fragmer2.bslib.api.config.Config;
import io.github.fragmer2.bslib.api.lifecycle.AutoScan;
import io.github.fragmer2.bslib.api.di.Inject;
import org.bukkit.Bukkit;

@Config(value = "settings.yml", reloadable = true)
public class PluginSettings {
    public String welcomeMessage = "Welcome to the server!";
    public int maxPlayers = 20;
    public boolean enableFeatureX = true;

    public String getWelcomeMessage() {
        return welcomeMessage;
    }

    public int getMaxPlayers() {
        return maxPlayers;
    }

    public boolean isEnableFeatureX() {
        return enableFeatureX;
    }
}

@AutoScan
public class SettingsManager {
    @Inject
    private PluginSettings settings;

    public void printSettings() {
        Bukkit.getLogger().info("Welcome Message: " + settings.getWelcomeMessage());
        Bukkit.getLogger().info("Max Players: " + settings.getMaxPlayers());
    }

    // On reload, the settings object will be automatically updated
    // @OnReload
    // public void onReload() {
    //     printSettings();
    // }
}
```

### 3.7. Messaging (`Msg`)

BSLib provides a simple utility for sending formatted messages to players.

*   **`Msg.send(Player, String)`**: Sends a MiniMessage-formatted message to a player.
*   **`Msg.send(CommandSender, String)`**: Sends a MiniMessage-formatted message to a command sender.

**Example:**

```java
package com.yourplugin.example;

import io.github.fragmer2.bslib.api.message.Msg;
import org.bukkit.entity.Player;

public class MessageExample {
    public void sendWelcomeMessage(Player player) {
        Msg.send(player, "<green>Welcome, <gold>" + player.getName() + "<green> to the server!");
    }
}
```

### 3.8. Items (`Item`)

BSLib offers a fluent API for creating and manipulating `ItemStack` objects, simplifying item creation with MiniMessage support for names and lore.

*   **`Item.of(Material)`**: Starts building an item with a specified material.
*   **Fluent Methods**: `amount()`, `name()`, `lore()`, `glow()`, `enchant()`, `unbreakable()`, `addFlags()`, `hideFlags()`, `model()`, `skullOwner()`, `skullTexture()`.
*   **`build()`**: Finalizes the item creation, returning an `ItemStack`.

**Example:**

```java
package com.yourplugin.example;

import io.github.fragmer2.bslib.api.item.Item;
import org.bukkit.Material;
import org.bukkit.enchantments.Enchantment;
import org.bukkit.inventory.ItemFlag;
import org.bukkit.inventory.ItemStack;

public class ItemExample {
    public ItemStack createCustomSword() {
        return Item.of(Material.DIAMOND_SWORD)
                .name("§b§lLegendary Sword") // Legacy color codes supported
                .lore("§7A sword of immense power.", "§7Inflicts great damage.")
                .enchant(Enchantment.DAMAGE_ALL, 5)
                .glow()
                .unbreakable()
                .hideFlags()
                .model(1001) // Custom Model Data
                .build();
    }

    public ItemStack createPlayerHead(String playerName) {
        return Item.of(Material.PLAYER_HEAD)
                .name("§a" + playerName + "'s Head")
                .skullOwner(playerName)
                .build();
    }
}
```

## 4. Paper-Specific Modules

### 4.1. GUI System (`ReactiveMenu` and `LayoutMenu`)

BSLib provides a powerful and declarative GUI system built on top of Paper's inventory API, with full support for reactive updates.

*   **`ReactiveMenu`**: The base class for creating dynamic inventory GUIs. It automatically updates its contents when bound reactive values change.
*   **`LayoutMenu`**: Used within `ReactiveMenu` to define the layout and contents of the inventory. It provides methods for setting items, handling clicks, and filling slots.
*   **`GuiManager`**: Manages the opening and closing of menus.

**Example:**

```java
package com.yourplugin.example;

import io.github.fragmer2.bslib.api.item.Item;
import io.github.fragmer2.bslib.api.menu.LayoutMenu;
import io.github.fragmer2.bslib.api.menu.ReactiveMenu;
import io.github.fragmer2.bslib.api.reactive.Reactive;
import io.github.fragmer2.bslib.paper.gui.GuiManager;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;

public class ExampleReactiveMenu extends ReactiveMenu {

    private final Player viewer;
    private final Reactive<Integer> clicks = new Reactive<>(0);

    public ExampleReactiveMenu(Player viewer, GuiManager guiManager) {
        super(guiManager, "§lReactive Menu", 3); // Title and size (3 rows)
        this.viewer = viewer;

        // Listen to clicks and update the reactive value
        clicks.onChange(newCount -> {
            // This will automatically update the item in the menu
            viewer.sendMessage("§aClicks updated to: " + newCount);
        });
    }

    @Override
    protected void setupLayout(LayoutMenu layout) {
        // Fill empty slots with a placeholder item
        layout.fill(Item.of(Material.GRAY_STAINED_GLASS_PANE).name(" ").build());

        // Static item
        layout.set(1, 4, Item.of(Material.DIAMOND).name("§bStatic Diamond").build(), event -> {
            viewer.sendMessage("§bYou clicked the static diamond!");
        });

        // Reactive item: displays the current click count
        layout.set(2, 4, () -> {
            return Item.of(Material.STONE_BUTTON)
                    .name("§eClicks: §a" + clicks.get())
                    .lore("§7Click to increment!")
                    .build();
        }, event -> {
            clicks.set(clicks.get() + 1);
        });

        // Close button
        layout.set(3, 9, Item.of(Material.BARRIER).name("§cClose").build(), event -> {
            close(viewer);
        });
    }
}
```

### 4.2. Command System

BSLib provides an annotation-driven command system that simplifies command registration, argument parsing, and permission handling.

*   **`@Command(value, description, permission)`**: Marks a class or method as a command. If applied to a class, it defines the root command.
*   **`@Subcommand(value, description, permission)`**: Marks a method as a subcommand of a parent command class.
*   **`@Arg(value, optional, defaultValue)`**: Annotates method parameters to automatically parse command arguments.
*   **`@PlayerOnly`**: Ensures the command can only be executed by a player.
*   **`@ConsoleOnly`**: Ensures the command can only be executed by the console.
*   **`@Permission(value)`**: Specifies a permission required to execute the command.
*   **`@Cooldown(value, unit, bypassPermission)`**: Adds a cooldown to a command.
*   **`TabComplete`**: Annotation for methods providing tab completion suggestions.

**Example:**

```java
package com.yourplugin.example;

import io.github.fragmer2.bslib.api.command.Arg;
import io.github.fragmer2.bslib.api.command.Command;
import io.github.fragmer2.bslib.api.command.Cooldown;
import io.github.fragmer2.bslib.api.command.PlayerOnly;
import io.github.fragmer2.bslib.api.command.Subcommand;
import io.github.fragmer2.bslib.api.command.TabComplete;
import io.github.fragmer2.bslib.api.di.Inject;
import org.bukkit.Bukkit;
import org.bukkit.entity.Player;

import java.util.Arrays;
import java.util.List;
import java.util.concurrent.TimeUnit;
import java.util.stream.Collectors;

@Command(value = "myplugin", description = "Main command for MyPlugin", permission = "myplugin.use")
public class MyPluginCommands {

    @Inject
    private ExampleService exampleService; // Injected service

    @Subcommand(value = "hello", description = "Greets the player", permission = "myplugin.hello")
    @PlayerOnly
    public void helloCommand(Player player) {
        player.sendMessage("§aHello, " + player.getName() + "!");
        exampleService.doSomething();
    }

    @Subcommand(value = "give", description = "Gives an item", permission = "myplugin.give")
    @PlayerOnly
    @Cooldown(value = 5, unit = TimeUnit.SECONDS)
    public void giveCommand(Player sender, @Arg("target") Player target, @Arg("item") String itemName, @Arg(value = "amount", optional = true, defaultValue = "1") int amount) {
        sender.sendMessage("§aGiving " + amount + " of " + itemName + " to " + target.getName());
        // Logic to give item
    }

    @TabComplete("give")
    public List<String> giveTabComplete(Player sender, String[] args) {
        if (args.length == 1) { // Target player
            return Bukkit.getOnlinePlayers().stream()
                    .map(Player::getName)
                    .filter(name -> name.startsWith(args[0]))
                    .collect(Collectors.toList());
        } else if (args.length == 2) { // Item name
            return Arrays.asList("diamond", "gold", "iron").stream()
                    .filter(item -> item.startsWith(args[1]))
                    .collect(Collectors.toList());
        }
        return List.of();
    }
}
```

### 4.3. Placeholder API Integration

BSLib provides a seamless way to register and manage custom placeholders that can be used with PlaceholderAPI (if installed).

*   **`Placeholders.register(String identifier, Function<Player, String> function)`**: Registers a simple player-specific placeholder.
*   **`Placeholders.register(String identifier, BiFunction<Player, String, String> function)`**: Registers a placeholder with arguments.
*   **`Placeholders.apply(Player, String)`**: Applies all registered placeholders to a given string for a specific player.

**Example:**

```java
package com.yourplugin.example;

import io.github.fragmer2.bslib.api.placeholder.Placeholders;
import io.github.fragmer2.bslib.api.lifecycle.AutoScan;
import io.github.fragmer2.bslib.api.lifecycle.OnEnable;
import org.bukkit.entity.Player;

@AutoScan
public class CustomPlaceholders {

    @OnEnable
    public void registerPlaceholders() {
        // Simple placeholder: %myplugin_online_players%
        Placeholders.register("online_players", player -> String.valueOf(Bukkit.getOnlinePlayers().size()));

        // Placeholder with argument: %myplugin_stat_<stat_name>%
        Placeholders.register("stat", (player, arg) -> {
            if (arg.equalsIgnoreCase("kills")) {
                // Return player kills from your data system
                return "100"; 
            } else if (arg.equalsIgnoreCase("deaths")) {
                // Return player deaths
                return "50";
            }
            return "N/A";
        });

        Bukkit.getLogger().info("Custom BSLib placeholders registered!");
    }

    public void usePlaceholders(Player player) {
        String message = "§aOnline players: §e%myplugin_online_players%§a. Your kills: §e%myplugin_stat_kills%§a.";
        player.sendMessage(Placeholders.apply(player, message));
    }
}
```

## 5. Full Example Plugin

For a complete, runnable example demonstrating the integration of multiple BSLib features, refer to the `BSLib_Full_Example_Plugin.java` file provided previously. It showcases reactive values, commands, GUI, and services working together.

## 6. Compatibility Guide

This section outlines the supported Java versions, Minecraft versions, and server cores for the BSLib framework. Adhering to these specifications is crucial for the stable and correct operation of your BSLib-powered plugins.

### 6.1. Java Version

BSLib leverages modern Java language features and APIs, requiring a recent Java Development Kit (JDK) for compilation and execution.

*   **Minimum Required:** Java 17
*   **Recommended:** Java 21 (or the latest LTS version)

Using older Java versions may result in compilation errors or runtime issues due to missing language features or API changes.

### 6.2. Minecraft Version

BSLib is specifically designed for modern Minecraft server environments that utilize the Adventure API for text components and other advanced features.

*   **Minimum Required:** Minecraft 1.20.x (e.g., 1.20.1, 1.20.4)
*   **Recommended:** Minecraft 1.21.x

While BSLib might function on some earlier versions of Minecraft that support Adventure API, it is primarily developed and tested against the latest stable releases to ensure full compatibility with new features and optimizations.

### 6.3. Server Cores

BSLib is built upon the PaperMC API, which extends the functionality of Spigot and Bukkit. Therefore, it is optimized for and highly recommended to be used with PaperMC-based servers.

*   **Primary Supported:** PaperMC (and its forks like Purpur, Pufferfish, etc.)
*   **Potentially Compatible:** Spigot, Bukkit (though full functionality, especially Paper-specific optimizations and APIs, may not be available or guaranteed).

**Note:** The `bslib-paper` module explicitly uses PaperMC-specific APIs (e.g., `com.destroystokyo.paper.profile.PlayerProfile`). While the core `bslib-api` module is more generic, the full BSLib experience, including GUI and command features, relies heavily on PaperMC. Using Spigot or Bukkit directly may lead to missing features or runtime errors if PaperMC-specific functionalities are invoked.

## Conclusion

BSLib provides a robust and modern foundation for developing high-quality Minecraft plugins. By embracing reactive programming and a well-structured architecture, it empowers developers to create efficient, maintainable, and feature-rich extensions for their Paper servers. We encourage you to explore its capabilities and contribute to its ongoing development.
