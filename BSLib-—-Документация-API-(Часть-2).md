# BSLib — Документация API (Часть 2)

> GUI-система, реактивность, стейт, таски, отладка.

---

## 15. Menu — GUI-система

BSLib предоставляет три типа меню: `Menu` (базовый), `LayoutMenu` (визуальный layout), `ReactiveMenu` (декларативный React-стиль).

### Menu — базовый класс

```java
public class ConfirmMenu extends Menu {

    public ConfirmMenu() {
        super("Подтверждение", 3); // title, rows
    }

    @Override
    protected void setup() {
        setButton(11, Button.of(
            Item.of(Material.GREEN_WOOL).name("§aДа").build(),
            ctx -> {
                ctx.player().sendMessage("Подтверждено!");
                ctx.close();
            }
        ));

        setButton(15, Button.of(
            Item.of(Material.RED_WOOL).name("§cНет").build(),
            ctx -> ctx.close()
        ));
    }
}

// Открытие
new ConfirmMenu().open(player);
```

### Методы Menu

| Метод | Описание |
|---|---|
| `Menu(String title, int rows)` | Конструктор. `rows` от 1 до 6 |
| `setup()` | Абстрактный — здесь расставляешь кнопки |
| `setButton(int slot, Button)` | Поставить кнопку в слот |
| `open(Player)` | Открыть меню |
| `openWithHistory(Player)` | Открыть с сохранением текущего в стек навигации |
| `secure()` | Блокирует все инвентарные эксплойты |
| `policy(InventoryPolicy...)` | Добавить конкретные политики безопасности |
| `onOpen(MenuView)` | Callback при открытии (для переопределения) |
| `onClose(MenuView)` | Callback при закрытии |
| `getTitle()` | Заголовок |
| `getRows()` | Количество строк |
| `getButtons()` | Все кнопки (`Map<Integer, Button>`) |

### InventoryPolicy — защита от эксплойтов

```java
new ConfirmMenu().secure(); // блокирует ВСЁ — рекомендуется для большинства меню
```

Или точечно:
```java
new ConfirmMenu()
    .policy(InventoryPolicy.NO_SHIFT, InventoryPolicy.NO_DRAG);
```

| Значение | Что блокирует |
|---|---|
| `NO_SHIFT` | Shift-клик (перемещение предметов из инвентаря) |
| `NO_DRAG` | Перетаскивание |
| `NO_NUMBER_KEY` | Горячие клавиши 1-9 |
| `NO_COLLECT` | Двойной клик (сбор одинаковых) |
| `NO_BOTTOM_INV` | Клик по нижнему инвентарю |
| `NO_PLACE` | Вставка предметов в меню |
| `NO_CLONE` | Creative middle-click |

**Подводный камень:** если не вызвать `secure()` или не добавить политики, игрок сможет shift-кликом перетащить предметы из своего инвентаря в меню и потерять их.

### MenuView — контекст открытого меню

`MenuView` передаётся в `onOpen`/`onClose` и доступен из `Button` через `ClickContext`.

| Метод | Описание |
|---|---|
| `getPlayer()` | Игрок, у которого открыто меню |
| `update()` | Перерисовать меню |
| `close()` | Закрыть |
| `set(String key, Object value)` | Хранить данные в контексте меню |
| `get(String key)` | Получить данные из контекста |

Пример: хранение состояния пагинации:
```java
@Override
public void onOpen(MenuView view) {
    view.set("page", 0);
}

// В кнопке "Следующая страница":
Button.of(arrow, ctx -> {
    int page = ctx.view().<Integer>get("page") + 1;
    ctx.view().set("page", page);
    ctx.update(); // перерисовать
});
```

---

## 16. LayoutMenu — визуальная раскладка

Позиционирование кнопок через текстовый шаблон — не нужно считать номера слотов.

```java
public class ShopMenu extends LayoutMenu {

    public ShopMenu() {
        super("Магазин", 3,
            "#########",
            "#.A.B.C.#",
            "####D####"
        );
    }

    @Override
    protected void setupLayout() {
        fill('#', Material.GRAY_STAINED_GLASS_PANE);

        bind('A', Button.of(
            Item.of(Material.DIAMOND).name("§bАлмаз — 100$").build(),
            ctx -> buy(ctx.player(), "diamond", 100)
        ));

        bind('B', Button.of(
            Item.of(Material.IRON_INGOT).name("§7Железо — 10$").build(),
            ctx -> buy(ctx.player(), "iron", 10)
        ));

        bind('C', Button.of(
            Item.of(Material.GOLD_INGOT).name("§6Золото — 50$").build(),
            ctx -> buy(ctx.player(), "gold", 50)
        ));

        bind('D', Button.of(
            Item.of(Material.BARRIER).name("§cЗакрыть").build()
        ).closeOnClick());
    }
}
```

