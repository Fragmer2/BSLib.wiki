# BSLib: Полная документация

**BSLib** — это комплексный фреймворк для разработки плагинов Bukkit/Spigot/Paper, который упрощает и автоматизирует большинство рутинных задач, позволяя сосредоточиться на логике плагина, а не на шаблонном коде.

---

## Быстрый справочник

| Модуль | Основной класс | Назначение |
| :--- | :--- | :--- |
| Точка входа | `FrameworkPlugin` + `@AutoScan` | Базовый класс плагина с автосканированием |
| Модули | `ModuleRegistry`, `BSModule` | Расширяемая модульная архитектура |
| Данные | `@State`, `States` | Сохранение данных игроков и сервера |
| Сессии | `Sessions`, `Session` | Временные данные игрока (в памяти) |
| GUI | `LayoutMenu`, `Button`, `ClickContext` | Создание интерактивных меню |
| Сообщения | `Msg` | Форматирование и отправка сообщений |
| Кулдауны | `Cooldowns` | Ограничение частоты действий |
| Асинхронность | `Tasks`, `AsyncChain`, `Async` | Безопасная работа с потоками |
| Реактивность | `Reactive`, `ReactiveList`, `ReactiveMap` | Отслеживание изменений значений |
| Шина событий | `Bus` | Внутренние события между модулями |
| Плейсхолдеры | `Placeholders` | Подстановка переменных в текст |
| DI | `@Service`, `@Inject`, `ServiceContainer` | Внедрение зависимостей |

---

## 1. Установка и базовая настройка

Поскольку BSLib является встраиваемой библиотекой, добавьте исходные файлы из архива `BSLib.zip` в ваш проект. Все классы находятся в пакете `io.github.fragmer2.bslib.api`.

**`plugin.yml`:**

```yaml
name: MyAwesomePlugin
version: 1.0
main: com.myplugin.MyAwesomePlugin
api-version: 1.18
depends: [BSLib]
```

**Главный класс плагина:**

```java
package com.myplugin;

import io.github.fragmer2.bslib.api.FrameworkPlugin;
import io.github.fragmer2.bslib.api.lifecycle.AutoScan;

@AutoScan
public final class MyAwesomePlugin extends FrameworkPlugin {
    // Пусто! @AutoScan сделает всё за вас.
}
```

---

## 2. `FrameworkPlugin` и `@AutoScan`

`FrameworkPlugin` — это замена стандартного `JavaPlugin`. Аннотация `@AutoScan` автоматически сканирует все классы вашего плагина и регистрирует их по следующим правилам:

| Что ищет | Условие | Действие |
| :--- | :--- | :--- |
| Команды | Аннотация `@Command` | Регистрирует в Bukkit |
| Слушатели | `implements Listener` или `@EventListener` | Регистрирует в Bukkit |
| Сервисы | Аннотация `@Service` | Помещает в DI-контейнер |
| Состояния | Аннотация `@State` | Регистрирует в `States` |

Для ручного управления переопределите методы `enable()` и `disable()`:

```java
public class MyPlugin extends FrameworkPlugin {
    @Override
    protected void enable() {
        registerListener(new MyListener());
        registerCommands(new MyCommand());
    }
}
```

### Аннотации жизненного цикла

Вместо переопределения `onEnable()` и `onDisable()` используйте аннотации на методах в любом управляемом классе:

```java
@Service
public class MyService {
    @OnEnable
    public void startup() { /* вызывается при старте */ }

    @OnDisable
    public void shutdown() { /* вызывается при остановке */ }

    @OnReload
    public void reload() { /* вызывается при /bslib reload */ }
}
```

---

## 3. Модульная система

BSLib построен на модульной архитектуре. Единственный файл для регистрации новых модулей — `module/ModuleRegistry.java`. Добавление модуля требует ровно одной строки.

**`module/ModuleRegistry.java`:**

```java
static {
    // Каждая строка — это один модуль
    modules.add(CommandsModule::new);
    modules.add(GuiModule::new);
    // Добавьте свой модуль здесь:
    modules.add(MyNewModule::new);
}
```

### Создание модуля

Унаследуйтесь от `AbstractModule` (рекомендуется) или реализуйте `BSModule` напрямую.

```java
public class ScoreboardModule extends AbstractModule {

    @Override
    public String getId() { return "my-scoreboard"; }

    @Override
    public String getName() { return "Scoreboard Module"; }

    // Зависимости загружаются раньше этого модуля
    @Override
    public String[] getDependencies() {
        return new String[]{ "bslib-states" };
    }

    @Override
    public void onEnable(ModuleContext context) {
        super.onEnable(context);
        // Регистрируем сервис в DI-контейнере
        context.container().register(ScoreboardManager.class, new ScoreboardManagerImpl());
        // Регистрируем слушатель событий
        registerListeners(new ScoreboardListener());
    }

    @Override
    public void onDisable() {
        // Очистка ресурсов
    }
}
```

