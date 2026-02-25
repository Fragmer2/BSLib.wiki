# BSLib — Документация API (Часть 1)

> Фреймворк для разработки Minecraft Paper плагинов. Убирает бойлерплейт, даёт DI, команды через аннотации, реактивные GUI, персистентный стейт и многое другое.

---

## 0. Установка и подключение

### Сервер

Скачай `BSLib.jar` (модуль `bslib-paper`) и положи в папку `plugins/` сервера. Это runtime-плагин, который предоставляет все сервисы фреймворка. Твой плагин использует только API — вся реализация живёт в BSLib.

### Maven

```xml
<dependency>
    <groupId>io.github.fragmer2</groupId>
    <artifactId>bslib-api</artifactId>
    <version>1.0.0</version>
    <scope>provided</scope>
</dependency>
```

### Gradle (Kotlin DSL)

```kotlin
compileOnly("io.github.fragmer2:bslib-api:1.0.0")
```

### plugin.yml

```yaml
name: MyPlugin
version: 1.0
main: com.example.myplugin.MyPlugin
depend: [BSLib]
```

`depend: [BSLib]` обязателен — без него BSLib может не загрузиться раньше твоего плагина и ты получишь `IllegalStateException`.

### Минимальный рабочий плагин за 5 минут

Три файла — и плагин работает:

**MyPlugin.java** — точка входа:
```java
package com.example.myplugin;

import io.github.fragmer2.bslib.api.FrameworkPlugin;
import io.github.fragmer2.bslib.api.lifecycle.AutoScan;

@AutoScan
public final class MyPlugin extends FrameworkPlugin {
    // Всё. BSLib сам найдёт команды, листенеры, сервисы.
}
```

**MyCommands.java** — команды:
```java
package com.example.myplugin;

import io.github.fragmer2.bslib.api.command.Command;
import io.github.fragmer2.bslib.api.command.PlayerOnly;
import org.bukkit.entity.Player;

@Command("mypl")
public class MyCommands {

    @Command("hello")
    @PlayerOnly
    public void hello(Player sender) {
        sender.sendMessage("Привет из BSLib!");
    }
}
```

**MyListener.java** — события:
```java
package com.example.myplugin;

import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerJoinEvent;

public class MyListener implements Listener {

    @EventHandler
    public void onJoin(PlayerJoinEvent e) {
        e.getPlayer().sendMessage("Добро пожаловать на сервер!");
    }
}
```

Больше ничего не нужно — `@AutoScan` автоматически зарегистрирует `MyCommands` и `MyListener`.

---

## 1. FrameworkPlugin — базовый класс плагина

Замена `JavaPlugin`. Наследуйся от `FrameworkPlugin` и получи: автоматический DI, регистрацию команд/листенеров, конфиги с автоперезагрузкой, lifecycle-хуки и live reload.

### Два режима работы

**AutoScan (нулевой бойлерплейт):**
```java
@AutoScan
public final class ShopPlugin extends FrameworkPlugin {}
```

BSLib при старте сканирует JAR, находит все `@Command`-классы, `Listener`-классы, `@Service`-классы и `@State`-классы — регистрирует их автоматически.

**Ручной режим (полный контроль):**
```java
public class ShopPlugin extends FrameworkPlugin {

    @Override
    protected void enable() {
        config("settings.yml");
        registerCommands(new ShopCommands());
        registerListener(new ShopListener());
    }
}
```

### Публичные методы

| Метод | Что делает |
|---|---|
| `config(String fileName)` | Создаёт/загружает YAML-конфиг из папки плагина. Возвращает `Config` с автоперезагрузкой |
| `config()` | Shortcut для `config("config.yml")` |
| `registerCommands(Object... handlers)` | Регистрирует обработчики команд. Автоматически инжектит зависимости |
| `registerListener(Listener... listeners)` | Регистрирует Bukkit-листенеры с DI |
| `registerModule(BSModule module)` | Регистрирует и включает модуль BSLib |
| `manage(T object)` | Передаёт объект под управление BSLib: DI, lifecycle-хуки, авто-регистрация Listener |
| `commands()` | Возвращает `CommandRegistry` этого плагина |
| `liveReload()` | Перезагружает конфиги, переинжектит зависимости, вызывает `@OnReload` |
| `hardReload()` | Полная перерегистрация: отключает всё, сканирует заново, включает |
| `reload()` | Перезагружает конфиги и вызывает `@OnReload` |
| `isAutoScanned()` | Использует ли плагин `@AutoScan` |
| `getManagedObjects()` | Все управляемые объекты (debug) |
| `getConfigs()` | Все зарегистрированные конфиги (debug) |