Символ `.` и пробел — пустые слоты (кнопка не ставится).

### Методы LayoutMenu

| Метод | Описание |
|---|---|
| `LayoutMenu(String title, int rows, String... layout)` | Конструктор. `layout` — строки по 9 символов, по одной на строку |
| `setupLayout()` | Абстрактный — здесь вызываешь `bind()` |
| `bind(char, Button)` | Привязать символ к кнопке |
| `fill(char, Material)` | Shortcut: заполнить символ материалом |
| `fill(char, ItemStack)` | Shortcut: заполнить символ предметом |
| `updateBind(char, Button)` | Обновить кнопку для символа и перерисовать |
| `slotOf(char)` | Номер первого слота с этим символом (-1 если нет) |
| `slotsOf(char)` | Все слоты с этим символом |

**Важно:** количество строк в `layout` должно совпадать с `rows`. Иначе — `IllegalArgumentException`.

---

## 17. ReactiveMenu — декларативный GUI

React-подобный подход: описываешь render-функцию, привязываешь `Reactive`-значения — меню обновляется автоматически.

### Базовый пример

```java
Reactive<Integer> coins = Reactive.of(0);

ReactiveMenu.create("Кошелёк", 3)
    .render(ctx -> {
        ctx.button(13)
           .item(Material.GOLD_INGOT)
           .text("§6Монеты: " + coins.get())
           .onClick(e -> coins.add(10));

        ctx.fill(Material.GRAY_STAINED_GLASS_PANE);
    })
    .bind(coins)  // перерисовка при изменении coins
    .secure()
    .build()
    .open(player);
```

При каждом клике `coins` увеличивается → render-функция перевызывается → текст на кнопке обновляется.

### Пагинация

```java
Reactive<Integer> page = Reactive.of(0);
List<ItemStack> items = getShopItems(); // допустим 90 предметов

ReactiveMenu.create("Каталог", 6)
    .render(ctx -> {
        int offset = page.get() * 45;
        for (int i = 0; i < 45 && offset + i < items.size(); i++) {
            int idx = offset + i;
            ctx.button(i).item(items.get(idx)).onClick(e -> buyItem(e.player(), idx));
        }

        ctx.button(45).item(Material.ARROW).text("← Назад")
           .onClick(e -> { if (page.get() > 0) page.decrement(); });

        ctx.button(53).item(Material.ARROW).text("Вперёд →")
           .onClick(e -> page.increment());

        ctx.border(Material.BLACK_STAINED_GLASS_PANE);
    })
    .bind(page)
    .secure()
    .build()
    .open(player);
```

### Методы ReactiveMenu

| Метод | Описание |
|---|---|
| `ReactiveMenu.create(String title, int rows)` | Создать билдер |
| `render(Consumer<RenderContext>)` | Установить render-функцию |
| `bind(Reactive<?>...)` | Привязать реактивные значения |
| `secure()` | Полная защита |
| `policy(InventoryPolicy...)` | Точечные политики |
| `build()` | Собрать `Menu` |
| `open(Player)` | Shortcut: build() + open() |

### RenderContext — DSL внутри render()

| Метод | Описание |
|---|---|
| `button(int slot)` | Начать объявление кнопки → возвращает `ButtonBuilder` |
| `fill(Material/ItemStack)` | Заполнить все пустые слоты |
| `border(Material/ItemStack)` | Рамка по краям |
| `row(int row, Button)` | Заполнить всю строку одной кнопкой |
| `menu()` | Прямой доступ к Menu |

### ButtonBuilder (внутри RenderContext)

```java
ctx.button(13)
   .item(Material.DIAMOND)     // материал
   .text("§bАлмаз")           // имя (MiniMessage)
   .lore("§7Цена: 100$")      // lore
   .onClick(e -> buy(e))       // обработчик
   .closeOnClick()             // закрыть после клика
   .command("warp shop")       // выполнить команду от лица игрока
   .done();                    // явное завершение (обычно не нужно)
```