---

## 4. Сохранение данных (`@State`)

Система состояний обеспечивает полный цикл сохранения данных: асинхронная запись на диск, кэширование в памяти, отслеживание изменений и автосохранение.

### Создание класса данных

```java
@State("player-data")          // Имя папки для хранения файлов
public class PlayerData {
    public final Reactive<Integer> coins = Reactive.of(0);
    public final Reactive<Integer> level = Reactive.of(1);
    public final Reactive<String>  rank  = Reactive.of("default");
    public List<String> unlockedKits = new ArrayList<>();
}
```

### Работа с данными игрока

```java
// Получить данные (из кэша или создать новые)
PlayerData data = States.of(player, PlayerData.class);
data.coins.set(data.coins.get() + 100);

// Загрузить с диска асинхронно, получить результат на главном потоке
States.load(player, PlayerData.class, d -> {
    player.sendMessage("Ваш баланс: " + d.coins.get());
});

// Сохранить вручную
States.save(player, PlayerData.class);

// Выгрузить из памяти (сохранить + удалить из кэша)
States.unload(player, PlayerData.class);
```

### Глобальные состояния (без привязки к игроку)

```java
@State("server-config")
public class ServerConfig {
    public Reactive<Integer> maxPlayersPerTeam = Reactive.of(5);
}

// Получить глобальное состояние
ServerConfig cfg = States.get(plugin, ServerConfig.class);
cfg.maxPlayersPerTeam.set(10);
```

### Параметры аннотации `@State`

| Параметр | Тип | По умолчанию | Описание |
| :--- | :--- | :--- | :--- |
| `value` | `String` | — | Имя папки для хранения (обязательно) |
| `autosaveSeconds` | `int` | `300` | Интервал автосохранения в секундах. `0` — отключить |
| `backend` | `Backend` | `YAML` | Формат хранения: `YAML` или `JSON` |

---

## 5. Сессии (`Sessions`)

`Session` хранит временные данные игрока только в памяти — они удаляются при выходе. `Sessions` также управляет автозагрузкой `@State` классов.

```java
// Автозагрузка PlayerData при входе и выгрузка при выходе
Sessions.autoLoad(plugin, PlayerData.class);

// Временные данные сессии
Session session = Sessions.of(player);
session.set("editing_sign", true);
session.set("selected_kit", "warrior");

boolean isEditing = session.getBool("editing_sign");
String kit = session.getString("selected_kit", "default");

// Удалить конкретный ключ
session.remove("editing_sign");
```

---

## 6. Меню и GUI

### `LayoutMenu`

`LayoutMenu` строит инвентарь по строковому шаблону. Каждый символ — это слот. Точка (`.`) и пробел означают пустой слот.

```java
public class ShopMenu extends LayoutMenu {
    public ShopMenu() {
        super("Магазин", 3,
            "#########",
            "#A.B.C.D#",
            "#########"
        );
    }

    @Override
    protected void setupLayout() {
        // Заполнить все '#' серым стеклом
        fill('#', Material.GRAY_STAINED_GLASS_PANE);

        // Привязать кнопки к символам
        bind('A', Button.of(new ItemStack(Material.DIAMOND))
            .click(c -> buyItem(c.player(), "diamond")));

        bind('B', Button.of(new ItemStack(Material.EMERALD))
            .click(c -> buyItem(c.player(), "emerald")));
    }
}

// Открытие меню
new ShopMenu().open(player);
```

### Методы `LayoutMenu`

| Метод | Описание |
| :--- | :--- |
| `bind(char, Button)` | Привязать символ к кнопке |
| `fill(char, Material)` | Заполнить все слоты символа материалом |
| `fill(char, ItemStack)` | Заполнить все слоты символа предметом |
| `updateBind(char, Button)` | Обновить кнопку и перерисовать меню |
| `slotOf(char)` | Получить первый слот символа |
| `slotsOf(char)` | Получить все слоты символа |

### `Button`

```java
// Статическая кнопка
Button.of(item).click(c -> { ... });

// Динамическая кнопка (перерисовывается при обновлении меню)
Button.dynamic(view -> Item.of(Material.DIAMOND).name("Монеты: " + coins.get()))
      .bind(coins);   // Автообновление при изменении coins

// Кнопка с командой
Button.of(item).command("spawn").closeOnClick();

// Кнопка с консольной командой
Button.of(item).consoleCommand("give " + player.getName() + " diamond 1");
```

### `ClickContext`

