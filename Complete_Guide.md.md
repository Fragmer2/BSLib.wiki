# Полное руководство по BSLib

**BSLib** — это современный фреймворк для разработки плагинов на Paper, созданный для упрощения и ускорения процесса. Он предоставляет мощные, готовые к использованию модули для решения самых частых задач: создание команд, GUI, управление состоянием, асинхронные операции и многое другое.

Это руководство представляет собой полный обзор всех основных модулей библиотеки с примерами кода и правильными импортами.

## 1. Начало работы: `FrameworkPlugin`

Центральный элемент BSLib — это абстрактный класс `FrameworkPlugin`. Чтобы использовать библиотеку, ваш главный класс плагина должен наследовать его.

```java
// Главный класс вашего плагина: MyPlugin.java
package com.myplugin;

import io.github.fragmer2.bslib.api.FrameworkPlugin;

public class MyPlugin extends FrameworkPlugin {

    @Override
    protected void enable() {
        // Ваш код, который будет выполнен при включении плагина.
        // Все системы BSLib уже инициализированы.
        getLogger().info("MyPlugin включен!");

        // Пример: регистрация команды и слушателя событий
        registerCommands(new MyCommands());
        registerListener(new MyListeners());
    }

    @Override
    protected void disable() {
        // Ваш код для выключения плагина.
        getLogger().info("MyPlugin выключен.");
    }
}
```

**Важные импорты:**
- `io.github.fragmer2.bslib.api.FrameworkPlugin`

`FrameworkPlugin` автоматически инициализирует все подсистемы BSLib и предоставляет удобные методы-хелперы, такие как `registerCommands()` и `registerListener()`.

## 2. Команды: `@Command` и `@Subcommand`

Фреймворк команд BSLib позволяет создавать сложные, вложенные команды с помощью аннотаций, избавляя от необходимости вручную парсить аргументы и проверять права.

### Пример простого класса команд:

```java
// com/myplugin/MyCommands.java
package com.myplugin.commands;

import io.github.fragmer2.bslib.api.command.*;
import org.bukkit.entity.Player;

@Command(value = "myplugin", description = "Главная команда MyPlugin")
public class MyCommands {

    @Subcommand(value = "hello", description = "Отправляет приветствие")
    @Permission("myplugin.hello")
    @PlayerOnly
    public void sayHello(Player sender, @Arg("target") @Optional Player target) {
        Player finalTarget = (target == null) ? sender : target;
        finalTarget.sendMessage("Привет от MyPlugin!");
    }

    @Subcommand(value = "version", description = "Показывает версию плагина")
    public void showVersion(CommandSender sender) {
        sender.sendMessage("MyPlugin версия 1.0");
    }
}
```

### Основные аннотации и импорты:

| Аннотация | Пакет | Описание |
|---|---|---|
| `@Command` | `io.github.fragmer2.bslib.api.command` | Определяет основную команду или группу подкоманд. |
| `@Subcommand` | `io.github.fragmer2.bslib.api.command` | Определяет подкоманду внутри группы. |
| `@Arg` | `io.github.fragmer2.bslib.api.command` | Аннотирует параметр метода как аргумент команды. |
| `@Permission` | `io.github.fragmer2.bslib.api.command` | Задаёт право, необходимое для выполнения команды. |
| `@PlayerOnly` | `io.github.fragmer2.bslib.api.command` | Команду может выполнить только игрок. |
| `@ConsoleOnly` | `io.github.fragmer2.bslib.api.command` | Команду можно выполнить только из консоли. |
| `@Optional` | `io.github.fragmer2.bslib.api.command` | Делает аргумент необязательным. |
| `@JoinArgs` | `io.github.fragmer2.bslib.api.command` | Объединяет все оставшиеся аргументы в одну строку. |
| `@TabComplete` | `io.github.fragmer2.bslib.api.command` | Настраивает автодополнение для аргумента. |

## 3. GUI: `Menu`, `LayoutMenu` и `ReactiveMenu`

BSLib предлагает три способа создания GUI, от простого до очень мощного.

### 3.1. `Menu` (Программное меню)

Вы вручную расставляете кнопки по слотам.

```java
// com/myplugin/menus/SimpleMenu.java
package com.myplugin.menus;

import io.github.fragmer2.bslib.api.button.Button;
import io.github.fragmer2.bslib.api.item.Item;
import io.github.fragmer2.bslib.api.menu.Menu;
import org.bukkit.Material;
import org.bukkit.Sound;

public class SimpleMenu extends Menu {

    public SimpleMenu() {
        super("Простое меню", 3); // Название и 3 ряда
    }

    @Override
    protected void setup() {
        // Кнопка, которая закрывает меню при клике
        Button closeButton = Button.of(Item.of(Material.BARRIER).name("§cЗакрыть").build())
                .closeOnClick();

        // Кнопка, которая выполняет действие
        Button actionButton = Button.of(Item.of(Material.DIAMOND).name("§bНажми меня!").build())
                .click(ctx -> {
                    ctx.player().sendMessage("Вы нажали на алмаз!");
                    ctx.player().playSound(ctx.player().getLocation(), Sound.ENTITY_EXPERIENCE_ORB_PICKUP, 1f, 1f);
                    ctx.close();
                });

        setButton(13, actionButton); // В центр
        setButton(26, closeButton);  // Правый нижний угол
    }
}
```

### 3.2. `LayoutMenu` (Меню по шаблону)

Вы создаете текстовый шаблон, а затем привязываете кнопки к символам.

