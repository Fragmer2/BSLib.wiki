# BSLib -- Complete Documentation

Version: 2.0
Files: 71 | Lines of code: 8054
Platform: Paper 1.20+
Dependencies: Adventure API (MiniMessage)

---

## Table of Contents

1. What is BSLib
2. Project Structure
3. Quick Start
4. FrameworkPlugin -- base plugin class
5. AutoScan -- zero boilerplate
6. Command System
7. GUI System (menus)
8. LayoutMenu -- text-based layout
9. ReactiveMenu -- declarative GUI
10. Button -- menu buttons
11. Item -- item builder
12. Items -- item serialization
13. Reactive -- reactive values
14. ReactiveList and ReactiveMap
15. ReactiveBinding -- binding to scoreboard, bossbar, actionbar
16. State Persistence Engine -- data storage
17. Config -- configuration
18. Msg -- messages and localization
19. Tasks -- task scheduler
20. AsyncChain -- asynchronous chains
21. Async -- thread safety
22. Cooldowns -- cooldown system
23. Sessions -- in-memory player data
24. Events -- fluent listeners
25. Bus -- event bus
26. Services -- service registry
27. ServiceContainer -- dependency injection
28. Features -- feature flags
29. Interact -- interaction handling
30. Modules -- module system
31. Placeholders -- placeholders
32. Animation -- menu animation
33. Debug -- debugging
34. GuiInspector -- GUI inspector
35. Live Reload -- reloading without a restart
36. /bslib commands
37. BSLib Initialization Order
38. Full Plugin Example

---

## 1. What is BSLib

BSLib is a framework for developing Paper plugins. It handles all the routine tasks: command registration, GUI creation, configuration, dependency injection, reactive interface updates, data storage, and thread management.

The developer only writes the business logic. BSLib provides the entire infrastructure.

The main idea is **state-driven development**. You declare data (Reactive), and the GUI, scoreboard, placeholders, and everything else updates automatically when this data changes. Manual `update()` calls are no longer needed.

---

## 2. Project Structure

```
bslib/
  api/                          -- public API (used by plugin developers)
    BSLib.java                  -- entry point, holds global references
    FrameworkPlugin.java        -- base plugin class
    GuiManagerProvider.java     -- bridge between API and GUI implementation

    animation/
      Animation.java            -- animation description (list of frames)
      Frame.java                -- a single animation frame (item + duration)

    button/
      Button.java               -- menu button (static, dynamic, reactive)
      ClickContext.java         -- click context (player, event, view)

    command/
      Command.java              -- @Command annotation
      Subcommand.java           -- @Subcommand annotation
      Permission.java           -- @Permission annotation
      PlayerOnly.java           -- @PlayerOnly annotation
      ConsoleOnly.java          -- @ConsoleOnly annotation
      Cooldown.java             -- @Cooldown annotation for commands
      Arg.java                  -- @Arg annotation (argument description)
      Optional.java             -- @Optional annotation (optional argument)
      JoinArgs.java             -- @JoinArgs annotation (joins remaining arguments)
      TabComplete.java          -- @TabComplete annotation (autocompletion)
      TabType.java              -- enum of autocompletion types
      CommandRegistry.java      -- command registry interface
      CommandRegistryFactory.java -- registry factory

    config/
      Config.java               -- configuration with dot-notation and auto-reloading

    cooldown/
      Cooldowns.java            -- cooldown system (per-player, global)

    debug/
      Debug.java                -- debugging, timings, system report
      GuiInspector.java         -- GUI inspector (dev mode)

    di/
      Inject.java               -- @Inject annotation
      Service.java              -- @Service annotation
      ServiceContainer.java     -- dependency injection container

    event/
      Events.java               -- fluent API for Bukkit listeners
      Bus.java                  -- event bus (pub/sub)

    feature/
      Features.java             -- feature flags with hot-swapping

    interaction/
      Interact.java             -- handling right/left clicks on items

    item/
      Item.java                 -- ItemStack builder (Builder pattern)
      Items.java                -- ItemStack serialization to Base64

    lifecycle/
      AutoScan.java             -- @AutoScan annotation
      OnEnable.java             -- @OnEnable annotation
      OnDisable.java            -- @OnDisable annotation
      OnReload.java             -- @OnReload annotation
      PluginScanner.java        -- plugin JAR scanner

    menu/
      Menu.java                 -- base menu class
      MenuView.java             -- open menu interface
      LayoutMenu.java           -- menu with a text-based layout
      ReactiveMenu.java         -- declarative reactive menu
      InventoryPolicy.java      -- inventory security policies

    message/
      Msg.java                  -- messages, localization, title, actionbar

    module/
      Module.java               -- module interface
      ModuleManager.java        -- module manager with dependency ordering

    placeholder/
      Placeholders.java         -- static facade for placeholders
      PlaceholderRegistry.java  -- placeholder registry interface

    reactive/
      Reactive.java             -- reactive value (core)
      ReactiveList.java         -- reactive list
      ReactiveMap.java          -- reactive map
      ReactiveBinding.java      -- binding to scoreboard, bossbar, actionbar

    service/
      Services.java             -- global service registry

    session/
      Session.java              -- player session data
      Sessions.java             -- session management

    state/
      State.java                -- @State annotation
      StateKey.java             -- @StateKey annotation
      StateSerializer.java      -- serialization of @State objects
      StateManager.java         -- manager for storing one type
      States.java               -- static facade

    task/
      Tasks.java                -- task scheduler (sync, async, compute)

    thread/
      Async.java                -- thread checks, safe calling
      AsyncChain.java           -- chain of async-to-sync computations

  paper/                        -- implementation for Paper
    BSLibPlugin.java            -- main BSLib plugin
    PaperGuiManager.java        -- GuiManager -> API bridge
    command/
      PaperCommandRegistry.java        -- command registry implementation
      PaperCommandRegistryFactory.java -- factory
      CooldownManager.java             -- command cooldown manager
    gui/
      GuiManager.java           -- management of open menus, events
      MenuViewImpl.java         -- MenuView implementation
    placeholder/
      PaperPlaceholderRegistry.java    -- placeholder implementation
```

---

## 3. Quick Start

A minimal plugin with BSLib:

```java
@AutoScan
public final class MyPlugin extends FrameworkPlugin {}
```

That's it. BSLib will automatically find and register all command classes, listeners, and services in the plugin's JAR file.

Manual version:

```java
public class MyPlugin extends FrameworkPlugin {
    @Override
    protected void enable() {
        registerCommands(new ShopCommands());
        registerListener(new ShopListener());
        config("settings.yml");
    }
}
```

In both cases, BSLib handles: initializing the DI container, registering commands and listeners, loading configs, cleaning up on disable, and handling lifecycle hooks (@OnEnable, @OnDisable, @OnReload).

---

## 4. FrameworkPlugin -- base plugin class

File: `api/FrameworkPlugin.java`

Replaces the standard `JavaPlugin`. Inherit from it instead of `JavaPlugin`.

What it does automatically:
- Injects `@Inject` fields on startup
- Creates a `CommandRegistry` for command registration
- Runs `@AutoScan` if the annotation is present
- Calls `enable()` (override for manual setup)
- Finds and calls `@OnEnable` on all managed objects
- On disable, calls `disable()`, `@OnDisable`, clears configs, listeners, `Events`, `Bus`, `ReactiveBinding`

Methods to override:

```java
protected void enable()   -- called on enable (optional)
protected void disable()  -- called on disable (optional)
```

Utility methods:

```java
config("file.yml")             -- create a config with auto-reloading
config()                       -- get config.yml (creates on first call)
registerCommands(handler...)   -- register command handlers
registerListener(listener...)  -- register Bukkit listeners
registerModule(module)         -- register and enable a module
manage(object)                 -- object receives DI injection and lifecycle hooks
commands()                     -- get CommandRegistry
reload()                       -- reload configs and call @OnReload
liveReload()                   -- hot reload (configs + re-injection + @OnReload)
hardReload()                   -- full reload (unregister all, re-scan, re-register)
```

---

## 5. AutoScan -- zero boilerplate

File: `api/lifecycle/AutoScan.java`

An annotation on the plugin class. When present, BSLib scans the plugin's JAR file and automatically finds:

- Classes with `@Command` or `@Command`/`@Subcommand` methods -- registers as commands
- Classes implementing `Listener` -- registers as event listeners
- Classes with `@Service` -- creates an instance and registers it in the DI container
- Classes with `@State` -- registers for data storage

Parameters:

```java
@AutoScan                                           -- scan the entire JAR
@AutoScan(packages = "com.myserver.shop")           -- scan only this package
@AutoScan(excludePackages = "com.myserver.internal") -- exclude a package
@AutoScan(configs = true)                            -- load all .yml files (default)
```

The scanner (`PluginScanner`) works as follows:
1. Finds the plugin's JAR file via reflection (`JavaPlugin.getFile`)
2. Lists all `.class` files in the JAR
3. Filters by package, skips abstract and inner classes
4. Loads them through the plugin's `ClassLoader`
5. Checks annotations and interfaces
6. Creates instances via the no-argument constructor
7. Injects dependencies and registers them

---

## 6. Command System

Files: `api/command/`

BSLib uses annotations to declare commands. A method is registered as a command or subcommand via `@Command` and `@Subcommand`.

Main command:

```java
@Command(value = "shop", description = "Shop commands", permission = "shop.use")
public class ShopCommands {

    @Subcommand(value = "buy", description = "Buy an item")
    @PlayerOnly
    @Cooldown(value = 3, unit = TimeUnit.SECONDS, bypassPermission = "shop.bypass")
    public void buy(Player sender, @Arg("item") String itemName, @Optional @Arg("amount") int amount) {
        // /shop buy diamond 5
        // amount is optional, will be 0 if not specified
    }

    @Subcommand(value = "sell")
    @Permission("shop.sell")
    public void sell(Player sender, @JoinArgs String description) {
        // /shop sell diamond sword with sharpness
        // description = "diamond sword with sharpness"
    }
}
```

Parameter annotations:

- `@Arg("name")` -- argument name (for help messages)
- `@Arg(defaultValue = "1")` -- default value
- `@Optional` -- the argument is optional
- `@JoinArgs` -- joins all remaining arguments into a single string (must be the last one)

Method annotations:

- `@PlayerOnly` -- only for players (not console)
- `@ConsoleOnly` -- only for the console
- `@Permission("node")` -- requires a permission
- `@Cooldown(value = 5, unit = TimeUnit.SECONDS)` -- cooldown between uses
- `@Cooldown(..., bypassPermission = "admin.bypass")` -- permission to bypass the cooldown

Tab Completion:

```java
@Subcommand("tp")
public void tp(Player sender,
               @TabComplete(TabType.ONLINE_PLAYERS) Player target,
               @TabComplete(suggest = {"spawn", "shop", "arena"}) String location) {
    // Tab will show online player names for the first argument
    // and "spawn", "shop", "arena" for the second
}
```

`TabType` types: `NONE`, `ONLINE_PLAYERS`, `MATERIALS`, `WORLDS`, `NUMBERS`, `BOOLEAN`.

Custom argument converters:

```java
CommandRegistry registry = commands();
registry.registerConverter(GameMode.class,
    s -> GameMode.valueOf(s.toUpperCase()),
    s -> Arrays.stream(GameMode.values()).map(g -> g.name().toLowerCase()).toList()
);
// Now GameMode is automatically parsed and tab-completed
```

---

## 7. GUI System (menus)

Files: `api/menu/Menu.java`, `paper/gui/GuiManager.java`, `paper/gui/MenuViewImpl.java`

The base class for creating inventory menus.

Creating a menu:

```java
public class ShopMenu extends Menu {
    public ShopMenu() {
        super("Shop", 3); // title, rows (1-6)
    }

    @Override
    protected void setup() {
        setButton(13, Button.of(Item.of(Material.DIAMOND).name("<gold>Buy Diamond").build())
            .click(ctx -> {
                ctx.player().sendMessage("Bought!");
                ctx.close();
            }));
    }
}
```

Opening:

```java
new ShopMenu().open(player);
new ShopMenu().openWithHistory(player); // with back navigation
```

Navigation:

```java
// In a click handler
ctx.back(); // return to the previous menu in the stack
```

Security Policies:

```java
public ShopMenu() {
    super("Shop", 3);
    secure(); // blocks all exploits
}

// Or individually:
policy(InventoryPolicy.NO_SHIFT);      // block shift-click
policy(InventoryPolicy.NO_DRAG);       // block drag
policy(InventoryPolicy.NO_BOTTOM_INV); // block interaction with the player's inventory
policy(InventoryPolicy.NO_NUMBER_KEY); // block hotbar swap
```

How it works internally:

`GuiManager` registers Bukkit listeners for `InventoryClickEvent`, `InventoryDragEvent`, and `InventoryCloseEvent`. It stores a `Map<UUID, MenuViewImpl>` of open menus. Every 2 ticks, it runs `refreshDynamicSlots()` to update dynamic and reactive buttons, and `tickAnimations()` for animations.

Empty slots in the menu automatically cancel the click (prevents a duplication exploit). Shift-clicking and number-key swaps from the bottom inventory are always blocked in menus.

Menu Lifecycle Hooks:

```java
@Override
public void onOpen(MenuView view) {
    // called when the menu is opened
}

@Override
public void onClose(MenuView view) {
    // called when the menu is closed
}
```

`MenuView` provides:

```java
view.getPlayer()          -- the player who has the menu open
view.update()             -- force a re-render of all buttons
view.close()              -- close the menu
view.set("key", value)    -- save data in the view (state per-open)
view.get("key")           -- get data from the view
```

---

## 8. LayoutMenu -- text-based layout

File: `api/menu/LayoutMenu.java`

Allows you to define the button layout using a text template, where each character is a button.

```java
public class ConfirmMenu extends LayoutMenu {
    public ConfirmMenu() {
        super("Confirm?", 3,
            "BBBBBBBBB",   // row 0
            "BBBaBbBBB",   // row 1: 'a' = yes, 'b' = no
            "BBBBBBBBB"    // row 2
        );
    }

    @Override
    protected void setupLayout() {
        bind('B', Button.of(Item.of(Material.BLACK_STAINED_GLASS_PANE).name(" ").build()));
        bind('a', Button.of(Item.of(Material.LIME_WOOL).name("<green>Yes").build())
            .click(ctx -> { confirm(); ctx.close(); }));
        bind('b', Button.of(Item.of(Material.RED_WOOL).name("<red>No").build())
            .closeOnClick());
    }
}
```

The ' ' (space) character means an empty slot. Each string is one row of the inventory (9 characters). The number of rows in the layout must match `rows`.

---

## 9. ReactiveMenu -- declarative GUI

File: `api/menu/ReactiveMenu.java`

This is React/SwiftUI for Minecraft. Instead of an imperative `setup()`, you write a `render` function that is re-run every time the bound `Reactive` values change.

Simple example:

```java
Reactive<Integer> coins = Reactive.of(100);

ReactiveMenu.create("Shop", 3)
    .render(ctx -> {
        ctx.button(13)
           .item(Material.DIAMOND)
           .text("Coins: " + coins.get())
           .onClick(e -> coins.add(10));

        ctx.fill(Material.GRAY_STAINED_GLASS_PANE);
    })
    .bind(coins)
    .secure()
    .open(player);
```

When `coins` changes (a call to `coins.set()`, `coins.add()`, etc.), the `render` function is automatically re-run, and the menu updates. The developer does not write any update code.

Pagination:

```java
Reactive<Integer> page = Reactive.of(0);
List<ShopItem> items = getShopItems();

ReactiveMenu.create("Shop", 6)
    .render(ctx -> {
        int offset = page.get() * 45;
        for (int i = 0; i < 45 && offset + i < items.size(); i++) {
            int idx = offset + i;
            ctx.button(i)
               .item(items.get(idx).icon())
               .text(items.get(idx).name())
               .onClick(e -> buyItem(e.player(), idx));
        }
        if (page.get() > 0)
            ctx.button(45).item(Material.ARROW).text("Previous").onClick(e -> page.decrement());
        ctx.button(53).item(Material.ARROW).text("Next").onClick(e -> page.increment());
        ctx.border(Material.BLACK_STAINED_GLASS_PANE);
    })
    .bind(page)
    .build()
    .open(player);
```

`RenderContext` provides:

```java
ctx.button(slot)      -- declare a button (returns ButtonBuilder)
ctx.fill(material)    -- fill empty slots
ctx.border(material)  -- border around the edges
ctx.row(row, button)  -- fill a row with a single button
ctx.menu()            -- access the Menu object
```

`ButtonBuilder`:

```java
ctx.button(0)
   .item(Material.DIAMOND)    -- material
   .item(itemStack)           -- or a ready ItemStack
   .text("Display Name")      -- item name
   .lore("Line 1", "Line 2") -- description
   .onClick(handler)          -- click handler
   .closeOnClick()            -- close the menu on click
   .command("warp spawn")     -- execute a command on click
   .done()                    -- finish (called automatically)
```

How it works internally:

`ReactiveMenu.build()` creates a `DeclarativeMenu` that extends `Menu`. In `setup()`, `rerender()` is called: it clears all buttons, runs the `render` function, which then populates the buttons via `RenderContext`.

`GuiManager` in its refresh cycle (every 2 ticks) checks: if the menu is a `DeclarativeMenu`, it calls `checkAndRerender()`, which compares the `version()` of each bound `Reactive`. If at least one has changed, it calls `rerender()` + `view.render()`.

---

## 10. Button -- menu buttons

File: `api/button/Button.java`

Three types of buttons:

1.  **Static** -- does not update, always shows the same item.
2.  **Dynamic** -- redraws every 2 ticks (the renderer receives a `MenuView`).
3.  **Reactive** -- redraws only when the bound value has changed.

Creation:

```java
// Static
Button.of(itemStack)
Button.of(itemStack, clickHandler)

// Dynamic (redraws every 2 ticks)
Button.dynamic(view -> {
    return Item.of(Material.CLOCK)
        .name("Time: " + System.currentTimeMillis())
        .build();
})

// Reactive (redraws only when the value changes)
Button.dynamic(view -> Item.of(Material.GOLD_INGOT)
        .name("Coins: " + balance.get()).build())
    .bind(balance)
```

Methods:

```java
button.click(ctx -> { ... })      // click handler
button.cancel(false)              // do not cancel the event (allows taking the item)
button.command("warp spawn")      // execute a command as the player
button.consoleCommand("give ...")  // execute from the console
button.closeOnClick()             // close the menu on click
button.animate(animation)         // start an animation

// Binding to reactive values
button.bind(() -> eco.balance(player))  // Supplier
button.bind(coins)                       // Reactive
button.bind(friendsList)                 // ReactiveList
button.bind(statsMap)                    // ReactiveMap
```

`ClickContext` (ctx):

```java
ctx.player()  // the player who clicked
ctx.event()   // the original InventoryClickEvent
ctx.view()    // MenuView
ctx.close()   // close the menu
ctx.update()  // force update the menu
ctx.back()    // return to the previous menu
```