```java
Button.of(item).click(c -> {
    Player player   = c.player();
    int    slot     = c.getSlot();
    ClickType type  = c.getClickType();

    if (c.isLeftClick())       { /* ... */ }
    if (c.isRightClick())      { /* ... */ }
    if (c.isShiftClick())      { /* ... */ }
    if (c.isShiftLeftClick())  { /* ... */ }
    if (c.isShiftRightClick()) { /* ... */ }
    if (c.isMiddleClick())     { /* ... */ }
    if (c.isDoubleClick())     { /* ... */ }

    c.close(); // Закрыть меню
});
```

---

## 7. Сообщения (`Msg`)

`Msg` поддерживает MiniMessage-форматирование, плейсхолдеры и цепочечный API.

```java
// Простой текст (поддерживает MiniMessage)
Msg.text("<green>Привет, <gold>" + player.getName() + "</gold>!</green>").send(player);

// С плейсхолдерами
Msg.text("У вас <gold>{coins}</gold> монет.")
   .placeholder("coins", data.coins.get())
   .send(player);

// С префиксом плагина
Msg.text("Команда выполнена успешно.").prefixed().send(player);

// Из файла локализации
Msg.key("messages.welcome").send(player);

// Широковещательное сообщение
Msg.text("<red>Сервер перезагрузится через 5 минут!").broadcast();
```

---

## 8. Кулдауны (`Cooldowns`)

Универсальная система кулдаунов с поддержкой прав для обхода.

```java
// Базовая проверка
if (Cooldowns.of(player).key("heal").seconds(30).check()) {
    player.setHealth(20.0);
    player.sendMessage("Вы восстановили здоровье!");
} else {
    long rem = Cooldowns.of(player).key("heal").remaining();
    player.sendMessage("Подождите ещё " + rem + " секунд.");
}

// С обходом по праву
Cooldowns.of(player).key("teleport").seconds(10)
         .bypass("myplugin.tp.nocooldown").check();

// Глобальный кулдаун (не привязан к игроку)
if (Cooldowns.global().key("world_boss").minutes(60).check()) {
    spawnWorldBoss();
}

// Ручное управление
Cooldowns.of(player).key("pvp").set(30, TimeUnit.SECONDS);
Cooldowns.of(player).key("pvp").clear();
```

---

## 9. Асинхронность (`Tasks`, `AsyncChain`, `Async`)

### `Tasks.compute()` — асинхронная цепочка

```java
// Загрузить из БД → обработать → показать игроку
Tasks.compute(() -> database.loadStats(player.getUniqueId()))
     .thenSync(stats -> {
         // Этот блок выполняется на главном потоке
         player.sendMessage("Ваш счёт: " + stats.score());
         updateScoreboard(player, stats);
     })
     .onError(e -> player.sendMessage("Ошибка загрузки данных."));

// Цепочка: async → async → sync
Tasks.compute(() -> fetchFromApi(url))
     .thenAsync(raw -> parseJson(raw))
     .thenSync(data -> applyToPlayer(player, data));

// С таймаутом
Tasks.compute(() -> slowOperation())
     .timeout(5, TimeUnit.SECONDS)
     .thenSync(result -> use(result))
     .onTimeout(() -> player.sendMessage("Превышено время ожидания."));
```

### Утилиты `Async`

```java
// Выполнить на главном потоке (откуда угодно)
Async.sync(() -> player.teleport(spawnLocation));

// Выполнить асинхронно
Async.async(() -> heavyDatabaseOperation());

// Проверки потока
Async.ensureSync();  // Выбросит исключение если не главный поток
Async.ensureAsync(); // Выбросит исключение если главный поток
boolean isMain = Async.isMainThread();
```

---

## 10. Реактивное программирование (`Reactive`)

`Reactive<T>` — обёртка над значением с отслеживанием изменений. Является основой для автоматического обновления GUI.

```java
// Создание
Reactive<Integer> coins = Reactive.of(0);

// Чтение и запись
int current = coins.get();
coins.set(current + 100);

// Подписка на изменения
coins.onChange(newValue -> {
    player.sendMessage("Баланс изменился: " + newValue);
});

// Привязка к кнопке GUI (автообновление)
Button.dynamic(view -> Item.of(Material.GOLD_INGOT).name("Монеты: " + coins.get()))
      .bind(coins);
```

### `ReactiveList<T>`

```java
ReactiveList<String> friends = new ReactiveList<>();
friends.add("Steve");
friends.remove("Alex");

// Привязка к кнопке
Button.dynamic(view -> Item.of(Material.PAPER).name("Друзья: " + friends.size()))
      .bind(friends);
```

### `ReactiveMap<K, V>`

```java
ReactiveMap<String, Integer> scores = new ReactiveMap<>();
scores.put("Steve", 100);
scores.remove("Alex");

Button.dynamic(view -> Item.of(Material.MAP).name("Счёт: " + scores.size()))
      .bind(scores);
```

---

## 11. Шина событий (`Bus`)