### manage() vs registerListener()

`manage()` — универсальный метод. Он:
- Инжектит `@Inject`-поля
- Если объект — `Listener`, регистрирует его в Bukkit
- Добавляет в lifecycle (получит `@OnReload`, `@OnDisable`)

```java
ShopService service = manage(new ShopService());
// service теперь получит @Inject и @OnReload
```

### Live Reload

При вызове `liveReload()` (или `/bslib reload <pluginName>`):
1. Все `Config` перезагружаются с диска
2. Зависимости переинжектятся (если сервисы обновились)
3. Все `@OnReload`-методы вызываются на плагине и managed-объектах
4. Открытые меню обновляются

---

## 2. Lifecycle-аннотации

### @AutoScan

Ставится на класс `FrameworkPlugin`. Включает автоматическое сканирование classpath.

```java
@AutoScan                                    // сканирует всё
@AutoScan(packages = "com.example.shop")     // только этот пакет
@AutoScan(excludePackages = "com.example.shop.internal")  // исключить пакет
@AutoScan(configs = false)                   // не грузить .yml автоматически
```

| Параметр | Тип | По умолчанию | Описание |
|---|---|---|---|
| `packages` | `String[]` | `{}` (всё) | Пакеты для сканирования |
| `excludePackages` | `String[]` | `{}` | Пакеты-исключения |
| `configs` | `boolean` | `true` | Автозагрузка .yml файлов |

### @OnEnable, @OnDisable, @OnReload

Lifecycle-хуки. Ставятся на методы без аргументов. Работают на плагине и на любых managed-объектах.

```java
@Service
public class ShopService {

    @OnEnable
    public void start() {
        // вызывается при включении плагина
    }

    @OnReload
    public void refresh() {
        // вызывается при /bslib reload
    }

    @OnDisable
    public void stop() {
        // вызывается при выключении плагина
    }
}
```

### @EventListener

Маркер для классов, которые содержат `@EventHandler`-методы, но не реализуют `Listener`. AutoScan найдёт их автоматически.

---

## 3. Система команд

BSLib даёт декларативные команды через аннотации — без `onCommand()`, без `plugin.yml`.

### @Command

Ставится на класс (корневая команда) и на методы (подкоманды или основное действие).

```java
@Command(value = "shop", description = "Магазин", permission = "shop.use")
public class ShopCommands {

    @Command("buy")
    @PlayerOnly
    public void buy(Player sender, @Arg("item") String item, @Arg("amount") int amount) {
        sender.sendMessage("Покупка: " + item + " x" + amount);
    }

    @Command("sell")
    @PlayerOnly
    public void sell(Player sender, @Arg("item") String item) {
        sender.sendMessage("Продажа: " + item);
    }
}
// /shop buy diamond 5
// /shop sell iron_ingot
```

| Параметр | Тип | Описание |
|---|---|---|
| `value` | `String` | Имя команды/подкоманды |
| `aliases` | `String[]` | Алиасы (`{"s", "sh"}`) |
| `description` | `String` | Описание для `/help` |
| `permission` | `String` | Пермишен для доступа |

### @Subcommand

Альтернатива `@Command` на методах — делает то же самое, но семантически яснее:

```java
@Command("arena")
public class ArenaCommands {

    @Subcommand("join")
    @PlayerOnly
    public void join(Player sender) { /* ... */ }

    @Subcommand(value = "leave", aliases = {"quit", "exit"})
    @PlayerOnly
    public void leave(Player sender) { /* ... */ }
}
```

| Параметр | Тип | Описание |
|---|---|---|
| `value` | `String` | Имя подкоманды |
| `aliases` | `String[]` | Алиасы |
| `description` | `String` | Описание |
| `permission` | `String` | Пермишен |

### Аннотации параметров

