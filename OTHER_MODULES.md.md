# Other Modules Documentation

BSLib includes several other utility modules to simplify common plugin development tasks.

## Message Localization (`Msg`)

A fluent API for sending formatted and localized messages to players.

**Setup (`messages.yml`)**:
```yaml
prefix: "<gray>[<gold>MyShop<gray>] "
shop:
  buy:
    success: "<green>You bought {item} for {price}!"
    fail: "<red>Not enough money!"
```

**Usage**:
```java
// Initialize in onEnable()
Msg.init(this, "messages.yml");

// Send a message
Msg.key("shop.buy.success")
   .replace("item", "Diamond Sword")
   .replace("price", "$500")
   .prefixed() // Adds the prefix from the config
   .send(player);
```

Supports MiniMessage formatting, placeholders, titles, and action bars.

## Cooldowns

A simple, universal cooldown manager.

```java
if (Cooldowns.of(player).key("teleport").seconds(30).bypass("myplugin.tp.bypass").check()) {
    // Action is allowed, and cooldown is now active
    player.teleport(target);
} else {
    // Action is on cooldown
    long remaining = Cooldowns.of(player).key("teleport").remaining();
    player.sendMessage("You must wait " + remaining + " seconds!");
}
```

## Async Tasks (`Tasks`)

A simplified scheduler for running code on different threads.

```java
// Run on main thread
Tasks.sync().run(() -> player.setHealth(20));

// Run asynchronously
Tasks.async().run(() -> db.savePlayerData(player));

// Run later
Tasks.sync().delay(100).run(() -> player.sendMessage("5 seconds have passed!"));

// Run a repeating task
BukkitTask myTask = Tasks.async().repeat(20).run(() -> System.out.println("Hello"));
myTask.cancel();

// Compute a value asynchronously and use it on the main thread
Tasks.compute(() -> db.getPlayerBalance(player.getUniqueId()))
     .thenSync(balance -> player.sendMessage("Your balance is: " + balance));
```

## Dependency Injection (`@Inject`, `@Service`)

BSLib provides a basic DI container for managing your own services.

```java
// 1. Define your service
@Service
public class EconomyManager {
    public int getBalance(Player player) { ... }
}

// 2. BSLib automatically scans and registers it (with @AutoScan)

// 3. Inject it into your commands or other classes
@Command(name = "balance")
public class BalanceCommand {

    @Inject
    private EconomyManager economy;

    @Subcommand
    public void check(Player player) {
        int balance = economy.getBalance(player);
        player.sendMessage("Balance: " + balance);
    }
}
```