How binding works:

When `bind(Reactive)` is used, the button stores a `Supplier` that returns `reactive.version()`. Every 2 ticks, `GuiManager` calls `hasValueChanged()`, which compares the current value of the `Supplier` with the last saved one. If it's different, the button is redrawn. The first check is skipped (the button was just rendered in `open()`). After a re-render, the new `ItemStack` is compared with the last one via `isSimilar()` -- if it's visually identical, `setItem` is not called.

---

## 11. Item -- item builder

File: `api/item/Item.java`

A fluent builder for creating `ItemStack`:

```java
ItemStack item = Item.of(Material.DIAMOND_SWORD)
    .name("<red>Fire Sword")
    .lore("<gray>Deals fire damage", "<gold>+10 attack")
    .enchant(Enchantment.SHARPNESS, 5)
    .glow()
    .unbreakable()
    .hideFlags()
    .model(1001)
    .amount(1)
    .build();

// With placeholders for a specific player
ItemStack personalized = Item.of(Material.PAPER)
    .name("Stats for {player_name}")
    .lore("Kills: {kills}", "Deaths: {deaths}")
    .build(player); // placeholders are replaced for this player
```

Head textures:

```java
Item.of(Material.PLAYER_HEAD).skullOwner("Notch").build();
Item.of(Material.PLAYER_HEAD).skullTexture("base64...").build();
```

Text is processed via MiniMessage (Adventure API). Tags like `<red>`, `<gold>`, `<bold>`, `<italic>`, `<gradient:red:blue>`, `<hover:show_text:\'...\'>`, etc., are supported.

---

## 12. Items -- item serialization

File: `api/item/Items.java`

Serialization of `ItemStack` to a Base64 string for storage in a database:

```java
String data = Items.serialize(itemStack);
// data = "rO0ABX..." -- Base64 string, can be stored in a DB

ItemStack restored = Items.deserialize(data);

// Array (e.g., inventory contents)
String invData = Items.serializeArray(player.getInventory().getContents());
ItemStack[] contents = Items.deserializeArray(invData);
```

Internally, it uses `BukkitObjectOutputStream`/`InputStream`.

---

## 13. Reactive -- reactive values

File: `api/reactive/Reactive.java`

This is the core of the entire system. `Reactive<T>` is a wrapper around a value that notifies subscribers when it changes.

Creation:

```java
Reactive<Integer> coins = Reactive.of(100);
Reactive<String> rank = Reactive.ofString("default");
Reactive<Boolean> vip = Reactive.ofBool(false);
Reactive<Double> balance = Reactive.ofDouble(0.0);
```

Reading and writing:

```java
int c = coins.get();
coins.set(500);           // notifies all subscribers
coins.update(v -> v + 50); // atomic read-modify-write
coins.setSilent(200);     // set without notification
```

Numeric operations:

```java
coins.increment();    // +1
coins.decrement();    // -1
coins.add(50);        // +50
```

Subscribing to changes:

```java
coins.onChange((oldValue, newValue) -> {
    player.sendMessage("Was " + oldValue + ", now " + newValue);
});

coins.onSet(value -> {
    updateScoreboard(value);
});
```

Derived values (computed):

```java
Reactive<String> display = coins.map(c -> "Coins: " + c);
// display automatically updates when coins changes

Reactive<String> label = Reactive.combine(coins, rank,
    (c, r) -> r + " | " + c + " coins");
// label updates when coins OR rank changes
```

A chain of derived values: if `coins` changes, `display` updates, and if a GUI button is bound to `display`, it will also be redrawn. The chain can be of any length.

Versioning:

```java
long v = coins.version(); // a counter that increments with each set()
// Used by the GUI system to detect changes
```

Placeholder Integration:

```java
coins.asPlaceholder("coins");
// Now {coins} in any text will return the current value

Reactive.asPlayerPlaceholder("balance", player -> getPlayerBalance(player));
// Per-player placeholder
```

Asynchronous loading:

```java
Reactive<Integer> balance = Reactive.computeAsync(0, () -> db.getBalance(uuid));
// Creates a Reactive with the value 0
// In a background thread, it executes a DB query
// When the query is complete, it updates the value on the main thread
// All bindings (GUI, scoreboard) are automatically updated

balance.refreshAsync(() -> db.getBalance(uuid));
// Update the value from an asynchronous source later
```

---

## 14. ReactiveList and ReactiveMap

Files: `api/reactive/ReactiveList.java`, `api/reactive/ReactiveMap.java`

`ReactiveList` -- an observable list:

```java
ReactiveList<String> friends = ReactiveList.of("Steve", "Alex");

friends.onChange(list -> updateFriendGUI(list));

friends.add("Notch");    // listener is called
friends.remove("Alex");  // listener is called
friends.set(0, "Hero");  // listener is called
friends.clear();
friends.replaceAll(newList);
friends.sort(Comparator.naturalOrder());

// Binding to a button
Button.dynamic(view -> ...).bind(friends);
```

Reading:

```java
friends.get(0)
friends.size()
friends.isEmpty()
friends.contains("Steve")
friends.asList()   // immutable copy
friends.version()  // change counter
```

`ReactiveMap` -- an observable map:

```java
ReactiveMap<String, Integer> stats = ReactiveMap.empty();

stats.onChange((key, value) -> {
    // called on every put/remove
});

stats.onChange(map -> {
    // called with a full copy of the map
});

stats.put("kills", 10);
stats.remove("deaths");
stats.putAll(map);
stats.clear();

stats.get("kills")
stats.getOrDefault("kills", 0)
stats.size()
stats.asMap()  // immutable copy
```

---

## 15. ReactiveBinding -- binding to scoreboard, bossbar, actionbar

File: `api/reactive/ReactiveBinding.java`

Automatically updates Minecraft UI elements when a `Reactive` changes.

Scoreboard:

```java
Reactive<Integer> coins = Reactive.of(100);
Reactive<Integer> kills = Reactive.of(0);

ReactiveBinding.Destroyable sb = ReactiveBinding.scoreboard(player, "<gold>My Server")
    .line(0, coins.map(c -> "Coins: " + c))
    .line(1, kills.map(k -> "Kills: " + k))
    .line(2, "----------")  // static string
    .build(plugin);

// coins.set(500) -> line 0 on the scoreboard updates automatically
// sb.destroy() -- remove the scoreboard
```

BossBar:

```java
Reactive<Float> hp = Reactive.of(1.0f);

ReactiveBinding.Destroyable bar = ReactiveBinding.bossbar(player, BossBar.Color.RED)
    .title(hp.map(h -> "<red>Boss HP: " + Math.round(h * 100) + "%"))
    .progress(hp)
    .overlay(BossBar.Overlay.NOTCHED_10)
    .build(plugin);

// hp.set(0.5f) -> the bar updates automatically
```

ActionBar:

```java
ReactiveBinding.actionbar(player)
    .text(coins.map(c -> "<gold>" + c + " coins"))
    .interval(20)  // resend every 20 ticks (actionbar disappears after 2 seconds)
    .build(plugin);
```

Cleanup:
- When a player quits, all bindings are automatically destroyed (via `Sessions`).
- When the plugin is disabled, `ReactiveBinding.clear()` destroys everything.
- Can be destroyed manually via `Destroyable.destroy()`.

Text is processed via MiniMessage.

---

## 16. State Persistence Engine -- data storage

Files: `api/state/`

Automatic data storage with `Reactive` support.

Declaration:

```java
@State("player-data")
public class PlayerData {
    @StateKey UUID uuid;

    Reactive<Integer> coins = Reactive.of(0);
    Reactive<Integer> level = Reactive.of(1);
    Reactive<String> rank = Reactive.of("default");
    List<String> homes = new ArrayList<>();
}
```

`@State` -- a marker for a class to be stored. `value` is the name of the storage (the folder name on disk).
`@StateKey` -- the key field that identifies an instance (usually a UUID).

`@State` parameters:

```java
@State(value = "player-data")                         -- YAML, autosave every 5 minutes
@State(value = "data", backend = State.Backend.JSON)  -- JSON format
@State(value = "data", autosaveSeconds = 60)          -- autosave every minute
@State(value = "data", autosaveSeconds = 0)           -- no autosave
```

Registration:

```java
States.register(plugin, PlayerData.class);
// Or automatically via @AutoScan
```

Usage:

```java
// Load from file (asynchronously):
States.load(player, PlayerData.class, data -> {
    // data is loaded, Reactive fields work
    data.coins.onChange((old, val) -> ...);
});

// Get from cache (or create with defaults if not loaded):
PlayerData data = States.of(player, PlayerData.class);
data.coins.add(50);

// Save manually (asynchronously):
States.save(player, PlayerData.class);

// Check for existence:
States.exists(player.getUniqueId().toString(), PlayerData.class);

// Delete data:
States.delete(player.getUniqueId().toString(), PlayerData.class);
```

What serialization supports:
- Primitives and wrappers (int, long, double, boolean, String)
- UUID (saved as a string)
- `Reactive<T>` (the inner value is saved/restored)
- `ReactiveList<T>` (saved as a list)
- `ReactiveMap<K,V>` (saved as a map)
- `List`, `Map` (standard collections)
- `Enum` (saved as `name()`)

A field with the `transient` modifier is skipped during serialization.

How dirty tracking works:

Each `StateManager` stores a `savedVersions` map -- the sum of the `version()` of all `Reactive` fields at the time of the last save. During an autosave (or a call to `saveAllDirty()`), the current sum of versions is compared with the saved one. If it's different, the data has actually changed, and the write to disk is performed. If not, it's skipped. This saves disk operations.

Automatic behavior:
- Autosave on a separate async thread on a timer.
- Autosave and unload from cache when a player quits (built into `Sessions.onPlayerQuit`).
- Full save of all data when the plugin is disabled (`States.shutdown()`).

Storage on disk:
- Path: `plugins/<PluginName>/state/<state-value>/<key>.yml` (or `.json`)
- Example: `plugins/Shop/state/player-data/12345678-abcd-efgh-ijkl.yml`

---

## 17. Config -- configuration

File: `api/config/Config.java`

A wrapper around Bukkit's `FileConfiguration` with dot-notation and auto-reloading.

Creation:

```java
Config config = Config.of(plugin, "settings.yml");
// If the file does not exist:
//   1. Tries to copy from JAR resources (saveResource)
//   2. If not in resources, creates an empty file
```

Reading:

```java
int hp = config.node("boss.hp").asInt(100);
String name = config.node("boss.name").asString("Dragon");
double speed = config.node("boss.speed").asDouble(1.5);
boolean enabled = config.node("features.shop").asBool(true);
List<String> worlds = config.node("worlds").asStringList();
boolean exists = config.node("some.path").exists();
Set<String> keys = config.keys();
Set<String> subKeys = config.keys("boss");
```

Writing:

```java
config.node("boss.hp").set(200);
config.save();
```

Auto-reloading:

```java
config.autoReload(cfg -> {
    plugin.getLogger().info("Config reloaded!");
    // cfg is the same Config object, already updated
});
```

Internally, it uses `WatchService` (java.nio). When the file on disk changes:
1. Pause 200ms (wait for the write to finish).
2. Debounce 500ms (skip repeated events from the OS).
3. Reload YAML on the main thread.
4. Call the callback.

---

## 18. Msg -- messages and localization

File: `api/message/Msg.java`

A message system with support for MiniMessage, placeholders, and multilingualism.

Initialization:

```java
Msg.init(plugin, "messages.yml");
// messages.yml:
//   prefix: "<gold>[Shop] "
//   shop.buy.success: "<green>You bought {item} for {price}!"
//   shop.buy.fail: "<red>Not enough money!"

Msg.addLanguage("ru", Config.of(plugin, "messages_ru.yml"));
```

Sending:

```java
Msg.key("shop.buy.success")
   .replace("item", "Diamond Sword")
   .replace("price", "$500")
   .send(player);

Msg.key("shop.buy.success").prefixed().send(player); // with prefix
Msg.key("welcome.title").sendTitle(player);           // as a title
Msg.key("balance").sendActionBar(player);             // as an actionbar

Msg.of("<red>Custom message!").send(player);          // without a config
```

Multilingualism: the system checks `player.locale()`, looks for a translation in the corresponding language file, and if it's not found, takes it from the default one.

---

## 19. Tasks -- task scheduler

File: `api/task/Tasks.java`

A wrapper around the Bukkit Scheduler:

```java
Tasks.sync().run(() -> player.sendMessage("hi"));           // on the main thread
Tasks.async().run(() -> loadFromDB());                      // in an async thread
Tasks.sync().delay(20).run(() -> ...);                      // after 1 second
Tasks.sync().delay(10).repeat(20).run(() -> tick());        // after 0.5s, every second
Tasks.timer(20).run(() -> ...);                             // shorthand for repeat

// With access to BukkitTask (for self-cancellation):
Tasks.timer(20).run(task -> {
    if (done) task.cancel();
});
```

