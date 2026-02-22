# GUI Framework Documentation

BSLib offers two powerful ways to create inventory GUIs: traditional `Menu` and modern `ReactiveMenu`.

## 1. Traditional `Menu`

Extend the `Menu` class and define buttons in the `setup()` method. This is a familiar, imperative style.

```java
public class SimpleMenu extends Menu {

    public SimpleMenu() {
        super("My Simple Menu", 3);
    }

    @Override
    protected void setup() {
        setButton(13, Button.of(Material.DIAMOND)
            .name("<green>Click Me!</green>")
            .lore("This is a simple button.")
            .onClick(ctx -> {
                ctx.player().sendMessage("You clicked the diamond!");
                ctx.close();
            }));
    }
}
```

### LayoutMenu

For menus with a fixed layout, `LayoutMenu` allows you to design your GUI using a character map.

```java
public class ShopLayout extends LayoutMenu {
    public ShopLayout() {
        super("Shop", 3,
            " XXXXXXX ",
            " X ABC X ",
            " XXXXXXX "
        );
    }

    @Override
    protected void setupLayout() {
        bind(\'X\', Button.of(Material.GRAY_STAINED_GLASS_PANE));
        bind(\'A\', Button.of(Material.DIAMOND_SWORD).name("Sword"));
        bind(\'B\', Button.of(Material.SHIELD).name("Shield"));
        bind(\'C\', Button.of(Material.POTION).name("Potion"));
    }
}
```

## 2. Reactive `ReactiveMenu`

This is the recommended approach for modern, state-driven GUIs. Instead of manually updating the GUI, you define a `render` function that describes the GUI based on the current state. The GUI automatically re-renders when the state changes.

### Example: A Simple Counter

```java
// 1. Define your state
Reactive<Integer> counter = Reactive.of(0);

// 2. Create the menu
ReactiveMenu.create("Counter", 3)
    .render(ctx -> {
        // This render function is re-run whenever `counter` changes
        ctx.button(13)
           .item(Material.EMERALD)
           .text("<yellow>Count: " + counter.get()) // Display the current count
           .onClick(e -> counter.increment()); // Increment the count on click

        ctx.button(22)
           .item(Material.REDSTONE)
           .text("<red>Reset")
           .onClick(e -> counter.set(0));
    })
    .bind(counter) // IMPORTANT: Bind the state to the menu
    .build()
    .open(player);
```

When the player clicks the emerald, `counter.increment()` is called. This changes the state, which automatically triggers a re-render of the menu, and the item text updates to "Count: 1". No manual update calls are needed.

This declarative approach simplifies complex GUIs, prevents synchronization bugs, and makes your code easier to reason about.
