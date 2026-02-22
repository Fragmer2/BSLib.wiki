---

# Документация BSLib API

## Введение

BSLib — это современный фреймворк для разработки плагинов под Paper, предоставляющий богатый набор инструментов для ускорения и упрощения разработки. Основные концепции:

- **Реактивное программирование** – автоматическое обновление UI при изменении данных.
- **Инверсия управления (Dependency Injection)** – управление сервисами и зависимостями через аннотации.
- **Декларативные команды и GUI** – минимум кода для создания сложных интерфейсов.
- **Управление состоянием** – удобное сохранение и загрузка данных плагина.
- **Асинхронные операции** – безопасная работа с потоками.

**Требования:**
- Java 17 или выше
- Paper 1.20+
- Подключение плагина BSLib в `plugin.yml` (`depend: [BSLib]`)

## Подключение

### Maven

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.Fragmer2.BSLib</groupId>
        <artifactId>bslib-api</artifactId>
        <version>последний-коммит</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

### Gradle

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.Fragmer2.BSLib:bslib-api:последний-коммит'
}
```

## Основные модули

### 1. FrameworkPlugin и жизненный цикл

Главный класс плагина должен наследовать `FrameworkPlugin`. Он автоматически управляет DI, командами, слушателями и конфигурацией.

```java
import io.github.fragmer2.bslib.api.FrameworkPlugin;
import io.github.fragmer2.bslib.api.lifecycle.AutoScan;

@AutoScan
public class MyPlugin extends FrameworkPlugin {
    // Всё остальное автоматически
}
```

**Методы для переопределения (все необязательны):**
- `protected void enable()` – вызывается при включении (до инжекции).
- `protected void disable()` – при выключении.

**Аннотации жизненного цикла:**
- `@OnEnable` – метод будет вызван после инжекции.
- `@OnDisable` – при выключении.
- `@OnReload` – при перезагрузке (например, через `/bslib reload`).

**Пример:**

```java
@AutoScan
public class MyPlugin extends FrameworkPlugin {

    @OnEnable
    public void onStart() {
        getLogger().info("Плагин запущен!");
    }

    @OnReload
    public void onReload() {
        getLogger().info("Плагин перезагружен!");
    }
}
```

### 2. Dependency Injection (DI)

Аннотации:
- `@Inject` – для полей, которые нужно автоматически заполнить.
- `@Service` – класс, помеченный этой аннотацией, автоматически регистрируется в контейнере.

**Пример сервиса:**

```java
import io.github.fragmer2.bslib.api.di.Service;

@Service
public class EconomyService {
    public double getBalance(Player player) {
        return 100.0;
    }
}
```

**Использование в команде или другом сервисе:**

```java
import io.github.fragmer2.bslib.api.di.Inject;

public class MyCommands {
    @Inject
    private EconomyService economy;

    // ...
}
```

**ServiceContainer** – низкоуровневый доступ к контейнеру (обычно не нужен).

### 3. Командная система

Аннотации для создания команд:

| Аннотация | Применение | Описание |
|-----------|------------|----------|
| `@Command` | Класс или метод | Определяет главную команду или подкоманду (на методе). |
| `@Subcommand` | Метод | Подкоманда внутри класса, помеченного `@Command`. |
| `@Arg` | Параметр метода | Аргумент команды. Можно указать `defaultValue`. |
| `@Optional` | Параметр | Аргумент необязателен. |
| `@JoinArgs` | Параметр | Объединяет все оставшиеся аргументы в одну строку. |
| `@PlayerOnly` | Метод | Команда только для игроков. |
| `@ConsoleOnly` | Метод | Только для консоли. |
| `@Permission` | Класс или метод | Требуемое право. |
| `@Cooldown` | Метод | Кулдаун для команды. |
| `@TabComplete` | Параметр | Автодополнение для аргумента. |

**Пример класса с командами:**

```java
import io.github.fragmer2.bslib.api.command.*;

@Command(value = "shop", description = "Магазин")
public class ShopCommands {

    @Subcommand(value = "buy", description = "Купить предмет")
    @PlayerOnly
    @Cooldown(value = 5, bypassPermission = "shop.bypass")
    public void buy(Player sender,
                    @Arg("item") @TabComplete(TabType.MATERIALS) String item,
                    @Arg(value = "amount", defaultValue = "1") int amount) {
        sender.sendMessage("Вы купили " + amount + " " + item);
    }

    @Subcommand("sell")
    @Permission("shop.sell")
    public void sell(Player sender, @JoinArgs String items) {
        // /shop sell diamond sword 5 → items = "diamond sword 5"
    }
}
```

**TabComplete** – можно указать тип из `TabType` или свой список `suggest`.

### 4. GUI (меню)

Три уровня абстракции: `Menu` (ручное), `LayoutMenu` (по шаблону), `ReactiveMenu` (реактивное).

#### 4.1. Menu (базовое)

```java
import io.github.fragmer2.bslib.api.menu.Menu;
import io.github.fragmer2.bslib.api.button.Button;
import io.github.fragmer2.bslib.api.item.Item;
import org.bukkit.Material;