`done()` вызывается автоматически при вызове `onClick()`, `closeOnClick()`, `command()` или `item(ItemStack)`.

---

## 18. Button — кнопки меню

### Создание

```java
// Статическая кнопка
Button btn = Button.of(new ItemStack(Material.DIAMOND));

// С обработчиком клика
Button btn = Button.of(diamondItem, ctx -> {
    ctx.player().sendMessage("Клик!");
});

// Динамическая (рендерится каждый раз)
Button btn = Button.dynamic(view -> {
    return Item.of(Material.DIAMOND)
        .name("§bМонеты: " + getCoins(view.getPlayer()))
        .build();
});
```

### Цепочка настроек

```java
Button.of(swordItem)
    .click(ctx -> attack(ctx.player()))
    .closeOnClick()
    .command("warp arena")
    .consoleCommand("give " + player.getName() + " diamond 1")
    .cancel(true)                  // отменить инвентарное событие (по умолчанию true)
    .animate(animation)            // анимация предмета
    .bind(() -> getBalance(player)) // реактивная привязка
    .bind(coins)                   // привязка к Reactive
    .bind(friendsList);            // привязка к ReactiveList
```

### Методы Button

| Метод | Описание |
|---|---|
| `Button.of(ItemStack)` | Статическая кнопка |
| `Button.of(ItemStack, Consumer<ClickContext>)` | С обработчиком |
| `Button.dynamic(Function<MenuView, ItemStack>)` | Динамический рендер |
| `click(Consumer<ClickContext>)` | Обработчик клика |
| `cancel(boolean)` | Отменять InventoryClickEvent (default: true) |
| `command(String)` | Команда от лица игрока |
| `consoleCommand(String)` | Команда от консоли |
| `closeOnClick()` / `closeOnClick(boolean)` | Закрыть меню после клика |
| `animate(Animation)` | Анимация предмета |
| `bind(Supplier<Object>)` | Реактивная привязка (auto-update) |
| `bind(Reactive<?>)` | Привязка к Reactive |
| `bind(ReactiveList<?>)` | Привязка к ReactiveList |
| `bind(ReactiveMap<?,?>)` | Привязка к ReactiveMap |

### ClickContext — контекст клика

```java
Button.of(item, ctx -> {
    Player player = ctx.player();
    MenuView view = ctx.view();

    if (ctx.isLeftClick()) { buy(player); }
    if (ctx.isRightClick()) { showInfo(player); }
    if (ctx.isShiftClick()) { buyStack(player); }

    int slot = ctx.getSlot();
    ClickType type = ctx.getClickType();

    ctx.update();  // перерисовать меню
    ctx.close();   // закрыть
    ctx.back();    // вернуться к предыдущему меню (если openWithHistory)
});
```

| Метод | Описание |
|---|---|
| `player()` | Кликнувший игрок |
| `view()` | `MenuView` текущего меню |
| `event()` / `getClickEvent()` | Сырой `InventoryClickEvent` |
| `isLeftClick()` | ЛКМ |
| `isRightClick()` | ПКМ |
| `isShiftClick()` | Shift |
| `isShiftLeftClick()` / `isShiftRightClick()` | Shift+ЛКМ/ПКМ |
| `isMiddleClick()` | СКМ |
| `isNumberKey()` | Клавиша 1-9 |
| `isDoubleClick()` | Двойной клик |
| `getClickType()` | Сырой `ClickType` |
| `getSlot()` | Номер слота |
| `update()` | Перерисовать меню |
| `close()` | Закрыть |
| `back()` | Навигация назад |

---

## 19. Animation — анимация предметов в меню

Покадровая анимация — предмет в слоте меняется с заданными интервалами.

```java
Animation anim = Animation.of(
    new Frame(Item.of(Material.DIAMOND).name("§b✦").build(), 10),  // 10 тиков
    new Frame(Item.of(Material.GOLD_INGOT).name("§6✦").build(), 10),
    new Frame(Item.of(Material.EMERALD).name("§a✦").build(), 10)
);
// Циклическая по умолчанию

// Одноразовая
Animation once = Animation.once(
    new Frame(openChestItem, 5),
    new Frame(fullChestItem, 20)
);
```

Использование:
```java
Button.of(diamondItem).animate(anim);
```

