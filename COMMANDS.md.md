# Command Framework Documentation

The BSLib command framework provides a powerful, annotation-based system for creating player and console commands.

## Basic Command

To create a command, annotate a class with `@Command` and methods with `@Subcommand`.

```java
@Command(name = "myshop", permission = "myshop.use", description = "Main shop command")
public class ShopCommand {

    @Subcommand(description = "View the shop")
    public void view(Player player) {
        // Logic to open the shop menu
        new ShopMenu().open(player);
    }

    @Subcommand(name = "buy", description = "Buy an item")
    public void buy(Player player, String item, int amount) {
        player.sendMessage("You bought " + amount + " of " + item);
    }
}
```

BSLib automatically handles:
- Registration
- Permissions
- Subcommand routing
- Argument parsing (including type conversion)
- Player/console sender validation (`@PlayerOnly`)

## Tab Completion

Tab completion is supported out-of-the-box for subcommands. For custom argument completion, use the `@TabComplete` annotation.

```java
@Subcommand(name = "buy", description = "Buy an item")
public void buy(Player player,
                @TabComplete(type = TabType.STATIC, args = {"sword", "shield", "potion"}) String item,
                int amount) {
    // ...
}
```

## Optional Arguments & Defaults

Use the `@Optional` annotation to mark arguments that are not required. You can also provide a default value.

```java
@Subcommand(name = "teleport")
public void teleport(Player player, Player target, @Optional("world") String worldName) {
    // ...
}
```