public class MyMenu extends Menu {
    public MyMenu() {
        super("Заголовок", 3); // 3 строки
    }

    @Override
    protected void setup() {
        Button button = Button.of(Item.of(Material.DIAMOND).name("Алмаз").build())
                .click(ctx -> ctx.player().sendMessage("Кликнул!"));
        setButton(13, button);
    }
}
```

Открытие: `new MyMenu().open(player);`

#### 4.2. LayoutMenu (шаблон)

```java
import io.github.fragmer2.bslib.api.menu.LayoutMenu;
import io.github.fragmer2.bslib.api.button.Button;
import io.github.fragmer2.bslib.api.item.Item;
import org.bukkit.Material;

public class MyLayoutMenu extends LayoutMenu {
    public MyLayoutMenu() {
        super("Меню", 3,
            "#########",
            "#.A.B.C.#",
            "#########"
        );
    }

    @Override
    protected void setupLayout() {
        bind('#', Button.of(Item.of(Material.GRAY_STAINED_GLASS_PANE).name(" ").build()));
        bind('A', Button.of(Item.of(Material.APPLE).build()));
        bind('B', Button.of(Item.of(Material.BREAD).build()));
        bind('C', Button.of(Item.of(Material.COOKED_BEEF).build()));
    }
}
```

#### 4.3. ReactiveMenu (декларативное, реактивное)

```java
import io.github.fragmer2.bslib.api.menu.ReactiveMenu;
import io.github.fragmer2.bslib.api.reactive.Reactive;
import io.github.fragmer2.bslib.api.item.Item;
import org.bukkit.Material;

Reactive<Integer> counter = Reactive.of(0);

ReactiveMenu.create("Счётчик", 3)
    .bind(counter) // перерендер при изменении counter
    .render(ctx -> {
        ctx.button(13)
            .item(Item.of(Material.CLOCK)
                .name("§eСчёт: " + counter.get())
                .build())
            .onClick(e -> counter.update(c -> c + 1));
    })
    .build()
    .open(player);
```

**Методы `RenderContext`:**
- `button(int slot)` – построитель кнопки.
- `fill(Material)` / `fill(ItemStack)` – заполнить пустые слоты.
- `border(Material)` – рамка.
- `row(int row, Button)` – установить целый ряд.

**ButtonBuilder:**
- `item(ItemStack)` – задать предмет.
- `item(Material)` – задать материал (будет создан простой предмет).
- `text(String)` – имя предмета.
- `lore(String...)` – описание.
- `onClick(Consumer<ClickContext>)` – обработчик.
- `closeOnClick()` – закрыть меню при клике.
- `command(String)` – выполнить команду от имени игрока.

### 5. Реактивные значения (Reactive)

Основные классы: `Reactive<T>`, `ReactiveList<T>`, `ReactiveMap<K, V>`.

**Создание:**
```java
Reactive<Integer> coins = Reactive.of(100);
ReactiveList<String> messages = ReactiveList.empty();
ReactiveMap<String, Double> stats = ReactiveMap.empty();
```

**Методы `Reactive`:**
- `get()` – получить значение.
- `set(T)` – установить новое (уведомляет слушателей).
- `update(Function<T,T>)` – атомарное обновление.
- `onChange(BiConsumer<T,T>)` – подписка на изменение (старое, новое).
- `onSet(Consumer<T>)` – подписка на установку.
- `map(Function<T,R>)` – создать производное реактивное значение.
- `asPlaceholder(String)` – зарегистрировать как плейсхолдер (для PlaceholderAPI).

**Пример:**

```java
coins.onChange((oldVal, newVal) -> {
    player.sendMessage("Баланс изменился: " + newVal);
});
```

### 6. Управление состоянием (State)

Позволяет сохранять данные объектов в YAML/JSON с автоматической загрузкой и сохранением.

**Аннотации:**
- `@State("folder")` – класс является сохраняемым.
- `@StateKey` – поле, являющееся уникальным ключом (например, UUID игрока).

**Пример:**

```java
import io.github.fragmer2.bslib.api.state.State;
import io.github.fragmer2.bslib.api.state.StateKey;
import io.github.fragmer2.bslib.api.reactive.Reactive;

@State("player-data")
public class PlayerData {
    @StateKey
    private UUID uuid;