**@Arg** — именованный аргумент:
```java
@Command("give")
public void give(Player sender, @Arg("player") Player target, @Arg("amount") int amount) {}
// /give Steve 64
```

| Параметр | Описание |
|---|---|
| `value` | Имя аргумента (для сообщений об ошибках) |
| `defaultValue` | Значение по умолчанию, если аргумент не передан |

**@Optional** — необязательный аргумент (передаётся `null` если не указан):
```java
@Command("tp")
public void tp(Player sender, Player target, @Optional Player destination) {
    // /tp Steve        → destination = null, телепорт sender к Steve
    // /tp Steve Alex   → телепорт Steve к Alex
}
```

**@JoinArgs** — склеивает оставшиеся аргументы в строку. Должен быть последним параметром:
```java
@Command("msg")
public void msg(Player sender, Player target, @JoinArgs String message) {}
// /msg Steve Привет, как дела? → message = "Привет, как дела?"
```

### Ограничения доступа

| Аннотация | Уровень | Описание |
|---|---|---|
| `@PlayerOnly` | Метод | Только игрок (не консоль) |
| `@ConsoleOnly` | Метод | Только консоль |
| `@Permission("perm")` | Класс/Метод | Требует пермишен |
| `@Cooldown(5)` | Метод | Кулдаун между вызовами |

```java
@Permission("admin.manage")
@Command("admin")
public class AdminCommands {

    @Command("heal")
    @PlayerOnly
    @Cooldown(value = 30, unit = TimeUnit.SECONDS, bypassPermission = "admin.heal.bypass")
    public void heal(Player sender) {
        sender.setHealth(20);
    }

    @Command("stop")
    @ConsoleOnly
    public void stop(CommandSender sender) {
        Bukkit.shutdown();
    }
}
```

### @TabComplete — автодополнение

```java
@Command("tp")
public void tp(Player sender,
               @TabComplete(TabType.ONLINE_PLAYERS) Player target) {}

@Command("give")
public void give(Player sender,
                 @TabComplete(TabType.MATERIALS) Material item,
                 @TabComplete(TabType.NUMBERS) int amount) {}

@Command("warp")
public void warp(Player sender,
                 @TabComplete(suggest = {"spawn", "shop", "arena"}) String warp) {}
```

**TabType — встроенные типы:**

| Значение | Что подставляет |
|---|---|
| `ONLINE_PLAYERS` | Ники онлайн-игроков |
| `MATERIALS` | Названия Material (STONE, DIAMOND и т.д.) |
| `WORLDS` | Имена миров |
| `NUMBERS` | Числа 1-64 |
| `BOOLEAN` | `true` / `false` |
| `NONE` | Ничего |

### CommandRegistry — кастомные конвертеры

```java
@Override
protected void enable() {
    commands().registerConverter(GameMode.class,
        s -> GameMode.valueOf(s.toUpperCase()),
        input -> List.of("survival", "creative", "adventure", "spectator")
    );
    registerCommands(new MyCommands());
}
```

| Метод | Описание |
|---|---|
| `register(Object commandsInstance)` | Регистрирует все `@Command`/`@Subcommand` методы из объекта |
| `registerConverter(Class<T>, Function<String,T>)` | Кастомный конвертер аргументов |
| `registerConverter(Class<T>, Function<String,T>, Function<String, List<String>>)` | Конвертер + автодополнение |

---

## 4. Config — конфиги

Обёртка над Bukkit `FileConfiguration` с dot-нотацией и авто-перезагрузкой при изменении файла на диске.

### Базовое использование

```java
Config config = Config.of(plugin, "settings.yml");
int hp = config.node("boss.hp").asInt(100);
String name = config.node("boss.name").asString("Dragon");
List<String> worlds = config.node("enabled-worlds").asStringList();

// Запись
config.node("boss.hp").set(200);
config.save();
```

### Авто-перезагрузка

```java
Config config = Config.of(plugin, "settings.yml")
    .autoReload(cfg -> getLogger().info("Config обновлён!"));
// Теперь при редактировании файла на диске конфиг перезагрузится автоматически
```

### Методы Config