```java
// com/myplugin/menus/LayoutExampleMenu.java
package com.myplugin.menus;

import io.github.fragmer2.bslib.api.button.Button;
import io.github.fragmer2.bslib.api.item.Item;
import io.github.fragmer2.bslib.api.menu.LayoutMenu;
import org.bukkit.Material;

public class LayoutExampleMenu extends LayoutMenu {

    public LayoutExampleMenu() {
        super("Меню по шаблону", 5,
            "#########",
            "#A.B.C.#",
            "#.......#",
            "#...X...#",
            "#########"
        );
    }

    @Override
    protected void setupLayout() {
        bind("#", Button.of(Item.of(Material.GRAY_STAINED_GLASS_PANE).name(" ").build()));
        bind("A", Button.of(Item.of(Material.APPLE).build()));
        bind("B", Button.of(Item.of(Material.BREAD).build()));
        bind("C", Button.of(Item.of(Material.COOKED_BEEF).build()));
        bind("X", Button.of(Item.of(Material.BARRIER).name("§cЗакрыть").build()).closeOnClick());
    }
}
```

### 3.3. `ReactiveMenu` (Реактивное меню)

Самый продвинутый способ. GUI автоматически перерисовывается при изменении данных (`Reactive` объектов).

```java
// com/myplugin/menus/ReactiveExampleMenu.java
package com.myplugin.menus;

import io.github.fragmer2.bslib.api.menu.ReactiveMenu;
import io.github.fragmer2.bslib.api.reactive.Reactive;
import io.github.fragmer2.bslib.api.item.Item;
import org.bukkit.Material;
import org.bukkit.entity.Player;

public class ReactiveExampleMenu {

    private final Reactive<Integer> counter = Reactive.of(0);

    public void open(Player player) {
        ReactiveMenu.create("Реактивное меню", 3)
            .bind(counter) // Привязываем Reactive-переменную к меню
            .render(ctx -> {
                // Эта функция будет вызываться каждый раз, когда `counter` меняется

                // Кнопка, отображающая текущее значение счетчика
                ctx.button(13).item(
                    Item.of(Material.CLOCK)
                        .name("§eСчетчик: §f" + counter.get())
                        .lore("§7Нажми, чтобы увеличить")
                        .build()
                ).click(clickCtx -> {
                    counter.update(c -> c + 1); // Увеличиваем счетчик
                });

                // Кнопка сброса
                ctx.button(22).item(Item.of(Material.REDSTONE_BLOCK).name("§cСбросить").build())
                    .click(clickCtx -> counter.set(0));
            })
            .open(player);
    }
}
```

### Основные классы и импорты для GUI:

| Класс | Пакет | Описание |
|---|---|---|
| `Menu` | `io.github.fragmer2.bslib.api.menu` | Базовый класс для программных меню. |
| `LayoutMenu` | `io.github.fragmer2.bslib.api.menu` | Для создания меню на основе текстового шаблона. |
| `ReactiveMenu` | `io.github.fragmer2.bslib.api.menu` | Для создания декларативных, самообновляющихся меню. |
| `Button` | `io.github.fragmer2.bslib.api.button` | Представляет кликабельный элемент в меню. |
| `Item` | `io.github.fragmer2.bslib.api.item` | Удобный билдер для `ItemStack`. |
| `Reactive` | `io.github.fragmer2.bslib.api.reactive` | Обертка над значением, которая отслеживает изменения. |

## 4. Реактивное состояние: `Reactive<T>`

`Reactive<T>` — это сердце реактивной системы BSLib. Это обертка над переменной, которая позволяет вам "слушать" её изменения и реагировать на них.

```java
// Создание Reactive-переменных
import io.github.fragmer2.bslib.api.reactive.Reactive;

Reactive<String> playerName = Reactive.of("Steve");
Reactive<Integer> playerScore = Reactive.of(0);
Reactive<Boolean> isGodMode = Reactive.of(false);

// Получение значения
String name = playerName.get(); // "Steve"

// Установка нового значения (уведомит всех слушателей)
playerScore.set(100);

// Обновление значения на основе предыдущего
playerScore.update(score -> score + 50); // score станет 150

// Подписка на изменения
playerName.onChange((oldName, newName) -> {
    System.out.println("Имя игрока изменилось с " + oldName + " на " + newName);
});

// Изменение имени вызовет лямбду выше
playerName.set("Alex");
```

**Важные импорты:**
- `io.github.fragmer2.bslib.api.reactive.Reactive`
- `io.github.fragmer2.bslib.api.reactive.ReactiveList`
- `io.github.fragmer2.bslib.api.reactive.ReactiveMap`

`ReactiveList` и `ReactiveMap` — это специализированные версии для коллекций, которые также отслеживают изменения (добавление, удаление элементов).

## 5. Хранение данных: `@State` и `States`

Модуль `State` позволяет легко сохранять и загружать данные объектов (POJO) в файлы YAML или JSON.

### 1. Создайте класс данных

```java
// com/myplugin/data/PlayerData.java
package com.myplugin.data;

import io.github.fragmer2.bslib.api.state.State;
import io.github.fragmer2.bslib.api.state.StateKey;
import io.github.fragmer2.bslib.api.reactive.Reactive;

@State // Помечаем класс как сохраняемый
public class PlayerData {

    @StateKey // Поле, которое будет использоваться как имя файла (например, UUID игрока)
    private String uuid;

    public int level = 1;
    public double balance = 0.0;
    public Reactive<String> rank = Reactive.of("Default");

    // Обязателен пустой конструктор для десериализации
    public PlayerData() {}

    public PlayerData(String uuid) {
        this.uuid = uuid;
    }
}
```

### 2. Зарегистрируйте класс в `FrameworkPlugin`

```java
// В методе enable() вашего FrameworkPlugin
import com.myplugin.data.PlayerData;
import io.github.fragmer2.bslib.api.state.States;

States.register(this, PlayerData.class);
```

### 3. Используйте `States` для работы с данными