| Метод Animation | Описание |
|---|---|
| `Animation.of(Frame...)` | Циклическая анимация |
| `Animation.of(List<Frame>, boolean loop)` | С указанием loop |
| `Animation.once(Frame...)` | Одноразовая |
| `getFrames()` | Список кадров |
| `isLoop()` | Циклическая ли |

| Конструктор Frame | Описание |
|---|---|
| `Frame(ItemStack item, long duration)` | Кадр. `duration` в тиках (20 = 1 сек) |
| `getItem()` | Предмет кадра |
| `getDuration()` | Длительность в тиках |

---

## 20. Item — строитель предметов

Fluent builder для `ItemStack`. Поддерживает плейсхолдеры (при `build(player)`).

```java
ItemStack sword = Item.of(Material.DIAMOND_SWORD)
    .name("§bЛедяной клинок")
    .lore("§7Урон: §c15", "§7Замедляет врагов")
    .enchant(Enchantment.SHARPNESS, 5)
    .glow()
    .unbreakable()
    .hideFlags()
    .model(1001)
    .build();
```

### Головы игроков

```java
// По нику
ItemStack head = Item.of(Material.PLAYER_HEAD)
    .skullOwner("Notch")
    .name("§eГолова Notch")
    .build();

// Кастомная текстура (base64)
ItemStack customHead = Item.of(Material.PLAYER_HEAD)
    .skullTexture("eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6...")
    .name("§cОсобая голова")
    .build();
```

### С плейсхолдерами

```java
ItemStack item = Item.of(Material.GOLD_INGOT)
    .name("§6Монеты: {coins}")
    .lore("§7Ранг: {rank}")
    .build(player); // плейсхолдеры подставятся для этого игрока
```

### Методы Item

| Метод | Описание |
|---|---|
| `Item.of(Material)` | Создать билдер |
| `amount(int)` | Количество |
| `name(String)` | Имя (поддерживает `§`-коды и плейсхолдеры) |
| `lore(String...)` / `lore(List<String>)` | Описание |
| `glow()` | Эффект свечения (скрытое зачарование) |
| `enchant(Enchantment, int)` | Зачарование |
| `unbreakable()` | Неразрушимый |
| `addFlags(ItemFlag...)` | Добавить флаги |
| `hideFlags()` | Скрыть все флаги (зачарования, атрибуты и т.д.) |
| `model(int)` | CustomModelData |
| `skullOwner(String)` | Текстура головы по нику |
| `skullTexture(String)` | Кастомная текстура (base64) |
| `build()` | Собрать `ItemStack` |
| `build(Player)` | Собрать с подстановкой плейсхолдеров |

---

## 21. Items — сериализация предметов

Конвертация `ItemStack` ↔ Base64 строка для хранения в БД.

```java
// Сериализация
String data = Items.serialize(itemStack);
// data = "rO0ABXNyABpvcmcuYnVra2l0..."

// Десериализация
ItemStack item = Items.deserialize(data);

// Массив (весь инвентарь)
String invData = Items.serializeArray(player.getInventory().getContents());
ItemStack[] contents = Items.deserializeArray(invData);
```

| Метод | Описание |
|---|---|
| `Items.serialize(ItemStack)` | ItemStack → Base64 строка |
| `Items.deserialize(String)` | Base64 → ItemStack |
| `Items.serializeArray(ItemStack[])` | Массив → Base64 |
| `Items.deserializeArray(String)` | Base64 → массив |

---

## 22. Reactive — реактивные значения

Обёртка над значением с подписками на изменения. Основа для авто-обновления GUI, привязок к плейсхолдерам и стейту.

### Создание

```java
Reactive<Integer> coins = Reactive.of(0);
Reactive<Integer> level = Reactive.ofInt(1);
Reactive<String>  rank  = Reactive.ofString("default");
Reactive<Boolean> vip   = Reactive.ofBool(false);
Reactive<Double>  rate  = Reactive.ofDouble(1.0);
```

### Чтение/запись

```java
int current = coins.get();
coins.set(100);
coins.update(old -> old + 50);  // атомарное обновление
coins.setSilent(200);           // без уведомления подписчиков

// Числовые shortcut-ы
coins.increment();    // +1
coins.decrement();    // -1
coins.add(50);        // +50
```

### Подписки