| Метод | Описание |
|---|---|
| `Config.of(Plugin, String)` | Создаёт конфиг из файла в папке плагина. Если файла нет — создаёт (из ресурсов или пустой) |
| `Config.fromFile(Plugin, File)` | Конфиг из произвольного пути |
| `node(String path)` | Возвращает `Node` для чтения/записи по dot-пути |
| `load()` | Загрузить с диска |
| `reload()` | Перезагрузить + вызвать callback |
| `save()` | Сохранить на диск |
| `autoReload(Consumer<Config>)` | Включить file watcher |
| `autoReload()` | File watcher без callback |
| `keys()` | Все top-level ключи |
| `keys(String path)` | Ключи внутри секции |
| `has(String path)` | Существует ли путь |
| `raw()` | Сырой `FileConfiguration` |
| `shutdown()` | Остановить file watcher |

### Методы Node

| Метод | Описание |
|---|---|
| `asString()` / `asString(def)` | Строка |
| `asInt()` / `asInt(def)` | Целое число |
| `asDouble()` / `asDouble(def)` | Дробное число |
| `asBool()` / `asBool(def)` | Булево |
| `asLong()` / `asLong(def)` | Long |
| `asStringList()` | `List<String>` |
| `asIntList()` | `List<Integer>` |
| `asList()` | `List<?>` |
| `asObject()` | Сырой `Object` |
| `exists()` | Существует ли значение |
| `set(Object value)` | Установить значение |
| `child(String sub)` | Дочерний Node |
| `keys()` | Подключи этого узла |

### Подводный камень

Конфиг `autoReload` запускает отдельный daemon-поток с `WatchService`. Он автоматически останавливается при `shutdown()` или при выключении плагина через `FrameworkPlugin`. Если используешь `Config` вне `FrameworkPlugin` — вызывай `config.shutdown()` вручную при disable.

---

## 5. DI — Dependency Injection

### @Service — пометить класс как сервис

```java
@Service
public class ShopService implements Shop {
    public void buy(Player p, String item) { /* ... */ }
}
```

При `@AutoScan` BSLib создаёт экземпляр, инжектит зависимости и регистрирует в контейнере по всем интерфейсам + конкретному классу.

**Именованные сервисы:**
```java
@Service("mysql")
public class MySQLDatabase implements Database { /* ... */ }
```

### @Inject — инъекция зависимостей

```java
public class ShopCommands {
    @Inject Shop shop;             // по типу
    @Inject("mysql") Database db;  // по имени

    @Command("buy")
    @PlayerOnly
    public void buy(Player sender, @Arg String item) {
        shop.buy(sender, item);
    }
}
```

`@Inject` работает на полях. Поля не могут быть `final`. Инъекция происходит автоматически для всех managed-объектов (зарегистрированных через `registerCommands`, `registerListener`, `manage` или найденных `@AutoScan`).

### ServiceContainer — ручная работа с контейнером

```java
ServiceContainer container = BSLib.getContainer();

// Регистрация
container.register(Economy.class, new VaultEconomy());
container.register(Database.class, "mysql", new MySQLDb());
container.registerLazy(HeavyService.class, () -> new HeavyService()); // создастся при первом get()

// Получение
Economy eco = container.get(Economy.class);
Database db = container.get(Database.class, "mysql");
Economy def = container.getOrDefault(Economy.class, fallbackEco);

// Проверка
boolean exists = container.has(Economy.class);

// Ручная инъекция
container.inject(myObject); // заполнит все @Inject поля
```

---

## 6. Services — глобальный реестр сервисов

`ServiceContainer` — это внутренний DI-контейнер плагина. `Services` — глобальный реестр для **межплагинного** взаимодействия.

### Провайдер (плагин-поставщик):
```java
Services.provide(Economy.class, new VaultEconomy());
Services.provide(Database.class, "mysql", new MySQLDb());
Services.provideLazy(HeavyService.class, HeavyService::new);
```

### Потребитель (другой плагин):
```java
Economy eco = Services.get(Economy.class);
if (Services.has(Economy.class)) { /* ... */ }
Database db = Services.get(Database.class, "mysql");
```

### Ожидание регистрации:
```java
Services.onProvide(Economy.class, eco -> {
    // Вызовется сразу если уже есть, или когда зарегистрируют
    setupShop(eco);
});
```