```java
import io.github.fragmer2.bslib.api.state.States;
import org.bukkit.entity.Player;

// Получить или создать объект данных для игрока (загружается из файла, если существует)
Player player = ...;
PlayerData data = States.of(player, PlayerData.class);

// Изменить данные
data.balance += 100;
data.rank.set("VIP");

// Сохранить изменения в файл (асинхронно)
States.save(player, PlayerData.class);

// Асинхронная загрузка с коллбэком
States.load(player, PlayerData.class, loadedData -> {
    player.sendMessage("Ваш баланс: " + loadedData.balance);
});
```

### Основные классы и импорты:

| Класс/Аннотация | Пакет | Описание |
|---|---|---|
| `@State` | `io.github.fragmer2.bslib.api.state` | Маркер для класса, данные которого нужно сохранять. |
| `@StateKey` | `io.github.fragmer2.bslib.api.state` | Помечает поле, которое будет использоваться как уникальный ключ (имя файла). |
| `States` | `io.github.fragmer2.bslib.api.state` | Статический фасад для всех операций с данными. |

## 6. Асинхронные задачи и потоки

BSLib предоставляет простые и безопасные обертки над Bukkit Scheduler.

### `Tasks` (Планировщик задач)

```java
import io.github.fragmer2.bslib.api.task.Tasks;
import java.util.concurrent.TimeUnit;

// Запустить задачу в основном потоке через 5 секунд
Tasks.sync().delay(100).run(() -> {
    System.out.println("Эта надпись появится через 5 секунд");
});

// Запустить повторяющуюся асинхронную задачу каждую минуту
Tasks.timer(1200) // 20 тиков/сек * 60 сек = 1200 тиков
    .async()
    .run(task -> {
        System.out.println("Прошла еще одна минута!");
        // task.cancel() для отмены
    });
```

### `Async` (Потокобезопасность)

Класс `Async` помогает избежать частых ошибок при работе с многопоточностью в Bukkit.

```java
import io.github.fragmer2.bslib.api.thread.Async;

// Выполнить тяжелую операцию в async потоке, а результат обработать в sync
Async.run(
    () -> {
        // Этот код выполняется асинхронно
        // Например, делаем запрос к базе данных
        return database.getPlayerRank(player.getUniqueId());
    },
    (rank) -> {
        // Этот код выполняется синхронно с результатом из async
        // Безопасно работаем с Bukkit API
        player.sendMessage("Ваш ранг: " + rank);
    }
);

// Убедиться, что код выполняется в нужном потоке
Async.ensureSync(); // Выбросит исключение, если мы не в основном потоке
```

### `AsyncChain` (Цепочки вызовов)

Для более сложных последовательностей асинхронных и синхронных операций.

```java
import io.github.fragmer2.bslib.api.thread.AsyncChain;

Tasks.compute(() -> database.getUserId(playerName)) // async
    .thenAsync(userId -> database.getUserBalance(userId)) // async
    .thenSync(balance -> player.sendMessage("Баланс: " + balance)) // sync
    .onError(error -> getLogger().severe("Ошибка получения баланса: " + error.getMessage()));
```

### Основные классы и импорты:

| Класс | Пакет | Описание |
|---|---|---|
| `Tasks` | `io.github.fragmer2.bslib.api.task` | Билдер для создания синхронных и асинхронных задач. |
| `Async` | `io.github.fragmer2.bslib.api.thread` | Утилиты для безопасной работы с потоками. |
| `AsyncChain` | `io.github.fragmer2.bslib.api.thread` | Для создания последовательных цепочек операций. |

---

## 7. Конфигурация: `Config`

Обёртка над стандартным `FileConfiguration` Bukkit с удобным Node API.

```java
import io.github.fragmer2.bslib.api.config.Config;

// В вашем FrameworkPlugin:
Config cfg = config("settings.yml"); // Создаёт/загружает plugins/MyPlugin/settings.yml

// Чтение значений через Node API
String serverName = cfg.node("server.name").asString("Default Server");
int maxPlayers   = cfg.node("server.max-players").asInt(100);
double spawnX    = cfg.node("spawn.x").asDouble();
boolean pvp      = cfg.node("pvp.enabled").asBool(true);
List<String> motd = cfg.node("motd").asList();

// Проверка наличия ключа
if (cfg.has("database.host")) {
    String host = cfg.node("database.host").asString();
}

// Перебор ключей секции
Set<String> warps = cfg.keys("warps"); // Все ключи внутри warps.*

// Перезагрузка конфигурации
cfg.reload();

// Авто-перезагрузка при изменении файла
cfg.autoReload(reloadedConfig -> {
    getLogger().info("Конфигурация перезагружена!");
});

// Сохранение
cfg.save();
```

**Импорт:** `io.github.fragmer2.bslib.api.config.Config`

---

## 8. Сообщения и локализация: `Msg`

Система сообщений с поддержкой MiniMessage, плейсхолдеров, префиксов, локализации и различных способов отправки.

### Настройка

```java
import io.github.fragmer2.bslib.api.message.Msg;

// В enable() вашего плагина:
Msg.init(this, "messages.yml");
Msg.setPrefix("§6[MyPlugin] ");
Msg.setDefaultLanguage("ru");

// Добавление дополнительных языков
Msg.addLanguage("en", config("messages_en.yml"));
```

### Отправка сообщений

```java
import io.github.fragmer2.bslib.api.message.Msg;
import org.bukkit.entity.Player;

Player player = ...;

// Из конфигурации по ключу
Msg.key("welcome").send(player);

// С заменой плейсхолдеров и префиксом
Msg.key("balance")
    .replace("{amount}", "1000")
    .replace("{currency}", "монет")
    .prefixed()
    .send(player);

// Произвольный текст
Msg.of("§aВы получили §f{item} §ax{count}!")
    .replace("{item}", "Алмаз")
    .replace("{count}", 5)
    .send(player);

// Title и ActionBar
Msg.key("level-up-title").sendTitle(player);
Msg.of("§eВы в зоне PvP!").sendActionBar(player);

// Broadcast всем игрокам
Msg.key("server-restart").prefixed().broadcast();
```