    public Reactive<Integer> coins = Reactive.of(0);
    public long lastLogin;
}
```

**Регистрация (в `enable`):**
```java
States.register(this, PlayerData.class);
```

**Использование:**
```java
PlayerData data = States.of(player, PlayerData.class);
data.coins.set(500); // автоматически будет сохранено
```

**Асинхронная загрузка:**
```java
States.load(player, PlayerData.class, loadedData -> {
    player.sendMessage("Монет: " + loadedData.coins.get());
});
```

**Сохранение:** `States.save(player, PlayerData.class);`

**Сессии:** `Sessions` автоматически загружает и выгружает данные при входе/выходе.

### 7. Сообщения и локализация (Msg)

Позволяет отправлять форматированные сообщения с поддержкой плейсхолдеров и языков.

**Инициализация в `enable`:**
```java
Msg.init(this, "messages.yml");
```

**Файл `messages.yml`:**
```yaml
prefix: "<gray>[Server]</gray> "
hello: "<green>Привет, {player}!</green>"
```

**Отправка:**
```java
Msg.key("hello")
   .replace("player", player.getName())
   .prefixed()
   .send(player);
```

**Методы `MessageBuilder`:**
- `replace(String, String)` – замена `{...}`.
- `prefixed()` – добавить префикс.
- `send(CommandSender)` – отправить.
- `sendTitle(Player)` – отправить как тайтл.
- `sendActionBar(Player)` – отправить в action bar.
- `broadcast()` – отправить всем.

**Поддержка языков:**
```java
Msg.addLanguage("ru", Config.of(plugin, "messages_ru.yml"));
```

### 8. Асинхронные задачи (Tasks, AsyncChain)

#### Tasks – простой шедулер

```java
import io.github.fragmer2.bslib.api.task.Tasks;

// Задача на главном потоке через 20 тиков
Tasks.sync().delay(20).run(() -> player.sendMessage("Привет"));

// Асинхронная повторяющаяся задача
Tasks.async().delay(20).repeat(40).run(() -> heavyCalculation());

// Задача с доступом к BukkitTask
Tasks.timer(20).run(task -> {
    if (condition) task.cancel();
});
```

#### AsyncChain – цепочка асинхронных операций

```java
Tasks.compute(() -> heavyDatabaseQuery())
    .thenSync(result -> player.sendMessage("Результат: " + result))
    .onError(e -> player.sendMessage("Ошибка: " + e.getMessage()))
    .timeout(5, TimeUnit.SECONDS)
    .onTimeout(() -> player.sendMessage("Тайм-аут"));
```

**Методы `AsyncChain`:**
- `thenSync(Consumer<T>)` – обработать результат на главном потоке.
- `thenAsync(Function<T,R>)` – продолжить асинхронно.
- `onError(Consumer<Throwable>)` – обработка ошибки.
- `timeout(long, TimeUnit)` – установить тайм-аут.
- `onTimeout(Runnable)` – обработчик тайм-аута.
- `cancel()` – отменить цепочку.

### 9. Утилиты для потоков (Async)

Проверка и безопасный запуск на нужном потоке.

```java
import io.github.fragmer2.bslib.api.thread.Async;

Async.ensureSync(); // выбросит исключение, если не на главном
Async.sync(() -> player.teleport(loc)); // выполнить на главном
Async.async(() -> fileIO()); // выполнить асинхронно
Async.syncGet(() -> player.getInventory().getContents()); // получить значение с главного (блокирует)
```

### 10. Кулдауны (Cooldowns)

```java
import io.github.fragmer2.bslib.api.cooldown.Cooldowns;

if (Cooldowns.of(player).key("heal").seconds(30).bypass("admin.heal").check()) {
    player.setHealth(20);
} else {
    long rem = Cooldowns.of(player).key("heal").remaining();
    player.sendMessage("Подождите " + rem + " сек.");
}
```

**Глобальные кулдауны:**
```java
Cooldowns.global().key("event").minutes(5).check();
```

### 11. События и шина (Events, Bus)

#### Events – удобные слушатели с автоочисткой

```java
import io.github.fragmer2.bslib.api.event.Events;

Events.listen(PlayerJoinEvent.class, e -> {
    e.getPlayer().sendMessage("Добро пожаловать!");
})
.filter(e -> !e.getPlayer().hasPermission("vip"))
.expireAfter(10) // отписаться после 10 вызовов
.register(this);
```

#### Bus – лёгкая шина событий

```java
import io.github.fragmer2.bslib.api.event.Bus;

// Подписка
Bus.subscribe(MyCustomEvent.class, event -> {
    // обработка
}, this);