| Метод | Описание |
|---|---|
| `provide(Class<T>, T)` | Зарегистрировать сервис |
| `provide(Class<T>, String, T)` | Именованный сервис |
| `provideLazy(Class<T>, Supplier<T>)` | Ленивая инициализация |
| `get(Class<T>)` / `get(Class<T>, String)` | Получить сервис |
| `getOrDefault(Class<T>, T)` | Получить или fallback |
| `has(Class<T>)` / `has(Class<T>, String)` | Проверка наличия |
| `onProvide(Class<T>, Consumer<T>)` | Подписка на регистрацию |
| `remove(Class<?>)` | Удалить сервис |

---

## 7. Events — fluent API для событий

Замена `implements Listener` + `@EventHandler` для случаев, когда нужен одноразовый или фильтрованный слушатель.

### Базовое использование

```java
Events.listen(PlayerJoinEvent.class, e -> {
    e.getPlayer().sendMessage("Добро пожаловать!");
}).register(plugin);
```

### С фильтром

```java
Events.listen(PlayerMoveEvent.class, e -> handleArenaMove(e))
    .filter(e -> e.getPlayer().getWorld().getName().equals("arena"))
    .register(plugin);
```

### Автоистечение (одноразовый слушатель)

```java
Events.listen(BlockBreakEvent.class, e -> giveReward(e.getPlayer()))
    .expireAfter(1) // сработает 1 раз и отключится
    .register(plugin);
```

### Привязка к игроку

```java
Events.listen(PlayerMoveEvent.class, e -> trackMovement(e))
    .forPlayer(player)   // только для этого игрока
    .register(plugin);   // авто-отключится когда игрок выйдет
```

### Настройки

```java
Events.listen(EntityDamageEvent.class, e -> { /* ... */ })
    .priority(EventPriority.HIGH)
    .ignoreCancelled()
    .register(plugin);
```

| Метод билдера | Описание |
|---|---|
| `priority(EventPriority)` | Приоритет (по умолчанию NORMAL) |
| `ignoreCancelled()` | Пропускать отменённые события |
| `filter(Predicate<T>)` | Кастомный фильтр |
| `forPlayer(Player)` | Только для одного игрока (авто-cleanup при quit) |
| `expireAfter(int)` | Отключить после N срабатываний |
| `register(Plugin)` | Зарегистрировать |

**Очистка:** `Events.unregisterAll(plugin)` — удаляет все слушатели данного плагина. Вызывается автоматически при disable `FrameworkPlugin`.

---

## 8. Bus — лёгкий event bus

Для межплагинной коммуникации. Любой класс может быть событием — не нужен `extends Event`.

### Публикация

```java
// Объяви свой "ивент"
public record PlayerLevelUp(Player player, int newLevel) {}

// Опубликуй
Bus.publish(new PlayerLevelUp(player, 10));
```

### Подписка

```java
Bus.subscribe(PlayerLevelUp.class, event -> {
    event.player().sendMessage("Поздравляем с уровнем " + event.newLevel() + "!");
});
```

### С привязкой к плагину (автоочистка)

```java
Bus.subscribe(PlayerLevelUp.class, event -> { /* ... */ }, myPlugin);
// При disable:
Bus.unsubscribeAll(myPlugin); // автоматически в FrameworkPlugin
```

### Ручная отписка

```java
Bus.Subscription<PlayerLevelUp> sub = Bus.subscribe(PlayerLevelUp.class, e -> { /* ... */ });
sub.cancel(); // отписаться
```

---

## 9. Cooldowns — кулдауны

Единая система кулдаунов для команд, GUI, взаимодействий.

### Базовое использование

```java
if (Cooldowns.of(player).key("shop.buy").seconds(5).check()) {
    // Не на кулдауне — действие выполняется, кулдаун ставится
    completePurchase(player);
} else {
    long remaining = Cooldowns.of(player).key("shop.buy").remaining();
    player.sendMessage("Подожди " + remaining + " сек.");
}
```

### С правом обхода

```java
Cooldowns.of(player)
    .key("heal")
    .seconds(30)
    .bypass("admin.heal.bypass")
    .check();
```

### Глобальный кулдаун (не per-player)

