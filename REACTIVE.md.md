# Reactive State Documentation

The reactive system is the heart of BSLib, enabling you to build dynamic, event-driven plugins with minimal boilerplate. It consists of `Reactive<T>`, `ReactiveList<T>`, and `ReactiveMap<K, V>`.

## `Reactive<T>`

A `Reactive<T>` is an observable wrapper around a single value. You can get its value, set a new one, and listen for changes.

```java
// Create a reactive value
Reactive<Integer> coins = Reactive.of(100);

// Get the value
int currentCoins = coins.get(); // -> 100

// Set a new value (this triggers listeners)
coins.set(200);

// Listen for changes
coins.onChange((oldValue, newValue) -> {
    System.out.println("Coins changed from " + oldValue + " to " + newValue);
});

// Atomically update the value
coins.update(c -> c + 50);
```

### Derived Reactives

You can create new reactives that are derived from others using `map` and `combine`.

```java
Reactive<Integer> level = Reactive.of(10);
Reactive<String> rank = Reactive.of("Gold");

// Mapped reactive
Reactive<String> levelDisplay = level.map(l -> "<aqua>Level: " + l);
// levelDisplay will automatically update when `level` changes

// Combined reactive
Reactive<String> playerInfo = Reactive.combine(rank, level,
    (r, l) -> "<yellow>[" + r + "] <white>Level " + l);
// playerInfo will update when either `rank` or `level` changes
```

## `ReactiveList<T>` and `ReactiveMap<K, V>`

These are observable collections. Any modification (add, remove, set, etc.) will trigger their `onChange` listeners, making them perfect for dynamic lists in GUIs or other components.

```java
ReactiveList<String> partyMembers = ReactiveList.of("Steve");

partyMembers.onChange(list -> {
    System.out.println("Party updated: " + list);
});

partyMembers.add("Alex"); // -> "Party updated: [Steve, Alex]"
```

## Integration

The true power of the reactive system comes from its integration with other BSLib modules:

- **`ReactiveMenu`**: GUIs automatically re-render when bound reactive state changes.
- **`ReactiveBinding`**: Scoreboards, BossBars, and ActionBars can be directly bound to reactive values.
- **`@State` Engine**: `Reactive` fields in your state classes are automatically saved and loaded.
- **Placeholders**: Create dynamic placeholders that always show the current value of a reactive.

```java
// Bind a reactive to a placeholder
coins.asPlaceholder("player_coins");

// Now, using {player_coins} in Msg or Item names will always display the current coin value.
Msg.key("shop.balance").send(player); // e.g., "Your balance: 250 coins"
```