```java
// При изменении
coins.onChange((oldVal, newVal) -> {
    player.sendMessage("Было " + oldVal + ", стало " + newVal);
});

// При любой установке (даже если значение не изменилось)
coins.onSet(newVal -> {
    log("coins set to " + newVal);
});

// С возможностью отписки
Subscription sub = coins.subscribeChange((old, newV) -> { /* ... */ });
sub.unsubscribe();
```

### Преобразования

```java
// map — производное значение
Reactive<String> display = coins.map(c -> "§6" + c + " монет");

// combine — из двух значений
Reactive<String> status = Reactive.combine(coins, level,
    (c, l) -> "Lv." + l + " (" + c + " coins)");

// distinctUntilChanged — пропускает одинаковые
Reactive<Integer> distinct = coins.distinctUntilChanged();

// throttle — не чаще чем раз в N тиков
Reactive<Integer> throttled = coins.throttle(20); // раз в секунду

// debounce — ждёт N тиков тишины перед обновлением
Reactive<Integer> debounced = coins.debounce(10);
```

### Батчинг (групповые обновления)

```java
coins.beginBatch();
coins.set(100);
coins.set(200);
coins.set(300);
coins.endBatch(); // подписчики получат одно уведомление (300)
```

### Асинхронное вычисление

```java
Reactive<Integer> balance = Reactive.computeAsync(0, () -> {
    return database.getBalance(playerId); // выполнится в async
});
// balance сначала = 0, потом обновится когда запрос завершится

// Обновить позже
balance.refreshAsync(() -> database.getBalance(playerId));
```

### Как плейсхолдер

```java
coins.asPlaceholder("coins"); // теперь {coins} доступен везде
```

### Уничтожение

```java
coins.destroy(); // отписывает всех, уничтожает зависимые reactive
```

| Метод | Описание |
|---|---|
| `get()` / `set(T)` | Чтение/запись |
| `update(Function<T,T>)` | Атомарное обновление |
| `setSilent(T)` | Запись без уведомлений |
| `increment()` / `decrement()` / `add(Number)` | Числовые операции |
| `onChange(BiConsumer<T,T>)` | Подписка (old, new) |
| `onSet(Consumer<T>)` | Подписка на каждый set |
| `subscribeChange(BiConsumer)` → `Subscription` | С возможностью отписки |
| `map(Function<T,R>)` | Производное значение |
| `combine(Reactive<A>, Reactive<B>, BiFunction)` | Комбинация двух |
| `distinctUntilChanged()` | Пропускать дубли |
| `throttle(long ticks)` | Ограничение частоты |
| `debounce(long ticks)` | Debounce |
| `beginBatch()` / `endBatch()` | Группировка обновлений |
| `computeAsync(T default, Supplier<T>)` | Async-вычисление |
| `refreshAsync(Supplier<T>)` | Повторное async-обновление |
| `asPlaceholder(String key)` | Зарегистрировать как плейсхолдер |
| `destroy()` | Очистить все подписки |
| `version()` | Номер версии (инкрементируется при каждом set) |

---

## 23. State — персистентный стейт

Автоматическая сериализация данных в YAML/JSON с кэшированием, dirty-tracking, автосейвом.

### Определение стейта

```java
@State(value = "player-data", autosaveSeconds = 300, backend = State.Backend.YAML)
public class PlayerData {
    public Reactive<Integer> coins = Reactive.of(0);
    public Reactive<Integer> level = Reactive.of(1);
    public Reactive<String> rank = Reactive.ofString("default");
    public List<String> homes = new ArrayList<>();
}
```

| Параметр @State | Описание |
|---|---|
| `value` | Имя папки для хранения |
| `autosaveSeconds` | Интервал автосейва (0 = отключен, default: 300) |
| `backend` | `YAML` или `JSON` |

### Регистрация

```java
States.register(plugin, PlayerData.class);
// или @AutoScan найдёт автоматически
```

### Использование (per-player)

```java
PlayerData data = States.of(player, PlayerData.class);
data.coins.set(500);    // автоматически помечается как dirty → сохранится при автосейве
data.level.increment();
```

### Загрузка с диска (async)

```java
States.load(player, PlayerData.class, data -> {
    // data загружено, мы на main thread
    player.sendMessage("Твой баланс: " + data.coins.get());
});
```

### Сохранение/выгрузка

```java
States.save(player, PlayerData.class);      // async save
States.unload(player, PlayerData.class);     // save + удалить из кэша
States.unloadAll(player);                     // все типы для этого игрока
```