```java
if (Cooldowns.global().key("world-event").minutes(30).check()) {
    startWorldEvent();
}
```

### Ручное управление

```java
Cooldowns.of(player).key("pvp").set(30, TimeUnit.SECONDS);  // поставить
Cooldowns.of(player).key("pvp").clear();                      // снять
Cooldowns.clear();                                             // снять ВСЕ
```

### Методы CooldownBuilder

| Метод | Описание |
|---|---|
| `key(String)` | Идентификатор кулдауна |
| `seconds(int)` | Длительность в секундах |
| `minutes(int)` | Длительность в минутах |
| `duration(long, TimeUnit)` | Произвольная длительность |
| `bypass(String permission)` | Пермишен для обхода |
| `check()` | Проверить. `true` = можно выполнять, кулдаун поставлен. `false` = на кулдауне |
| `remaining()` | Оставшееся время (секунды) |
| `remaining(TimeUnit)` | Оставшееся время в указанных единицах |
| `set(long, TimeUnit)` | Ручная установка кулдауна |
| `clear()` | Снять кулдаун |

---

## 10. Sessions — сессии игроков

Хранилище данных привязанное к игроку на время его онлайна. Создаётся при join, удаляется при quit.

### Базовое использование

```java
Session session = Sessions.of(player);
session.set("coins", 100);
session.set("vip", true);

int coins = session.getInt("coins");        // 100
boolean vip = session.getBool("vip");       // true
String name = session.getString("name", "Аноним");
```

### Lifecycle-хуки

```java
Sessions.onJoin(ctx -> {
    int coins = loadCoinsFromDB(ctx.player());
    ctx.session().set("coins", coins);
});

Sessions.onQuit((player, session) -> {
    saveCoinsToDb(player, session.getInt("coins"));
});
```

### Авто-загрузка State при join

```java
Sessions.autoLoad(plugin, PlayerData.class);
// Теперь при входе игрока PlayerData автоматически грузится с диска
// и доступна через States.of(player, PlayerData.class)
```

### Методы Session

| Метод | Описание |
|---|---|
| `set(String, Object)` | Записать значение |
| `remove(String)` | Удалить ключ |
| `clear()` | Очистить всё |
| `get(String)` | Получить (`T`) |
| `get(String, T default)` | Получить с fallback |
| `getString(String)` / `getString(String, def)` | Строка |
| `getInt(String)` / `getInt(String, def)` | Целое |
| `getDouble(String)` / `getDouble(String, def)` | Дробное |
| `getLong(String)` / `getLong(String, def)` | Long |
| `getBool(String)` / `getBool(String, def)` | Булево |
| `has(String)` | Есть ли ключ |
| `all()` | Все данные (snapshot) |

---

## 11. Msg — сообщения и локализация

Полноценный движок сообщений: конфиг-ключи, плейсхолдеры, MiniMessage формат, мультиязычность, title/actionbar.

### Настройка

```java
// messages.yml:
// prefix: "<gray>[<gold>Shop</gold>] "
// shop.buy.success: "<green>Вы купили {item} за {price}!"
// shop.buy.fail: "<red>Недостаточно денег!"

Msg.init(plugin, "messages.yml");
```

### Отправка

```java
Msg.key("shop.buy.success")
   .replace("item", "Diamond Sword")
   .replace("price", "$500")
   .send(player);

// С префиксом
Msg.key("shop.buy.fail").prefixed().send(player);

// Title
Msg.key("welcome.title").sendTitle(player);

// ActionBar
Msg.key("balance.display").sendActionBar(player);

// Broadcast
Msg.key("event.started").broadcast();
```

### Raw (без конфига)

```java
Msg.of("<red>Ошибка: сервер перегружен").send(player);
```

### Мультиязычность

```java
Msg.init(plugin, "messages_en.yml");
Msg.addLanguage("ru", Config.of(plugin, "messages_ru.yml"));
// BSLib определит локаль игрока и возьмёт правильный файл
```

### Получение текста/компонента

```java
String text = Msg.key("shop.price").replace("price", "100").text(player);
Component comp = Msg.key("title").component(player);
```