Async chain (see the AsyncChain section):

```java
Tasks.compute(() -> database.getBalance(uuid))
     .thenSync(balance -> player.sendMessage("Balance: " + balance));
```

---

## 20. AsyncChain -- asynchronous chains

File: `api/thread/AsyncChain.java`

A safe chain of async-to-sync computations. The developer doesn't have to think about threads.

Basic usage:

```java
Tasks.compute(() -> heavyDatabaseQuery())     // executed async
     .thenSync(result -> useResult(result));  // the result is processed sync
```

Chain:

```java
Tasks.compute(() -> loadFromDB(uuid))             // async
     .thenAsync(data -> enrichWithExternalAPI(data)) // async (another step)
     .thenSync(enriched -> applyToPlayer(enriched)); // sync
```

Error handling:

```java
Tasks.compute(() -> riskyOperation())
     .thenSync(result -> use(result))
     .onError(error -> player.sendMessage("Error: " + error.getMessage()));
```

Timeout:

```java
Tasks.compute(() -> slowExternalCall())
     .timeout(5, TimeUnit.SECONDS)
     .thenSync(result -> use(result))
     .onTimeout(() -> player.sendMessage("Timed out"));
```

Cancellation:

```java
AsyncChain<?> chain = Tasks.compute(() -> longOperation());
chain.cancel();
chain.isCancelled();
```

How it works: `compute()` creates an `AsyncChain`. `thenSync()` starts the execution: it wraps the `Supplier` in `Tasks.async().run()`, and upon receiving the result, it calls `Tasks.sync().run()` with the callback. On error, the `errorHandler` is called on the sync thread. For timeouts, an `ExecutorService` with `Future.get(timeout)` is used.

---

## 21. Async -- thread safety

File: `api/thread/Async.java`

Checks and utilities for thread safety:

```java
Async.isMainThread()     // true if on the main thread
Async.ensureSync()       // throws an exception if not on the main thread
Async.ensureAsync()      // throws an exception if on the main thread

Async.sync(() -> player.teleport(loc));   // guarantees execution on the main thread
Async.async(() -> loadFromDB());          // guarantees async

// Async -> sync callback:
Async.run(
    () -> loadFromDB(uuid),       // async
    data -> applyToPlayer(data)   // sync callback
);

// Blocking get of a value from the main thread from an async context:
ItemStack[] items = Async.syncGet(() -> player.getInventory().getContents());
```

---

## 22. Cooldowns -- cooldown system

File: `api/cooldown/Cooldowns.java`

A universal cooldown system for GUIs, commands, and any actions.

```java
// Check and set a cooldown (returns true if NOT on cooldown):
if (Cooldowns.of(player).key("shop.buy").seconds(5).check()) {
    // The action is performed, cooldown is set for 5 seconds
} else {
    long rem = Cooldowns.of(player).key("shop.buy").remaining();
}

// With a bypass permission:
Cooldowns.of(player).key("heal").seconds(10).bypass("admin.heal").check();

// Global cooldown (not tied to a player):
Cooldowns.global().key("world-event").minutes(30).check();

// Manual control:
Cooldowns.of(player).key("pvp").set(30, TimeUnit.SECONDS);
Cooldowns.of(player).key("pvp").clear();
```

Internally: A `ConcurrentHashMap<String, Long>` stores the key `"scope:key"` -> expiration time in milliseconds. `check()` compares it with `System.currentTimeMillis()`.

---

## 23. Sessions -- in-memory player data

Files: `api/session/Session.java`, `api/session/Sessions.java`

Data that exists while the player is online. It is deleted upon logout.

```java
// Join/quit hooks:
Sessions.onJoin(ctx -> {
    ctx.session().set("login-time", System.currentTimeMillis());
    States.load(ctx.player(), PlayerData.class, data -> { ... });
});

Sessions.onQuit((player, session) -> {
    long online = System.currentTimeMillis() - session.getLong("login-time");
});

// Working with a session:
Session session = Sessions.of(player);
session.set("coins", 100);
session.set("vip", true);

int coins = session.getInt("coins");
boolean vip = session.getBool("vip");
String name = session.getString("name", "Unknown");
```

`Session` supports: `getString`, `getInt`, `getDouble`, `getLong`, `getBool`, `get<T>`, `has`, `set`, `remove`, `clear`, `all`.

When a player quits, the following are automatically called:
1.  All quit handlers
2.  `ReactiveBinding.destroyAll(player)`
3.  `GuiInspector.clearPlayer(player)`
4.  `States.unloadAll(player)` (saving + unloading from cache)

---

## 24. Events -- fluent listeners

File: `api/event/Events.java`

Convenient registration of Bukkit listeners:

```java
// Basic listener:
Events.listen(PlayerJoinEvent.class, e -> e.getPlayer().sendMessage("Hi!"))
      .register(plugin);

// With a filter:
Events.listen(PlayerMoveEvent.class, e -> handleMove(e))
      .filter(e -> e.getPlayer().getWorld().getName().equals("arena"))
      .register(plugin);

// With priority:
Events.listen(EntityDamageEvent.class, e -> { ... })
      .priority(EventPriority.HIGH)
      .ignoreCancelled()
      .register(plugin);

// Auto-remove after N calls:
Events.listen(BlockBreakEvent.class, e -> { ... })
      .expireAfter(10)
      .register(plugin);

// Only for one player (auto-removes on quit):
Events.listen(PlayerMoveEvent.class, e -> track(e))
      .forPlayer(player)
      .register(plugin);

// Unregister all plugin listeners:
Events.unregisterAll(plugin);
```

---

## 25. Bus -- event bus

File: `api/event/Bus.java`

A lightweight pub/sub for inter-plugin communication. Any class can be an event.

```java
// Defining an event (any class):
record PlayerLevelUp(Player player, int newLevel) {}

// Subscribing:
Bus.subscribe(PlayerLevelUp.class, event -> {
    event.player().sendMessage("Level " + event.newLevel() + "!");
});

// Subscribing with an owner (for cleanup):
Bus.subscribe(PlayerLevelUp.class, event -> { ... }, myPlugin);

// Publishing:
Bus.publish(new PlayerLevelUp(player, 10));

// Cleaning up:
Bus.unsubscribeAll(myPlugin);
```

---

## 26. Services -- service registry