### Глобальный стейт (не per-player)

```java
@State("server-config")
public class ServerData {
    public Reactive<Integer> maxPlayers = Reactive.of(100);
    public Reactive<Boolean> maintenance = Reactive.ofBool(false);
}

ServerData data = States.get(plugin, ServerData.class);
data.maintenance.set(true);
States.saveGlobal(plugin, ServerData.class);
```

### Авто-загрузка при join

```java
Sessions.autoLoad(plugin, PlayerData.class);
// Теперь PlayerData загружается при входе, выгружается при выходе
```

### Все методы States

| Метод | Описание |
|---|---|
| `register(Plugin, Class<T>)` | Зарегистрировать тип стейта |
| `of(Player, Class<T>)` | Получить/создать для игрока (из кэша или default) |
| `of(String key, Class<T>)` | По строковому ключу |
| `get(Plugin, Class<T>)` | Глобальный стейт |
| `load(Player, Class<T>, Consumer<T>)` | Async загрузка с callback |
| `save(Player, Class<T>)` | Async сохранение |
| `unload(Player, Class<T>)` | Save + удалить из кэша |
| `unloadAll(Player)` | Все типы для игрока |
| `delete(String key, Class<T>)` | Удалить файл с диска |
| `exists(String key, Class<T>)` | Есть ли файл на диске |
| `saveAllDirty(Class<T>)` | Сохранить все изменённые экземпляры |
| `saveAll(Class<T>)` | Сохранить все кэшированные |
| `shutdown()` | Сохранить и очистить всё |

---

## 24. Tasks — планировщик задач

Чистый API поверх Bukkit Scheduler.

### Базовое использование

```java
// Синхронная задача с задержкой
Tasks.sync().delay(20).run(() -> player.sendMessage("Через секунду!"));

// Асинхронная
Tasks.async().run(() -> heavyDatabaseWork());

// Таймер (повторяющаяся)
Tasks.sync().delay(0).repeat(20).run(() -> updateScoreboard());
// или shortcut:
Tasks.timer(20).run(() -> updateScoreboard());

// С возможностью отмены
FrameworkTask task = Tasks.sync().repeat(20).runTracked(() -> tick());
task.cancel();
```

### Методы

| Метод | Описание |
|---|---|
| `Tasks.sync()` | Билдер синхронной задачи (main thread) |
| `Tasks.async()` | Билдер асинхронной задачи |
| `Tasks.timer(long ticks)` | Shortcut для `sync().repeat(ticks)` |
| `Tasks.compute(Supplier<T>)` | Async-вычисление → `AsyncChain<T>` |

### TaskBuilder

| Метод | Описание |
|---|---|
| `delay(long ticks)` | Задержка перед запуском |
| `repeat(long ticks)` | Интервал повторения |
| `run(Runnable)` | Запустить (возвращает `BukkitTask`) |
| `runTracked(Runnable)` | Запустить (возвращает `FrameworkTask` с tracking) |

---

## 25. AsyncChain — безопасные async-цепочки

Вычисление в async → результат в sync. Без ручной работы с потоками.

```java
Tasks.compute(() -> database.getBalance(uuid))
     .thenSync(balance -> player.sendMessage("Баланс: " + balance));
```

### Цепочка преобразований

```java
Tasks.compute(() -> loadRawData(uuid))
     .thenAsync(raw -> enrichWithAPI(raw))    // ещё один async шаг
     .thenSync(enriched -> applyToPlayer(player, enriched));
```

### Обработка ошибок

```java
Tasks.compute(() -> riskyOperation())
     .thenSync(result -> useResult(result))
     .onError(error -> player.sendMessage("Ошибка: " + error.getMessage()));
```

### Таймаут

```java
Tasks.compute(() -> slowExternalAPI())
     .timeout(5, TimeUnit.SECONDS)
     .thenSync(result -> use(result))
     .onTimeout(() -> player.sendMessage("Превышено время ожидания"));
```

### Отмена

```java
AsyncChain<?> chain = Tasks.compute(() -> longTask());
chain.cancel();
```