**Импорт:** `io.github.fragmer2.bslib.api.message.Msg`

---

## 9. Кулдауны: `Cooldowns`

Простой API для управления кулдаунами — для игроков или глобально.

```java
import io.github.fragmer2.bslib.api.cooldown.Cooldowns;
import org.bukkit.entity.Player;
import java.util.concurrent.TimeUnit;

Player player = ...;

// Проверить и установить кулдаун
boolean onCooldown = Cooldowns.of(player)
    .key("teleport")
    .seconds(30)
    .bypass("myplugin.cooldown.bypass") // Игроки с этим правом игнорируют кулдаун
    .check(); // Возвращает true, если кулдаун активен; если нет — ставит его

if (onCooldown) {
    long remaining = Cooldowns.of(player).key("teleport").remaining(TimeUnit.SECONDS);
    player.sendMessage("§cПодождите ещё " + remaining + " секунд!");
    return;
}

// Глобальный кулдаун (не привязан к игроку)
Cooldowns.global().key("world-event").minutes(10).check();

// Проверка без установки
boolean isCd = Cooldowns.isOnCooldown(player, "teleport");

// Очистка кулдаунов
Cooldowns.of(player).key("teleport").clear(); // Конкретный кулдаун
Cooldowns.clearPlayer(player);                // Все кулдауны игрока
Cooldowns.cleanup();                          // Удалить все истёкшие записи

// Автоматическая очистка каждые 5 минут
Cooldowns.startCleanupTask(this, 6000L); // 6000 тиков = 5 минут
```

**Импорт:** `io.github.fragmer2.bslib.api.cooldown.Cooldowns`

---

## 10. События: `Events` и `Bus`

### `Events` — Bukkit Event Builder

Удобный билдер для создания слушателей событий Bukkit с фильтрами, приоритетами и автоматическим истечением.

```java
import io.github.fragmer2.bslib.api.event.Events;
import org.bukkit.event.player.PlayerMoveEvent;
import org.bukkit.event.player.AsyncPlayerChatEvent;
import org.bukkit.event.EventPriority;

// Простой слушатель
Events.listen(PlayerMoveEvent.class, event -> {
    // Обработка движения
}).register(this);

// С фильтром, приоритетом и автоматическим удалением после 5 срабатываний
Events.listen(AsyncPlayerChatEvent.class, event -> {
    event.getPlayer().sendMessage("Вы написали: " + event.getMessage());
})
    .priority(EventPriority.HIGH)
    .ignoreCancelled()
    .filter(e -> e.getMessage().startsWith("!"))
    .expireAfter(5) // Удалится после 5 срабатываний
    .register(this);

// Слушатель только для конкретного игрока
Events.listen(PlayerMoveEvent.class, event -> {
    event.getPlayer().sendMessage("Вы двигаетесь!");
})
    .forPlayer(targetPlayer)
    .register(this);

// Ручное удаление слушателя
Events.ManagedListener<?> listener = Events.listen(PlayerMoveEvent.class, e -> {})
    .register(this);
listener.unregister(); // Удалить слушатель
```

### `Bus` — Внутренняя шина событий

Лёгкая шина событий для общения между модулями внутри плагина. Любой класс может быть событием.

```java
import io.github.fragmer2.bslib.api.event.Bus;

// Определяем свой класс-событие (любой POJO)
public class LevelUpEvent {
    public final Player player;
    public final int newLevel;
    public LevelUpEvent(Player player, int newLevel) {
        this.player = player;
        this.newLevel = newLevel;
    }
}

// Подписка на событие
Bus.Subscription<LevelUpEvent> sub = Bus.subscribe(LevelUpEvent.class, event -> {
    event.player.sendMessage("§aПоздравляем! Уровень " + event.newLevel + "!");
});

// Публикация события
Bus.publish(new LevelUpEvent(player, 10));

// Отписка
sub.cancel();

// Подписка с владельцем (для массовой отписки)
Bus.subscribe(LevelUpEvent.class, event -> { ... }, this);
Bus.unsubscribeAll(this); // Отписать все подписки этого владельца
```

**Импорты:**
- `io.github.fragmer2.bslib.api.event.Events`
- `io.github.fragmer2.bslib.api.event.Bus`

---

## 11. Сессии игроков: `Sessions`

Хранилище временных данных для каждого игрока, которое автоматически создаётся при входе и удаляется при выходе.

```java
import io.github.fragmer2.bslib.api.session.Sessions;
import io.github.fragmer2.bslib.api.session.Session;
import org.bukkit.entity.Player;

// Инициализация (в enable())
Sessions.init(this);

// Получение сессии игрока
Session session = Sessions.of(player);

// Сохранение данных в сессию
session.set("last-menu", "shop");
session.set("combo", 5);
session.set("in-combat", true);

// Чтение данных
String lastMenu = session.getString("last-menu");
int combo       = session.getInt("combo", 0);
boolean combat  = session.getBool("in-combat", false);

// Проверка наличия ключа
if (session.has("last-menu")) { ... }

// Удаление ключа
session.remove("combo");

// Очистка всей сессии
session.clear();

// Обработчики входа/выхода
Sessions.onJoin(ctx -> {
    ctx.session().set("join-time", System.currentTimeMillis());
    ctx.player().sendMessage("Добро пожаловать!");
});

Sessions.onQuit((player, session) -> {
    long joinTime = session.getLong("join-time");
    long playTime = System.currentTimeMillis() - joinTime;
    getLogger().info(player.getName() + " играл " + (playTime / 1000) + " секунд");
});
```

**Импорты:**
- `io.github.fragmer2.bslib.api.session.Sessions`
- `io.github.fragmer2.bslib.api.session.Session`

---

## 12. Сервис-локатор: `Services` и DI-контейнер

BSLib предоставляет два механизма для управления зависимостями: глобальный сервис-локатор `Services` и DI-контейнер с аннотацией `@Inject`.