File: `api/service/Services.java`

A global registry for inter-plugin service exchange.

```java
// Provider plugin:
Services.provide(Economy.class, new VaultEconomy());
Services.provide(Database.class, "mysql", new MySQLDb());
Services.provideLazy(HeavyService.class, HeavyService::new);

// Consumer plugin:
Economy eco = Services.get(Economy.class);
Database db = Services.get(Database.class, "mysql");

if (Services.has(Economy.class)) { ... }

// Waiting for registration (if the provider loads later):
Services.onProvide(Economy.class, eco -> {
    // called immediately if already registered,
    // or when it gets registered
});
```

When `provide()` is called, the service is also automatically registered in the `ServiceContainer` to support `@Inject`.

---

## 27. ServiceContainer -- dependency injection

File: `api/di/ServiceContainer.java`

BSLib's internal DI container.

```java
// Registration:
container.register(Economy.class, new VaultEconomy());
container.register(Database.class, "mysql", new MySQLDb());
container.registerLazy(HeavyService.class, HeavyService::new);

// Retrieval:
Economy eco = container.get(Economy.class);
Database db = container.get(Database.class, "mysql");

// Injection into an object:
container.inject(myObject); // fills all @Inject fields
```

`@Inject` annotation on fields:

```java
public class ShopCommands {
    @Inject Economy economy;
    @Inject("mysql") Database db;
}
```

When `inject()` is called, the container iterates over all fields of the object (including superclasses), looks for `@Inject`, finds the service by the field's type and the name from the annotation, and sets it via reflection. If not found by the exact key, it searches by type using `isInstance()`.

---

## 28. Features -- feature flags

File: `api/feature/Features.java`

Hot-enabling/disabling features via config or at runtime.

```java
// Initialization:
Features.init(plugin, "features.yml");
// features.yml:
//   new-shop: true
//   pvp-arena: false
//   beta-gui: true

// Checking:
if (Features.isEnabled("new-shop")) { ... }
if (Features.isDisabled("pvp-arena")) { ... }

// Toggling at runtime:
Features.enable("pvp-arena");
Features.disable("new-shop");
Features.toggle("beta-gui");

// Resetting to the value from the config:
Features.reset("pvp-arena");

// Subscribing to changes:
Features.onChange("new-shop", enabled -> {
    if (enabled) startShop(); else stopShop();
});
```

The config is automatically reloaded when the file changes. A runtime override has priority over the config.

---

## 29. Interact -- interaction handling

File: `api/interaction/Interact.java`

Handling clicks on items in hand:

```java
// Right-click with a stick:
Interact.onRightClick()
    .with(Material.STICK)
    .handle(ctx -> ctx.player().sendMessage("Magic wand!"))
    .register(plugin);

// Left-click with a permission:
Interact.onLeftClick()
    .with(Material.BLAZE_ROD)
    .permission("wand.fire")
    .handle(ctx -> fireball(ctx.player()))
    .register(plugin);

// Any click with a filter:
Interact.onClick()
    .filter(ctx -> ctx.player().isSneaking())
    .handle(ctx -> { ... })
    .register(plugin);

// Do not cancel the default behavior:
Interact.onRightClick()
    .with(Material.COMPASS)
    .allowDefault()
    .handle(ctx -> { ... })
    .register(plugin);
```

By default, the event is canceled (`cancelEvent = true`). The `allowDefault()` method disables cancellation.

---

## 30. Modules -- module system

Files: `api/module/Module.java`, `api/module/ModuleManager.java`

Modules are independent functional blocks that can be enabled/disabled.

```java
public class ScoreboardModule implements Module {
    @Override
    public String getId() { return "scoreboard"; }

    @Override
    public String getName() { return "Scoreboard System"; }

    @Override
    public String[] getDependencies() { return new String[]{"reactive"}; }

    @Override
    public void onEnable(Plugin plugin, ServiceContainer container) {
        container.register(ScoreboardManager.class, new ScoreboardManagerImpl());
    }

    @Override
    public void onDisable() { ... }
}

// Registration:
registerModule(new ScoreboardModule());
```

`ModuleManager` performs a topological sort based on dependencies. If module A depends on B, then B is enabled first. Cyclic dependencies are detected and logged. When disabling, modules are disabled in the reverse order.

---

## 31. Placeholders -- substitutions

Files: `api/placeholder/Placeholders.java`, `api/placeholder/PlaceholderRegistry.java`

A substitution system that replaces `{key}` in texts with values.

```java
// Registration:
Placeholders.register("coins", player -> String.valueOf(getCoins(player)));
Placeholders.register("rank", player -> getRank(player));

// Application:
String text = Placeholders.apply(player, "You have {coins} coins, rank: {rank}");

// Automatic integration via Reactive:
coins.asPlaceholder("coins");
// Now {coins} always returns the current value of the Reactive
```

Placeholders are automatically applied in `Item.build(player)` and `Msg`.

---

## 32. Animation -- menu animation

Files: `api/animation/Animation.java`, `api/animation/Frame.java`

Frame-by-frame animation of items in menu slots.

```java
Animation anim = Animation.of(
    new Frame(Item.of(Material.RED_WOOL).name("1").build(), 10),   // 10 ticks
    new Frame(Item.of(Material.YELLOW_WOOL).name("2").build(), 10),
    new Frame(Item.of(Material.GREEN_WOOL).name("3").build(), 10)
);
// Looping animation (by default)

Animation once = Animation.once(
    new Frame(item1, 5),
    new Frame(item2, 5)
);
// Plays once

Button.of(item).animate(anim);
```

`Frame.duration` is the frame duration in ticks (20 ticks = 1 second).
`GuiManager` calls `tickAnimations()` every 2 ticks, checks the time of each frame, and switches the item in the slot.

---

## 33. Debug -- debugging

File: `api/debug/Debug.java`

A debugging and profiling system.

```java
Debug.enable();
Debug.disable();
Debug.toggle();

// Measure execution time:
Debug.trackTime("shop-update", () -> updateShop());
// In the report: "shop-update: 0.42ms avg (calls: 100, max: 1.23ms)"

// Manual measurement:
long start = Debug.startTiming();
doSomething();
Debug.endTiming("operation", start);

// Report (to chat or console):
Debug.report(sender);
```

The report contains: memory usage, TPS, player count, plugin count, listener count, world and entity count, all timings, and thread information.

---

## 34. GuiInspector -- GUI inspector

File: `api/debug/GuiInspector.java`