| Метод | Описание |
|---|---|
| `thenSync(Consumer<T>)` | Обработать результат в main thread (запускает цепочку) |
| `thenAsync(Function<T,R>)` | Преобразовать в async → новый `AsyncChain<R>` |
| `onError(Consumer<Throwable>)` | Обработка ошибок (main thread) |
| `timeout(long, TimeUnit)` | Установить таймаут |
| `onTimeout(Runnable)` | Обработка таймаута (main thread) |
| `cancel()` | Отменить |

---

## 26. Debug — отладка

### Включение

```java
Debug.enable();
```

### Замер производительности

```java
Debug.trackTime("shop-update", () -> updateShop());

// Или manual start/end
long start = Debug.startTiming();
doWork();
Debug.endTiming("my-work", start);

// Try-with-resources
try (var scope = Debug.trace("complex-work")) {
    doComplexWork();
}

// С возвратом значения
int result = Debug.trace("compute", () -> heavyComputation());
```

### Отчёт

```java
Debug.report(sender);  // отправляет в чат: память, TPS, игроки, плагины, тайминги
Debug.doctor(sender, plugin); // расширенный: + сервисы, reactive bindings, задачи, GUI метрики
```

### Методы

| Метод | Описание |
|---|---|
| `enable()` / `disable()` / `toggle()` | Управление debug-режимом |
| `isEnabled()` | Включен ли |
| `trackTime(String, Runnable)` | Замерить выполнение |
| `startTiming()` / `endTiming(String, long)` | Ручные тайминги |
| `trace(String)` → `TraceScope` | Try-with-resources тайминг |
| `trace(String, Supplier<T>)` → `T` | Тайминг с возвратом |
| `report(CommandSender)` | Системный отчёт |
| `doctor(CommandSender, Plugin)` | Расширенный отчёт |
| `timingSummary()` | `Map<String, String>` всех таймингов |
| `resetTimings()` | Сбросить тайминги |

---

## 27. Модули (BSModule, ModuleManager)

BSLib использует модульную архитектуру внутри себя. Ты можешь создавать свои модули для организации крупных плагинов.

Регистрация модуля в плагине:
```java
@Override
protected void enable() {
    registerModule(new MyCustomModule());
}
```

Проверка модуля:
```java
if (BSLib.isModuleEnabled("my-module")) { /* ... */ }
BSModule module = BSLib.getModule("my-module");
```

Модули — это продвинутая фича. Для большинства плагинов достаточно `FrameworkPlugin` + `@AutoScan`.

---

## 28. ApiStatus — маркеры стабильности API

```java
@ApiStatus.Internal   // внутренний — может измениться без предупреждения
@ApiStatus.Experimental(since = "1.0", notes = "может быть удалён")
```

Если видишь `@Internal` на классе/методе — не используй в своём плагине, он может сломаться при обновлении BSLib.

---

## Практический пример: плагин экономики

```java
@AutoScan
public final class EcoPlugin extends FrameworkPlugin {}
```

```java
@State("eco-data")
public class EcoData {
    public Reactive<Integer> balance = Reactive.of(100);
}
```

```java
@Service
public class EcoService {
    public void give(Player p, int amount) {
        EcoData data = States.of(p, EcoData.class);
        data.balance.add(amount);
    }

    public int balance(Player p) {
        return States.of(p, EcoData.class).balance.get();
    }
}
```

```java
@Command("eco")
@Permission("eco.admin")
public class EcoCommands {
    @Inject EcoService eco;

    @Command("give")
    @PlayerOnly
    public void give(Player sender, Player target, @Arg int amount) {
        eco.give(target, amount);
        Msg.of("<green>Выдано " + amount + " монет для " + target.getName()).send(sender);
    }

    @Command("balance")
    @PlayerOnly
    public void balance(Player sender) {
        Msg.of("<gold>Баланс: " + eco.balance(sender)).send(sender);
    }

    @Command("top")
    @PlayerOnly
    public void top(Player sender) {
        new EcoTopMenu(eco).open(sender);
    }
}
```

```java
public class EcoTopMenu extends LayoutMenu {
    private final EcoService eco;

    public EcoTopMenu(EcoService eco) {
        super("§6Топ баланса", 3,
            "#########",
            "#ABCDE.#",
            "#########"
        );
        this.eco = eco;
    }

    @Override
    protected void setupLayout() {
        fill('#', Material.GOLD_NUGGET);
        // Здесь заполняешь A-E данными из eco
    }
}
```

Четыре файла — полноценный плагин экономики с командами, GUI, DI, персистентным стейтом и реактивностью.