### `Services` — Глобальный реестр сервисов

```java
import io.github.fragmer2.bslib.api.service.Services;

// Определяем интерфейс
public interface Economy {
    double getBalance(Player player);
    void deposit(Player player, double amount);
}

// Регистрируем реализацию
Services.provide(Economy.class, new VaultEconomy());

// Ленивая регистрация (создаётся при первом запросе)
Services.provideLazy(Economy.class, () -> new VaultEconomy());

// Именованные сервисы
Services.provide(Economy.class, "vault", new VaultEconomy());
Services.provide(Economy.class, "coins", new CoinsEconomy());

// Получение сервиса
Economy eco = Services.get(Economy.class);
Economy coins = Services.get(Economy.class, "coins");
Economy fallback = Services.getOrDefault(Economy.class, new DummyEconomy());

// Проверка наличия
if (Services.has(Economy.class)) { ... }

// Подписка на регистрацию (вызовется, когда сервис станет доступен)
Services.onProvide(Economy.class, eco -> {
    getLogger().info("Economy сервис зарегистрирован: " + eco.getClass().getName());
});

// Удаление сервиса
Services.remove(Economy.class);
```

### `@Inject` — Автоматическое внедрение зависимостей

```java
import io.github.fragmer2.bslib.api.di.Inject;
import io.github.fragmer2.bslib.api.di.Service;

// Помечаем класс как сервис для авто-регистрации
@Service
public class ShopManager {

    @Inject
    private Economy economy; // Будет автоматически внедрено из контейнера

    @Inject("mysql")
    private Database database; // Именованная инъекция

    public void buyItem(Player player, double price) {
        if (economy.getBalance(player) >= price) {
            economy.deposit(player, -price);
        }
    }
}
```

**Импорты:**
- `io.github.fragmer2.bslib.api.service.Services`
- `io.github.fragmer2.bslib.api.di.Inject`
- `io.github.fragmer2.bslib.api.di.Service`
- `io.github.fragmer2.bslib.api.di.ServiceContainer`

---

## 13. Плейсхолдеры: `Placeholders`

Регистрация и использование динамических плейсхолдеров, которые автоматически подставляются в `Item` и `Msg`.

```java
import io.github.fragmer2.bslib.api.placeholder.Placeholders;

// Регистрация кастомного плейсхолдера
Placeholders.register("rank", player -> {
    PlayerData data = States.of(player, PlayerData.class);
    return data.rank.get();
});

Placeholders.register("kills", player -> {
    return String.valueOf(getKills(player));
});

// Применение плейсхолдеров к строке
String text = Placeholders.apply(player, "Ранг: {rank}, Убийства: {kills}");
// Результат: "Ранг: VIP, Убийства: 42"

// Reactive как плейсхолдер (автоматически обновляется)
Reactive<Integer> serverOnline = Reactive.of(0);
serverOnline.asPlaceholder("online"); // Регистрирует {online}
```

Плейсхолдеры автоматически работают в `Item.name()`, `Item.lore()` и `Msg`.

**Импорт:** `io.github.fragmer2.bslib.api.placeholder.Placeholders`

---

## 14. Feature Flags: `Features`

Система для включения/отключения функций плагина через конфигурацию.

```java
import io.github.fragmer2.bslib.api.feature.Features;

// Инициализация (в enable())
Features.init(this, "features.yml");

// Проверка состояния
if (Features.isEnabled("double-xp")) {
    xp *= 2;
}

if (Features.isDisabled("pvp")) {
    event.setCancelled(true);
}

// Программное управление
Features.enable("double-xp");
Features.disable("pvp");
Features.toggle("maintenance");

// Подписка на изменения
Features.onChange("maintenance", enabled -> {
    if (enabled) {
        Bukkit.broadcastMessage("§cСервер переходит в режим обслуживания!");
    }
});

// Сброс к значениям из конфигурации
Features.reset("double-xp");
Features.resetAll();
```

### Пример файла `features.yml`:

```yaml
double-xp: false
pvp: true
maintenance: false
new-shop: true
```

**Импорт:** `io.github.fragmer2.bslib.api.feature.Features`

---

## 15. Взаимодействие с предметами: `Interact`

Регистрация обработчиков правого/левого клика по предметам.

```java
import io.github.fragmer2.bslib.api.interaction.Interact;
import org.bukkit.Material;

// Инициализация (в enable())
Interact.init(this);

// Правый клик компасом
Interact.onRightClick()
    .with(Material.COMPASS)
    .permission("myplugin.compass")
    .handle(ctx -> {
        ctx.player().sendMessage("§aВы использовали компас!");
        ctx.cancel(); // Отменить стандартное действие
    })
    .register(this);

// Левый клик палкой с фильтром
Interact.onLeftClick()
    .with(Material.STICK)
    .filter(ctx -> ctx.player().isSneaking()) // Только если игрок крадётся
    .handle(ctx -> {
        ctx.player().sendMessage("§eМагическая палка активирована!");
    })
    .register(this);

// Любой клик
Interact.onClick()
    .with(Material.BLAZE_ROD)
    .handle(ctx -> {
        new SpellMenu().open(ctx.player());
    })
    .register(this);
```

**Импорт:** `io.github.fragmer2.bslib.api.interaction.Interact`

---

## 16. Реактивные привязки: `ReactiveBinding`

Привязка `Reactive` переменных к скорбордам, боссбарам и экшнбарам.