| Метод MessageBuilder | Описание |
|---|---|
| `replace(String key, String/Object value)` | Подстановка `{key}` → value |
| `prefixed()` | Добавить prefix из конфига |
| `send(CommandSender/Player)` | Отправить сообщение |
| `sendTitle(Player)` | Title (fade 0.5s, stay 3s, out 1s) |
| `sendTitle(Player, fadeIn, stay, fadeOut)` | Title с таймингами |
| `sendSubtitle(Player, titleKey)` | Subtitle с отдельным title |
| `sendActionBar(Player)` | Action bar |
| `broadcast()` | Всем на сервере |
| `text()` / `text(Player)` | Получить строку |
| `component()` / `component(Player)` | Получить `Component` |

---

## 12. Placeholders — плейсхолдеры

Встроенная система `{key}` плейсхолдеров. Работает везде: в `Msg`, в `Item`, в меню. Не требует PlaceholderAPI (но поддерживает его как бриджу).

### Регистрация

```java
// Динамический (per-player)
Placeholders.register("coins", player -> String.valueOf(getCoins(player)));

// Статический
Placeholders.register("server_name", () -> Bukkit.getServer().getName());

// Из Reactive
Reactive<Integer> onlineCount = Reactive.of(0);
Placeholders.asPlaceholder("online", onlineCount);

// Per-player Reactive
Placeholders.asPlaceholder("coins", player -> States.of(player, PlayerData.class).coins);
```

### Применение

```java
String result = Placeholders.apply(player, "У тебя {coins} монет на {server_name}");
```

Автоматически применяется внутри `Msg`, `Item.build(player)` и других подсистем BSLib.

---

## 13. Features — флаги фич

Включение/выключение фич на лету без рестарта.

### Настройка

```yaml
# features.yml
new-shop: true
pvp-arena: false
beta-gui: true
```

```java
Features.init(plugin, "features.yml");
```

### Использование

```java
if (Features.isEnabled("new-shop")) {
    // новый магазин
}

if (Features.isDisabled("pvp-arena")) {
    player.sendMessage("PvP арена отключена");
}
```

### Управление в runtime

```java
Features.enable("pvp-arena");
Features.disable("new-shop");
Features.toggle("beta-gui");
Features.reset("pvp-arena");   // вернуть к значению из конфига
```

### Подписка на изменения

```java
Features.onChange("new-shop", enabled -> {
    if (enabled) startShop();
    else stopShop();
});
```

Файл `features.yml` отслеживается file watcher — при редактировании все изменения применяются мгновенно.

---

## 14. Interact — взаимодействия с предметами

Флюентный API для обработки кликов предметами.

### Правый клик с предметом

```java
Interact.onRightClick()
    .with(Material.STICK)
    .handle(ctx -> ctx.player().sendMessage("Волшебная палочка!"))
    .register(plugin);
```

### Левый клик

```java
Interact.onLeftClick()
    .with(Material.BLAZE_ROD)
    .handle(ctx -> launchFireball(ctx.player()))
    .register(plugin);
```

### С фильтром и пермишеном

```java
Interact.onClick()
    .with(Material.COMPASS)
    .permission("navigator.use")
    .filter(ctx -> ctx.player().isSneaking())
    .handle(ctx -> openNavigator(ctx.player()))
    .register(plugin);
```

### Не отменять событие

```java
Interact.onRightClick()
    .with(Material.FISHING_ROD)
    .allowDefault()  // игрок сможет ловить рыбу как обычно
    .handle(ctx -> trackFishing(ctx.player()))
    .register(plugin);
```

| Метод билдера | Описание |
|---|---|
| `with(Material)` | Только с этим предметом в руке |
| `filter(Predicate<InteractionContext>)` | Кастомный фильтр |
| `permission(String)` | Требует пермишен |
| `allowDefault()` | Не отменять vanilla-событие (по умолчанию отменяется) |
| `handle(Consumer<InteractionContext>)` | Обработчик |
| `register(Plugin)` | Зарегистрировать |

`InteractionContext` даёт: `player()`, `event()`, `cancel()`.

---

*Продолжение — Часть 2: GUI (Menu, LayoutMenu, ReactiveMenu, Button), Item builder, Reactive, State persistence, Tasks, AsyncChain, Debug.*