`Bus` — внутренняя шина событий для слабосвязанного общения между модулями плагина.

```java
// 1. Объявить событие (Java record — самый лаконичный способ)
public record PlayerRankupEvent(Player player, String oldRank, String newRank) {}

// 2. Опубликовать событие
Bus.publish(new PlayerRankupEvent(player, "default", "VIP"));

// 3. Подписаться на событие
Bus.subscribe(PlayerRankupEvent.class, event -> {
    event.player().sendMessage("Поздравляем с рангом " + event.newRank() + "!");
    giveRankRewards(event.player(), event.newRank());
});

// Отписаться от всех событий плагина при выключении
Bus.unsubscribeAll(plugin);
```

---

## 12. Плейсхолдеры (`Placeholders`)

Встроенная система плейсхолдеров в формате `{ключ}`. Работает без PlaceholderAPI, но может быть с ним интегрирована.

```java
// Статический плейсхолдер
Placeholders.register("server_name", () -> "MyServer");

// Динамический (для каждого игрока)
Placeholders.register("player_level", player -> String.valueOf(getLevel(player)));

// Привязка Reactive-значения
Reactive<Integer> coins = data.coins;
Placeholders.asPlaceholder("coins", coins);

// Per-player Reactive
Placeholders.asPlaceholder("coins", p -> States.of(p, PlayerData.class).coins);

// Применение
String result = Placeholders.apply(player, "Сервер: {server_name}, монеты: {coins}");

// Применение без игрока (только статические плейсхолдеры)
String result = Placeholders.apply("Добро пожаловать на {server_name}!");
```

---

## 13. Внедрение зависимостей (DI)

BSLib содержит лёгкий DI-контейнер, который позволяет избавиться от статических полей и синглтонов.

```java
// 1. Объявить сервис
@Service
public class DatabaseService {
    public PlayerStats loadStats(UUID uuid) { ... }
}

// 2. Внедрить в любой управляемый класс
@Command(name = "stats")
public class StatsCommand {
    @Inject
    private DatabaseService db;

    @Subcommand
    public void showStats(Player player) {
        Tasks.compute(() -> db.loadStats(player.getUniqueId()))
             .thenSync(stats -> player.sendMessage("Ваш счёт: " + stats.score()));
    }
}
```

Ручная регистрация и получение:

```java
ServiceContainer container = BSLib.getContainer();

// Регистрация
container.register(Economy.class, new VaultEconomy());
container.registerLazy(HeavyService.class, () -> new HeavyService());

// Получение
Economy eco = container.get(Economy.class);

// Проверка наличия
boolean hasEco = container.has(Economy.class);
```

---

## 14. Полный пример плагина

Ниже приведён пример минимального, но полнофункционального плагина, использующего все ключевые возможности BSLib.

```java
// --- Главный класс ---
@AutoScan
public final class ExamplePlugin extends FrameworkPlugin {}


// --- Данные игрока ---
@State("player-data")
public class PlayerData {
    public final Reactive<Integer> coins = Reactive.of(0);
    public final Reactive<String>  rank  = Reactive.of("default");
}


// --- Сервис ---
@Service
public class EconomyService {
    @OnEnable
    public void init() {
        Sessions.autoLoad(BSLib.getPlugin(), PlayerData.class);
        Placeholders.asPlaceholder("coins", p -> States.of(p, PlayerData.class).coins);
    }

    public void addCoins(Player player, int amount) {
        PlayerData data = States.of(player, PlayerData.class);
        data.coins.set(data.coins.get() + amount);
    }
}


// --- Команда ---
@Command(name = "coins", description = "Управление монетами")
public class CoinsCommand {
    @Inject
    private EconomyService economy;

    @Subcommand
    public void balance(Player player) {
        PlayerData data = States.of(player, PlayerData.class);
        Msg.text("Ваш баланс: <gold>{coins}</gold> монет.")
           .placeholder("coins", data.coins.get())
           .prefixed().send(player);
    }

    @Subcommand
    @Permission("coins.give")
    public void give(Player sender, Player target, int amount) {
        if (Cooldowns.of(sender).key("coins.give").seconds(5).check()) {
            economy.addCoins(target, amount);
            Msg.text("Выдано " + amount + " монет игроку " + target.getName()).send(sender);
        }
    }
}


// --- Меню ---
public class WalletMenu extends LayoutMenu {
    private final PlayerData data;

    public WalletMenu(Player player) {
        super("Кошелёк", 3,
            "#########",
            "####C####",
            "#########"
        );
        this.data = States.of(player, PlayerData.class);
    }

    @Override
    protected void setupLayout() {
        fill('#', Material.GRAY_STAINED_GLASS_PANE);
        bind('C', Button.dynamic(view ->
            new ItemStack(Material.GOLD_INGOT))
            .bind(data.coins)
        );
    }
}
```