```java
import io.github.fragmer2.bslib.api.reactive.Reactive;
import io.github.fragmer2.bslib.api.reactive.ReactiveBinding;
import net.kyori.adventure.bossbar.BossBar;
import org.bukkit.entity.Player;

Player player = ...;
Reactive<String> rank = Reactive.of("VIP");
Reactive<Integer> kills = Reactive.of(0);
Reactive<Integer> coins = Reactive.of(500);

// Реактивный скорборд (обновляется автоматически при изменении Reactive)
ReactiveBinding.Destroyable scoreboard = ReactiveBinding.scoreboard(player, "§6MyServer")
    .line(0, Reactive.combine(rank, kills, (r, k) -> "§7Ранг: §f" + r))
    .line(1, "§7-----------") // Статическая строка
    .line(2, kills.map(k -> "§7Убийства: §c" + k))
    .line(3, coins.map(c -> "§7Монеты: §e" + c))
    .build(this);

// Реактивный боссбар
ReactiveBinding.Destroyable bossbar = ReactiveBinding.bossbar(player, BossBar.Color.RED)
    .title(kills.map(k -> "§cУбийства: " + k + "/100"))
    .progress(kills.map(k -> Math.min(k / 100f, 1f)))
    .overlay(BossBar.Overlay.PROGRESS)
    .build(this);

// Реактивный ActionBar
ReactiveBinding.Destroyable actionbar = ReactiveBinding.actionbar(player)
    .text(coins.map(c -> "§eМонеты: " + c))
    .build(this);

// Уничтожение привязки
scoreboard.destroy();
bossbar.destroy();

// Уничтожить все привязки для игрока
ReactiveBinding.destroyAll(player);
```

**Импорт:** `io.github.fragmer2.bslib.api.reactive.ReactiveBinding`

---

## 17. Модули: `Module`

Модульная система для организации крупных плагинов.

```java
import io.github.fragmer2.bslib.api.module.Module;
import io.github.fragmer2.bslib.api.di.ServiceContainer;
import org.bukkit.plugin.Plugin;

public class ScoreboardModule implements Module {

    @Override
    public String getId() {
        return "scoreboard";
    }

    @Override
    public void onEnable(Plugin plugin, ServiceContainer container) {
        plugin.getLogger().info("Модуль Scoreboard включен!");
        // Инициализация скорборда
    }

    @Override
    public void onDisable(Plugin plugin) {
        plugin.getLogger().info("Модуль Scoreboard выключен.");
    }
}

// Регистрация в FrameworkPlugin:
registerModule(new ScoreboardModule());
```

**Импорт:** `io.github.fragmer2.bslib.api.module.Module`

---

## 18. Авто-сканирование: `@AutoScan`

Аннотация для автоматического обнаружения и регистрации команд, слушателей и сервисов.

```java
import io.github.fragmer2.bslib.api.FrameworkPlugin;
import io.github.fragmer2.bslib.api.lifecycle.AutoScan;

@AutoScan // BSLib автоматически найдёт все @Command, Listener, @Service, @State классы
public class MyPlugin extends FrameworkPlugin {

    @Override
    protected void enable() {
        // Не нужно вручную вызывать registerCommands() или registerListener()!
        // BSLib сам найдёт все классы в пакете плагина и зарегистрирует их.
        getLogger().info("Всё зарегистрировано автоматически!");
    }
}
```

При использовании `@AutoScan` BSLib сканирует JAR-файл плагина и автоматически находит:
- Классы с `@Command` — регистрируются как команды.
- Классы, реализующие `Listener` — регистрируются как слушатели событий.
- Классы с `@Service` — регистрируются в DI-контейнере.
- Классы с `@State` — регистрируются в системе хранения данных.

**Импорт:** `io.github.fragmer2.bslib.api.lifecycle.AutoScan`

---

## 19. Жизненный цикл: `@OnEnable`, `@OnDisable`, `@OnReload`

Аннотации для методов, которые вызываются на определённых этапах жизненного цикла плагина. Работают на managed-объектах (созданных через `manage()` или авто-сканирование).

```java
import io.github.fragmer2.bslib.api.lifecycle.OnEnable;
import io.github.fragmer2.bslib.api.lifecycle.OnDisable;
import io.github.fragmer2.bslib.api.lifecycle.OnReload;

public class MyService {

    @OnEnable
    public void start() {
        System.out.println("Сервис запущен!");
    }

    @OnDisable
    public void stop() {
        System.out.println("Сервис остановлен.");
    }

    @OnReload
    public void reload() {
        System.out.println("Конфигурация перезагружена.");
    }
}
```

**Импорты:**
- `io.github.fragmer2.bslib.api.lifecycle.OnEnable`
- `io.github.fragmer2.bslib.api.lifecycle.OnDisable`
- `io.github.fragmer2.bslib.api.lifecycle.OnReload`

---

## 20. Утилита для предметов: `Item`

Продвинутый билдер для `ItemStack` с поддержкой MiniMessage, плейсхолдеров, голов игроков и кастомных моделей.

```java
import io.github.fragmer2.bslib.api.item.Item;
import org.bukkit.Material;
import org.bukkit.enchantments.Enchantment;
import org.bukkit.entity.Player;

// Простой предмет
ItemStack diamond = Item.of(Material.DIAMOND)
    .name("§bМагический алмаз")
    .lore("§7Редкий предмет", "§7Используйте с осторожностью")
    .amount(5)
    .build();

// С зачарованиями и флагами
ItemStack sword = Item.of(Material.DIAMOND_SWORD)
    .name("§cМеч Дракона")
    .enchant(Enchantment.SHARPNESS, 5)
    .enchant(Enchantment.FIRE_ASPECT, 2)
    .unbreakable()
    .hideFlags()
    .glow()
    .build();

// Голова игрока
ItemStack head = Item.of(Material.PLAYER_HEAD)
    .skullOwner("Notch")
    .name("§eГолова Notch")
    .build();

// Голова по Base64 текстуре
ItemStack customHead = Item.of(Material.PLAYER_HEAD)
    .skullTexture("eyJ0ZXh0dXJlcyI6ey...")
    .name("§dКастомная голова")
    .build();

// Кастомная модель (для ресурспаков)
ItemStack customModel = Item.of(Material.PAPER)
    .model(1001)
    .name("§aКастомный предмет")
    .build();

// С плейсхолдерами (подставляются автоматически для конкретного игрока)
ItemStack playerItem = Item.of(Material.BOOK)
    .name("§eПрофиль: {player}")
    .lore("§7Ранг: {rank}", "§7Баланс: {balance}")
    .build(player); // Плейсхолдеры заменяются для этого игрока
```