A developer mode for real-time GUI debugging.

```java
// Enable for a player:
GuiInspector.enable(player);
GuiInspector.toggle(player);

// Or a command:
// /bslib dev
```

When the mode is enabled, clicking on any menu slot does NOT execute the button handler, but instead shows debug information:

```
Menu: ShopMenu
Size: 3 rows (27 slots)
Slot: 13 (row 1, col 4)
Buttons: 9 registered
Type: Dynamic
Reactive: Yes (auto-updates)
Cancel click: Yes
Render time: 0.042ms
Total renders: 847
Updates/sec: 10.0
Avg render: 0.038ms
Policies: [NO_SHIFT, NO_DRAG]
```

Render statistics are collected in `MenuViewImpl.refreshDynamicSlots()` -- each button re-render records the time in `GuiInspector.recordRender()`. This recording only happens if at least one player is in dev mode (no overhead for regular players).

Cleanup on player quit is automatic.

---

## 35. Live Reload -- reloading without a restart

Implemented in: `api/FrameworkPlugin.java` (liveReload, hardReload), `paper/BSLibPlugin.java` (command).

Two modes:

**Live reload** (`liveReload()`):
1.  Reloads all configs
2.  Re-injects services into the plugin and all managed objects
3.  Calls `@OnReload` on all managed objects
4.  Tries to update open menus

**Hard reload** (`hardReload()`):
1.  Calls `@OnDisable` on all objects
2.  Unregisters all listeners (`HandlerList.unregisterAll`)
3.  Clears `Events` and `Bus` for this plugin
4.  Clears the list of managed objects
5.  Reloads configs
6.  Re-injects services
7.  If `@AutoScan` is present, re-scans the JAR
8.  Calls `enable()`
9.  Calls `@OnEnable` on all objects
10. Updates open menus

Hard reload is effectively a plugin restart without a server `/reload`.

---

## 36. /bslib commands

```
/bslib                       -- help
/bslib debug                 -- system report (permission: bslib.debug)
/bslib dev                   -- enable/disable GUI Inspector (permission: bslib.dev)
/bslib reload <plugin>       -- live reload a plugin (permission: bslib.reload)
/bslib reload hard <plugin>  -- hard reload a plugin (permission: bslib.reload)
/bslib plugins               -- list all FrameworkPlugins (permission: bslib.debug)
```

Tab completion works: it suggests subcommands based on permissions and `FrameworkPlugin` names for reload.

---

## BSLib Initialization Order

On server startup, `BSLibPlugin.onEnable()` executes:

1.  `ServiceContainer` -- creation of the DI container
2.  `Tasks.init` -- initialization of the scheduler
3.  `Async.init` -- initialization of thread safety
4.  `GuiManager` -- creation and registration of the GUI system
5.  `Placeholders` -- creation of the placeholder registry
6.  `CommandRegistryFactory` -- command factory
7.  `ModuleManager` -- module manager
8.  `Sessions.init` -- registration of join/quit listeners
9.  `Interact.init` -- registration of the interaction listener
10. Registration of core services in the container

On shutdown, `BSLibPlugin.onDisable()`:

1.  Disables all modules
2.  Stops the GUI refresh task
3.  Clears: `Services`, `Sessions`, `Bus`, `Events`, `Cooldowns`, `Features`, `Interact`, `ReactiveBinding`, `States`, `GuiInspector`, `Debug`, `Msg`, `ServiceContainer`

---

## Full Plugin Example

```java
// === Main Class ===
@AutoScan
public final class ShopPlugin extends FrameworkPlugin {
    @Override
    protected void enable() {
        States.register(this, PlayerData.class);
        Msg.init(this, "messages.yml");
    }
}

// === Player Data ===
@State("shop-data")
public class PlayerData {
    @StateKey UUID uuid;
    Reactive<Integer> coins = Reactive.of(0);
    Reactive<Integer> purchases = Reactive.of(0);
}

// === Commands ===
@Command(value = "shop", description = "Shop system")
public class ShopCommands {
    @Inject Economy economy;

    @Subcommand("open")
    @PlayerOnly
    public void open(Player sender) {
        PlayerData data = States.of(sender, PlayerData.class);
        openShopMenu(sender, data);
    }

    private void openShopMenu(Player player, PlayerData data) {
        Reactive<Integer> page = Reactive.of(0);

        ReactiveMenu.create("<gold>Shop", 6)
            .render(ctx -> {
                ctx.button(4)
                   .item(Material.GOLD_INGOT)
                   .text("Balance: " + data.coins.get())
                   .done();

                // Items
                List<ShopItem> items = getItems();
                int offset = page.get() * 27;
                for (int i = 0; i < 27 && offset + i < items.size(); i++) {
                    int idx = offset + i;
                    ShopItem item = items.get(idx);
                    ctx.button(18 + i)
                       .item(item.material())
                       .text(item.name() + " - " + item.price())
                       .onClick(e -> {
                           if (data.coins.get() >= item.price()) {
                               data.coins.add(-item.price());
                               data.purchases.increment();
                               e.player().getInventory().addItem(item.toItemStack());
                               Msg.key("shop.buy.success")
                                  .replace("item", item.name())
                                  .send(e.player());
                           } else {
                               Msg.key("shop.buy.fail").send(e.player());
                           }
                       });
                }

                // Navigation
                if (page.get() > 0)
                    ctx.button(45).item(Material.ARROW).text("Previous")
                       .onClick(e -> page.decrement());
                if ((page.get() + 1) * 27 < getItems().size())
                    ctx.button(53).item(Material.ARROW).text("Next")
                       .onClick(e -> page.increment());

                ctx.border(Material.BLACK_STAINED_GLASS_PANE);
            })
            .bind(data.coins, page)
            .secure()
            .open(player);
    }
}

// === Listener ===
public class ShopListener implements Listener {
    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        States.load(event.getPlayer(), PlayerData.class, data -> {
            ReactiveBinding.actionbar(event.getPlayer())
                .text(data.coins.map(c -> "<gold>" + c + " coins"))
                .build(BSLibPlugin.getInstance());
        });
    }
}
```

In this example:
- `ShopPlugin` is completely empty thanks to `@AutoScan`
- `PlayerData` is automatically saved/loaded with dirty tracking
- `ShopCommands` is automatically found and registered
- `ShopListener` is automatically found and registered
- The GUI is declarative and updates reactively
- The ActionBar automatically updates when `coins` changes
- Everything is cleaned up automatically on disable
