# State Persistence Documentation

BSLib's state engine provides a simple yet powerful way to persist data. By annotating a class with `@State`, you enable automatic serialization, caching, and lifecycle management.

## Creating a State Class

A state class is a simple POJO (Plain Old Java Object). Mark it with `@State` and identify the unique key field with `@StateKey`.

```java
@State(value = "player-data", autosaveSeconds = 300, backend = State.Backend.YAML)
public class PlayerData {

    @StateKey
    private UUID uuid;

    // Reactive fields are automatically handled
    public final Reactive<Integer> coins = Reactive.of(0);
    public final Reactive<Integer> level = Reactive.of(1);

    // Primitives, Collections, and Maps are also supported
    public long lastLogin = System.currentTimeMillis();
    public List<String> knownIPs = new ArrayList<>();

    // A no-arg constructor is required
    public PlayerData() {}

    public UUID getUuid() {
        return uuid;
    }
}
```

**Features**:
- **`@State`**: Defines the storage folder (`state/player-data/`), autosave interval, and backend (YAML or JSON).
- **`@StateKey`**: Marks the field used as the filename (e.g., `<uuid>.yml`).
- **Automatic Serialization**: Handles primitives, `String`, `List`, `Map`, and even `Reactive` fields.

## Registering and Using State

First, register your state class with BSLib, usually in your `onEnable` method.

```java
// In your main plugin class
@Override
public void onEnable() {
    BSLib.init(this);
    States.register(this, PlayerData.class);
}
```

Now you can easily access and modify player data. BSLib handles loading it into a cache on-demand and saving it automatically.

### Loading and Accessing Data

It's best practice to load player data on join and unload it on quit. The `Sessions` API is perfect for this.

```java
// In your main plugin class, during setup
Sessions.onJoin(ctx -> {
    // Asynchronously load the data. The callback runs on the main thread.
    States.load(ctx.player(), PlayerData.class, data -> {
        ctx.player().sendMessage("Welcome back! You have " + data.coins.get() + " coins.");
        data.lastLogin = System.currentTimeMillis();
    });
});

Sessions.onQuit((player, session) -> {
    // Automatically saves the latest data to disk and removes from cache
    States.unloadAll(player);
});
```

### Modifying Data

Once loaded, you can get the state object and modify it. The engine tracks changes and saves them during the next autosave cycle or when `unload` is called.

```java
public void giveCoins(Player player, int amount) {
    // Get the cached state object. This is instant.
    PlayerData data = States.of(player, PlayerData.class);
    data.coins.add(amount);
    player.sendMessage("You received " + amount + " coins!");
}
```

Because `coins` is a `Reactive` field, any GUI or Scoreboard bound to it will update automatically.