**Импорт:** `io.github.fragmer2.bslib.api.item.Item`

---

## 21. Сериализация предметов: `Items`

Утилита для сериализации и десериализации `ItemStack` в Base64 строки (для хранения в БД или конфигурации).

```java
import io.github.fragmer2.bslib.api.item.Items;
import org.bukkit.inventory.ItemStack;

// Сериализация одного предмета
ItemStack item = ...;
String serialized = Items.serialize(item);

// Десериализация
ItemStack restored = Items.deserialize(serialized);

// Массив предметов (например, инвентарь)
ItemStack[] inventory = player.getInventory().getContents();
String data = Items.serializeArray(inventory);

// Восстановление массива
ItemStack[] restoredInv = Items.deserializeArray(data);
player.getInventory().setContents(restoredInv);
```

**Импорт:** `io.github.fragmer2.bslib.api.item.Items`

---

## 22. Отладка: `Debug` и `GuiInspector`

### `Debug` — Профилирование и отладка

```java
import io.github.fragmer2.bslib.api.debug.Debug;

// Включение/выключение
Debug.enable();
Debug.toggle();

// Замер времени выполнения
Debug.trackTime("database-query", () -> {
    database.loadPlayerData(player);
});

// Ручной замер
long start = Debug.startTiming();
// ... ваш код ...
Debug.endTiming("my-operation", start);

// Отчёт (отправляется игроку или в консоль)
Debug.report(player); // Покажет все замеры, память, TPS и т.д.
```

### `GuiInspector` — Инспектор GUI

```java
import io.github.fragmer2.bslib.api.debug.GuiInspector;

// Включить режим инспектора для игрока
GuiInspector.enable(player);

// Теперь при клике на кнопку в любом меню игрок увидит
// отладочную информацию о кнопке вместо выполнения действия.

// Выключить
GuiInspector.disable(player);
GuiInspector.toggle(player);
```

**Импорты:**
- `io.github.fragmer2.bslib.api.debug.Debug`
- `io.github.fragmer2.bslib.api.debug.GuiInspector`

---

## 23. Анимации в GUI: `Animation` и `Frame`

Кнопки в меню могут иметь покадровую анимацию.

```java
import io.github.fragmer2.bslib.api.animation.Animation;
import io.github.fragmer2.bslib.api.animation.Frame;
import io.github.fragmer2.bslib.api.button.Button;
import io.github.fragmer2.bslib.api.item.Item;
import org.bukkit.Material;

// Создание кадров анимации (предмет + длительность в тиках)
Frame frame1 = new Frame(Item.of(Material.RED_WOOL).name("§c1").build(), 10);
Frame frame2 = new Frame(Item.of(Material.YELLOW_WOOL).name("§e2").build(), 10);
Frame frame3 = new Frame(Item.of(Material.GREEN_WOOL).name("§a3").build(), 10);

// Зацикленная анимация
Animation loopAnim = Animation.of(frame1, frame2, frame3);

// Одноразовая анимация
Animation onceAnim = Animation.once(frame1, frame2, frame3);

// Применение к кнопке
Button animatedButton = Button.of(Item.of(Material.RED_WOOL).build())
    .animate(loopAnim);

// Используйте в setup() меню:
setButton(13, animatedButton);
```

**Импорты:**
- `io.github.fragmer2.bslib.api.animation.Animation`
- `io.github.fragmer2.bslib.api.animation.Frame`

---

## 24. Политики безопасности меню: `InventoryPolicy`

Управление тем, что игрок может делать в меню.

```java
import io.github.fragmer2.bslib.api.menu.Menu;
import io.github.fragmer2.bslib.api.menu.InventoryPolicy;

public class SecureMenu extends Menu {
    public SecureMenu() {
        super("Безопасное меню", 3);
    }

    @Override
    protected void setup() {
        // Запрещаем все взаимодействия с инвентарём
        secure(); // Эквивалент policy(InventoryPolicy.DENY_ALL)

        // Или выборочно:
        policy(
            InventoryPolicy.DENY_SHIFT_CLICK,
            InventoryPolicy.DENY_DROP,
            InventoryPolicy.DENY_HOTBAR_SWAP
        );
    }
}
```

**Импорт:** `io.github.fragmer2.bslib.api.menu.InventoryPolicy`

---

## 25. Полная справочная таблица импортов

Ниже приведена полная таблица всех классов и аннотаций BSLib с их полными путями импорта.

### Ядро

| Класс | Полный импорт |
|---|---|
| `FrameworkPlugin` | `io.github.fragmer2.bslib.api.FrameworkPlugin` |
| `BSLib` | `io.github.fragmer2.bslib.api.BSLib` |
| `GuiManagerProvider` | `io.github.fragmer2.bslib.api.GuiManagerProvider` |

### Команды (`io.github.fragmer2.bslib.api.command`)

| Класс/Аннотация | Полный импорт |
|---|---|
| `@Command` | `io.github.fragmer2.bslib.api.command.Command` |
| `@Subcommand` | `io.github.fragmer2.bslib.api.command.Subcommand` |
| `@Arg` | `io.github.fragmer2.bslib.api.command.Arg` |
| `@Permission` | `io.github.fragmer2.bslib.api.command.Permission` |
| `@PlayerOnly` | `io.github.fragmer2.bslib.api.command.PlayerOnly` |
| `@ConsoleOnly` | `io.github.fragmer2.bslib.api.command.ConsoleOnly` |
| `@Optional` | `io.github.fragmer2.bslib.api.command.Optional` |
| `@JoinArgs` | `io.github.fragmer2.bslib.api.command.JoinArgs` |
| `@Cooldown` | `io.github.fragmer2.bslib.api.command.Cooldown` |
| `@TabComplete` | `io.github.fragmer2.bslib.api.command.TabComplete` |
| `TabType` | `io.github.fragmer2.bslib.api.command.TabType` |
| `CommandRegistry` | `io.github.fragmer2.bslib.api.command.CommandRegistry` |