// Публикация
Bus.publish(new MyCustomEvent(data));
```

### 12. Фичи (Features) – флаги возможностей

Позволяет включать/выключать функции плагина на лету.

**Инициализация:**
```java
Features.init(this, "features.yml");
```

**Файл `features.yml`:**
```yaml
new-shop: true
pvp-arena: false
```

**Проверка:**
```java
if (Features.isEnabled("new-shop")) {
    // ...
}
```

**Изменение в рантайме:**
```java
Features.enable("pvp-arena");
Features.disable("new-shop");
```

**Слушатель изменений:**
```java
Features.onChange("new-shop", enabled -> {
    if (enabled) startShop(); else stopShop();
});
```

### 13. Взаимодействие (Interact) – обработка кликов предметами

```java
import io.github.fragmer2.bslib.api.interaction.Interact;

Interact.onRightClick()
    .with(Material.STICK)
    .permission("magic.use")
    .handle(ctx -> {
        ctx.player().sendMessage("Вы использовали палочку!");
        ctx.cancel();
    })
    .register(this);
```

### 14. Сессии игроков (Sessions)

Хранилище временных данных для игрока.

```java
import io.github.fragmer2.bslib.api.session.Sessions;
import io.github.fragmer2.bslib.api.session.Session;

Session session = Sessions.of(player);
session.set("coins", 100);
int coins = session.getInt("coins");
```

**Обработчики входа/выхода:**
```java
Sessions.onJoin(ctx -> {
    ctx.session().set("joinTime", System.currentTimeMillis());
});
Sessions.onQuit((player, session) -> {
    saveData(session);
});
```

### 15. Предметы (Item, Items)

Удобный билдер для `ItemStack`.

```java
import io.github.fragmer2.bslib.api.item.Item;

ItemStack sword = Item.of(Material.DIAMOND_SWORD)
    .name("§bЛегендарный меч")
    .lore("§7Сила", "§7+5 урона")
    .enchant(Enchantment.DAMAGE_ALL, 5)
    .glow()
    .unbreakable()
    .build();
```

**Сериализация предметов:**
```java
String data = Items.serialize(itemStack);
ItemStack restored = Items.deserialize(data);
```

### 16. Отладка (Debug, GuiInspector)

#### Debug – общая информация

```java
Debug.enable();
Debug.report(sender); // отправить отчёт
```

#### GuiInspector – инспектор GUI

```java
// Включение для игрока (например, по команде)
GuiInspector.toggle(player);
// При клике на кнопку в меню будет показана отладочная информация
```

### 17. Модули (Module, ModuleManager)

Позволяет организовать код плагина в независимые модули.

```java
public class MyModule implements Module {
    @Override public String getId() { return "my-module"; }
    @Override public void onEnable(Plugin plugin, ServiceContainer container) {
        // регистрация сервисов и т.д.
    }
}
```

Регистрация:
```java
BSLib.getModuleManager().register(new MyModule());
BSLib.getModuleManager().enableAll();
```

## Полный пример плагина

Ниже приведён пример, объединяющий многие возможности BSLib.

```java
@AutoScan
public class DemoPlugin extends FrameworkPlugin {

    @Inject
    private EconomyService economy;

    private final Reactive<Integer> online = Reactive.of(0);

    @Override
    protected void enable() {
        config("config.yml");
        online.set(Bukkit.getOnlinePlayers().size());

        // Автоматическое обновление онлайн-счётчика
        Bukkit.getPluginManager().registerEvents(new Listener() {
            @EventHandler
            public void onJoin(PlayerJoinEvent e) { online.set(Bukkit.getOnlinePlayers().size()); }
            @EventHandler
            public void onQuit(PlayerQuitEvent e) { online.set(Bukkit.getOnlinePlayers().size()); }
        }, this);

        Msg.init(this, "messages.yml");
        Features.init(this, "features.yml");
    }

    @OnEnable
    public void afterDi() {
        getLogger().info("Economy service loaded: " + (economy != null));
    }
}

@Service
public class EconomyService {
    public double getBalance(Player p) { return 100.0; }
}

@Command("demo")
public class DemoCommands {
    @Inject private EconomyService economy;

    @Subcommand("balance")
    @PlayerOnly
    public void balance(Player sender) {
        double bal = economy.getBalance(sender);
        Msg.key("balance").replace("amount", bal).send(sender);
    }

    @Subcommand("menu")
    @PlayerOnly
    public void menu(Player sender) {
        Reactive<Integer> counter = Reactive.of(0);
        ReactiveMenu.create("Демо меню", 3)
            .bind(counter)
            .render(ctx -> {
                ctx.button(13)
                    .item(Item.of(Material.CLOCK).name("§eСчёт: " + counter.get()).build())
                    .onClick(e -> counter.update(c -> c + 1));
            })
            .build()
            .open(sender);
    }
}
```

## Заключение

BSLib предоставляет мощный и гибкий инструментарий для создания современных плагинов под Paper. Использование описанных модулей позволит вам писать чистый, поддерживаемый код с минимальным количеством шаблонного кода.

За дальнейшими примерами и обновлениями обращайтесь к исходному коду и wiki проекта.