### GUI (`io.github.fragmer2.bslib.api.menu` и `io.github.fragmer2.bslib.api.button`)

| Класс | Полный импорт |
|---|---|
| `Menu` | `io.github.fragmer2.bslib.api.menu.Menu` |
| `LayoutMenu` | `io.github.fragmer2.bslib.api.menu.LayoutMenu` |
| `ReactiveMenu` | `io.github.fragmer2.bslib.api.menu.ReactiveMenu` |
| `MenuView` | `io.github.fragmer2.bslib.api.menu.MenuView` |
| `InventoryPolicy` | `io.github.fragmer2.bslib.api.menu.InventoryPolicy` |
| `Button` | `io.github.fragmer2.bslib.api.button.Button` |
| `ClickContext` | `io.github.fragmer2.bslib.api.button.ClickContext` |

### Анимации (`io.github.fragmer2.bslib.api.animation`)

| Класс | Полный импорт |
|---|---|
| `Animation` | `io.github.fragmer2.bslib.api.animation.Animation` |
| `Frame` | `io.github.fragmer2.bslib.api.animation.Frame` |

### Реактивность (`io.github.fragmer2.bslib.api.reactive`)

| Класс | Полный импорт |
|---|---|
| `Reactive` | `io.github.fragmer2.bslib.api.reactive.Reactive` |
| `ReactiveList` | `io.github.fragmer2.bslib.api.reactive.ReactiveList` |
| `ReactiveMap` | `io.github.fragmer2.bslib.api.reactive.ReactiveMap` |
| `ReactiveBinding` | `io.github.fragmer2.bslib.api.reactive.ReactiveBinding` |

### Хранение данных (`io.github.fragmer2.bslib.api.state`)

| Класс/Аннотация | Полный импорт |
|---|---|
| `@State` | `io.github.fragmer2.bslib.api.state.State` |
| `@StateKey` | `io.github.fragmer2.bslib.api.state.StateKey` |
| `States` | `io.github.fragmer2.bslib.api.state.States` |
| `StateManager` | `io.github.fragmer2.bslib.api.state.StateManager` |

### Конфигурация и сообщения

| Класс | Полный импорт |
|---|---|
| `Config` | `io.github.fragmer2.bslib.api.config.Config` |
| `Msg` | `io.github.fragmer2.bslib.api.message.Msg` |

### Кулдауны

| Класс | Полный импорт |
|---|---|
| `Cooldowns` | `io.github.fragmer2.bslib.api.cooldown.Cooldowns` |

### События

| Класс | Полный импорт |
|---|---|
| `Events` | `io.github.fragmer2.bslib.api.event.Events` |
| `Bus` | `io.github.fragmer2.bslib.api.event.Bus` |

### Задачи и потоки

| Класс | Полный импорт |
|---|---|
| `Tasks` | `io.github.fragmer2.bslib.api.task.Tasks` |
| `Async` | `io.github.fragmer2.bslib.api.thread.Async` |
| `AsyncChain` | `io.github.fragmer2.bslib.api.thread.AsyncChain` |

### Сессии

| Класс | Полный импорт |
|---|---|
| `Sessions` | `io.github.fragmer2.bslib.api.session.Sessions` |
| `Session` | `io.github.fragmer2.bslib.api.session.Session` |

### Сервисы и DI

| Класс/Аннотация | Полный импорт |
|---|---|
| `Services` | `io.github.fragmer2.bslib.api.service.Services` |
| `ServiceContainer` | `io.github.fragmer2.bslib.api.di.ServiceContainer` |
| `@Inject` | `io.github.fragmer2.bslib.api.di.Inject` |
| `@Service` | `io.github.fragmer2.bslib.api.di.Service` |

### Плейсхолдеры

| Класс | Полный импорт |
|---|---|
| `Placeholders` | `io.github.fragmer2.bslib.api.placeholder.Placeholders` |

### Feature Flags

| Класс | Полный импорт |
|---|---|
| `Features` | `io.github.fragmer2.bslib.api.feature.Features` |

### Взаимодействие

| Класс | Полный импорт |
|---|---|
| `Interact` | `io.github.fragmer2.bslib.api.interaction.Interact` |

### Предметы

| Класс | Полный импорт |
|---|---|
| `Item` | `io.github.fragmer2.bslib.api.item.Item` |
| `Items` | `io.github.fragmer2.bslib.api.item.Items` |

### Модули

| Класс | Полный импорт |
|---|---|
| `Module` | `io.github.fragmer2.bslib.api.module.Module` |
| `ModuleManager` | `io.github.fragmer2.bslib.api.module.ModuleManager` |

### Жизненный цикл

| Класс/Аннотация | Полный импорт |
|---|---|
| `@AutoScan` | `io.github.fragmer2.bslib.api.lifecycle.AutoScan` |
| `@OnEnable` | `io.github.fragmer2.bslib.api.lifecycle.OnEnable` |
| `@OnDisable` | `io.github.fragmer2.bslib.api.lifecycle.OnDisable` |
| `@OnReload` | `io.github.fragmer2.bslib.api.lifecycle.OnReload` |
| `PluginScanner` | `io.github.fragmer2.bslib.api.lifecycle.PluginScanner` |

### Отладка

| Класс | Полный импорт |
|---|---|
| `Debug` | `io.github.fragmer2.bslib.api.debug.Debug` |
| `GuiInspector` | `io.github.fragmer2.bslib.api.debug.GuiInspector` |
