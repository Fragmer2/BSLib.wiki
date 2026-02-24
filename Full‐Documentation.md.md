<html>
<body>
<!--StartFragment--><html><head></head><body><h1>BSLib — Полная документация для разработчиков</h1>
<blockquote>
<p><strong>Версия:</strong> 1.0.0-SNAPSHOT<br>
<strong>Платформа:</strong> Paper 1.21.1+<br>
<strong>Java:</strong> 21+<br>
<strong>Автор:</strong> fragmer2</p>
</blockquote>
<hr>
<h2>Содержание</h2>
<ol>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#1-%D0%B2%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%B0%D1%80%D1%85%D0%B8%D1%82%D0%B5%D0%BA%D1%82%D1%83%D1%80%D0%B0">Введение и архитектура</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#2-%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-bslib">Подключение BSLib</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#3-frameworkplugin--%D0%BE%D1%81%D0%BD%D0%BE%D0%B2%D0%B0-%D0%BF%D0%BB%D0%B0%D0%B3%D0%B8%D0%BD%D0%B0">FrameworkPlugin — основа плагина</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#4-autoscan--%D0%BD%D1%83%D0%BB%D0%B5%D0%B2%D0%BE%D0%B9-%D0%B1%D0%BE%D0%B9%D0%BB%D0%B5%D1%80%D0%BF%D0%BB%D0%B5%D0%B9%D1%82">AutoScan — нулевой бойлерплейт</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#5-dependency-injection-di">Dependency Injection (DI)</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#6-%D0%BA%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4%D1%8B">Команды</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#7-%D0%BA%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F">Конфигурация</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#8-gui-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%BC%D0%B5%D0%BD%D1%8E">GUI-система (меню)</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#9-reactive--%D1%80%D0%B5%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%BD%D1%8B%D0%B5-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D1%8F">Reactive — реактивные значения</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#10-reactivelist-%D0%B8-reactivemap">ReactiveList и ReactiveMap</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#11-reactivebinding--%D0%BF%D1%80%D0%B8%D0%B2%D1%8F%D0%B7%D0%BA%D0%B8-%D0%BA-ui">ReactiveBinding — привязки к UI</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#12-reactivemenu--%D0%B4%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%82%D0%B8%D0%B2%D0%BD%D1%8B%D0%B5-gui">ReactiveMenu — декларативные GUI</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#13-event-api--%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D1%8F">Event API — события</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#14-bus--%D0%BC%D0%B5%D0%B6%D0%BF%D0%BB%D0%B0%D0%B3%D0%B8%D0%BD%D0%BD%D0%B0%D1%8F-%D1%88%D0%B8%D0%BD%D0%B0">Bus — межплагинная шина</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#15-%D1%81%D0%B5%D1%81%D1%81%D0%B8%D0%B8-%D0%B8%D0%B3%D1%80%D0%BE%D0%BA%D0%BE%D0%B2">Сессии игроков</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#16-state--%D0%BF%D0%B5%D1%80%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BD%D1%82%D0%BD%D0%BE%D0%B5-%D1%81%D0%BE%D1%81%D1%82%D0%BE%D1%8F%D0%BD%D0%B8%D0%B5">State — персистентное состояние</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#17-tasks--%D0%BF%D0%BB%D0%B0%D0%BD%D0%B8%D1%80%D0%BE%D0%B2%D1%89%D0%B8%D0%BA-%D0%B7%D0%B0%D0%B4%D0%B0%D1%87">Tasks — планировщик задач</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#18-asyncchain--%D0%B1%D0%B5%D0%B7%D0%BE%D0%BF%D0%B0%D1%81%D0%BD%D1%8B%D0%B5-%D1%86%D0%B5%D0%BF%D0%BE%D1%87%D0%BA%D0%B8">AsyncChain — безопасные цепочки</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#19-thread-safety--async-%D1%83%D1%82%D0%B8%D0%BB%D0%B8%D1%82%D1%8B">Thread Safety — Async утилиты</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#20-%D0%BA%D1%83%D0%BB%D0%B4%D0%B0%D1%83%D0%BD%D1%8B">Кулдауны</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#21-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D0%BD%D0%B8%D1%8F-%D0%B8-%D0%BB%D0%BE%D0%BA%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F-msg">Сообщения и локализация (Msg)</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#22-%D0%BF%D0%BB%D0%B5%D0%B9%D1%81%D1%85%D0%BE%D0%BB%D0%B4%D0%B5%D1%80%D1%8B">Плейсхолдеры</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#23-item-builder">Item Builder</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#24-item-serialization">Item Serialization</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#25-interaction-api">Interaction API</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#26-feature-flags">Feature Flags</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#27-%D0%BC%D0%BE%D0%B4%D1%83%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0">Модульная система</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#28-services--%D0%B3%D0%BB%D0%BE%D0%B1%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D1%80%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%BE%D0%B2">Services — глобальный реестр сервисов</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#29-debug-%D0%B8-%D0%B4%D0%B8%D0%B0%D0%B3%D0%BD%D0%BE%D1%81%D1%82%D0%B8%D0%BA%D0%B0">Debug и диагностика</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#30-lifecycle-%D1%85%D1%83%D0%BA%D0%B8">Lifecycle-хуки</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#31-live-reload">Live Reload</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#32-capability-registry">Capability Registry</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#33-pluginmessagebus">PluginMessageBus</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#34-remotebridge">RemoteBridge</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#35-%D0%B0%D0%BD%D0%BD%D0%BE%D1%82%D0%B0%D1%86%D0%B8%D0%B8-api-status">Аннотации API Status</a></li>
<li><a href="https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#36-%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0">Структура проекта</a></li>
</ol>
<hr>
<h2>1. Введение и архитектура</h2>
<p>BSLib — фреймворк для разработки плагинов Paper, устраняющий бойлерплейт-код. Архитектура разделена на два модуля Maven:</p>
<ul>
<li><strong><code>bslib-api</code></strong> — все интерфейсы, аннотации, утилиты. Зависимость для плагинов-потребителей.</li>
<li><strong><code>bslib-paper</code></strong> — runtime-реализация. Содержит <code>BSLibPlugin</code>, GUI-менеджер, реализацию команд. Шейдит <code>bslib-api</code> внутрь JAR.</li>
</ul>
<h3>Что даёт BSLib:</h3>
<ul>
<li><strong>DI-контейнер</strong> — <code>@Inject</code>, <code>@Service</code>, <code>ServiceContainer</code></li>
<li><strong>Команды</strong> — аннотационная регистрация <code>@Command</code>, <code>@Subcommand</code>, автоматические конвертеры и tab-completion</li>
<li><strong>GUI</strong> — <code>Menu</code>, <code>LayoutMenu</code>, <code>ReactiveMenu</code> с автообновлением, навигацией, анимацией</li>
<li><strong>Reactive</strong> — наблюдаемые значения <code>Reactive&lt;T&gt;</code>, <code>ReactiveList&lt;T&gt;</code>, <code>ReactiveMap&lt;K,V&gt;</code></li>
<li><strong>Состояние</strong> — <code>@State</code> с автосохранением, async I/O, dirty tracking</li>
<li><strong>Сессии</strong> — <code>Sessions.of(player)</code> с хуками join/quit</li>
<li><strong>Задачи</strong> — <code>Tasks.sync()</code>, <code>Tasks.async()</code>, <code>Tasks.compute()</code> с цепочками</li>
<li><strong>Конфиг</strong> — <code>Config.of()</code> с dot-notation и auto-reload при изменении файла</li>
<li><strong>Сообщения</strong> — <code>Msg.key()</code> с MiniMessage, плейсхолдерами, многоязычностью</li>
<li><strong>События</strong> — <code>Events.listen()</code> fluent API + <code>Bus</code> межплагинная шина</li>
<li><strong>Feature Flags</strong> — runtime toggle фич через конфиг</li>
<li><strong>Debug</strong> — <code>/bslib debug</code>, <code>/bslib doctor</code>, GUI Inspector</li>
</ul>
<hr>
<h2>2. Подключение BSLib</h2>
<h3>Maven (pom.xml вашего плагина)</h3>
<pre><code class="language-xml">&lt;repositories&gt;
    &lt;repository&gt;
        &lt;id&gt;papermc&lt;/id&gt;
        &lt;url&gt;https://repo.papermc.io/repository/maven-public/&lt;/url&gt;
    &lt;/repository&gt;
&lt;/repositories&gt;

&lt;dependencies&gt;
    &lt;!-- Paper API --&gt;
    &lt;dependency&gt;
        &lt;groupId&gt;io.papermc.paper&lt;/groupId&gt;
        &lt;artifactId&gt;paper-api&lt;/artifactId&gt;
        &lt;version&gt;1.21.1-R0.1-SNAPSHOT&lt;/version&gt;
        &lt;scope&gt;provided&lt;/scope&gt;
    &lt;/dependency&gt;

    &lt;!-- BSLib API --&gt;
    &lt;dependency&gt;
        &lt;groupId&gt;io.github.fragmer2&lt;/groupId&gt;
        &lt;artifactId&gt;bslib-api&lt;/artifactId&gt;
        &lt;version&gt;1.0.0-SNAPSHOT&lt;/version&gt;
        &lt;scope&gt;provided&lt;/scope&gt;
    &lt;/dependency&gt;
&lt;/dependencies&gt;
</code></pre>
<h3>plugin.yml вашего плагина</h3>
<pre><code class="language-yaml">name: MyPlugin
version: 1.0.0
main: com.example.myplugin.MyPlugin
api-version: "1.21"
depend: [BSLib]  # BSLib должен загрузиться первым
</code></pre>
<hr>
<h2>3. FrameworkPlugin — основа плагина</h2>
<p><strong>Файл:</strong> <code>io.github.fragmer2.bslib.api.FrameworkPlugin</code></p>
<p><code>FrameworkPlugin</code> заменяет <code>JavaPlugin</code>. Автоматически:</p>
<ul>
<li>Инжектит зависимости (<code>@Inject</code>)</li>
<li>Получает <code>CommandRegistry</code></li>
<li>Вызывает <code>@OnEnable</code>, <code>@OnDisable</code>, <code>@OnReload</code> хуки</li>
<li>Очищает все ресурсы при отключении</li>
</ul>
<h3>Минимальный плагин (ручной режим)</h3>
<pre><code class="language-java">package com.example.myplugin;

import io.github.fragmer2.bslib.api.FrameworkPlugin;
import io.github.fragmer2.bslib.api.config.Config;
import io.github.fragmer2.bslib.api.di.Inject;

public class MyPlugin extends FrameworkPlugin {

    @Inject SomeService someService; // автоматически инжектится

    private Config settings;

    @Override
    protected void enable() {
        // Загрузить конфиг
        settings = config("settings.yml");

        // Зарегистрировать команды (объект получит @Inject автоматически)
        registerCommands(new MyCommands());

        // Зарегистрировать слушатели (объект получит @Inject автоматически)
        registerListener(new MyListener());
    }

    @Override
    protected void disable() {
        // Опционально: ваша логика отключения
    }
}
</code></pre>
<h3>Ключевые методы FrameworkPlugin</h3>

Метод | Описание
-- | --
enable() | Переопределите для ручной регистрации. Вызывается после DI и AutoScan.
disable() | Переопределите для своей очистки. Вызывается перед стандартной очисткой.
config(String fileName) | Создать/загрузить конфиг с авто-перезагрузкой.
config() | Шорткат для config("config.yml").
registerCommands(Object...) | Зарегистрировать обработчики команд. Автоматически инжектит зависимости.
registerListener(Listener...) | Зарегистрировать слушателей событий. Автоматически инжектит зависимости.
registerModule(BSModule) | Зарегистрировать и включить модуль.
manage(T object) | Зарегистрировать объект для DI и lifecycle (инжекция + хуки).
commands() | Получить CommandRegistry этого плагина.
liveReload() | Горячая перезагрузка: конфиги + re-inject + @OnReload.
hardReload() | Полная перезагрузка: отключить всё → пересканировать → включить заново.
reload() | Лёгкая перезагрузка: конфиги + @OnReload хуки.


<hr>
<h2>30. Lifecycle-хуки</h2>
<p><strong>Файлы:</strong></p>
<ul>
<li><code>io.github.fragmer2.bslib.api.lifecycle.OnEnable</code></li>
<li><code>io.github.fragmer2.bslib.api.lifecycle.OnDisable</code></li>
<li><code>io.github.fragmer2.bslib.api.lifecycle.OnReload</code></li>
</ul>
<pre><code class="language-java">import io.github.fragmer2.bslib.api.lifecycle.OnEnable;
import io.github.fragmer2.bslib.api.lifecycle.OnDisable;
import io.github.fragmer2.bslib.api.lifecycle.OnReload;

public class MyService {

    @OnEnable
    public void startup() {
        // Вызывается при включении плагина
        // (после enable(), для всех managed объектов)
    }

    @OnDisable
    public void shutdown() {
        // Вызывается при отключении плагина
        // (после disable(), для всех managed объектов)
    }

    @OnReload
    public void reload() {
        // Вызывается при /bslib reload &lt;plugin&gt;
        // (после перезагрузки конфигов)
    }
}
</code></pre>
<p>Хуки вызываются для:</p>
<ul>
<li>Самого <code>FrameworkPlugin</code></li>
<li>Всех объектов из <code>registerCommands()</code>, <code>registerListener()</code>, <code>manage()</code></li>
<li>Всех объектов, найденных через <code>@AutoScan</code></li>
</ul>
<hr>
<h2>31. Live Reload</h2>
<pre><code class="language-java">// Из кода:
FrameworkPlugin plugin = ...;

// Лёгкая: конфиги + re-inject + @OnReload
plugin.reload();

// Горячая: конфиги + re-inject + @OnReload + пересоздание меню
plugin.liveReload();

// Полная: отключить всё → пересканировать → включить заново
plugin.hardReload();
</code></pre>
<p>Или через команды:</p>
<pre><code>/bslib reload MyPlugin       — liveReload
/bslib reload hard MyPlugin  — hardReload
</code></pre>
<hr>
<h2>32. Capability Registry</h2>
<p><strong>Файл:</strong> <code>io.github.fragmer2.bslib.api.capability.PluginCapabilityRegistry</code></p>
<p>Экспериментальный реестр возможностей плагинов:</p>
<pre><code class="language-java">import io.github.fragmer2.bslib.api.capability.PluginCapabilityRegistry;

// Плагин объявляет свои возможности
PluginCapabilityRegistry.provide("MyPlugin", "economy", "shops");

// Плагин объявляет требования
PluginCapabilityRegistry.require("ShopAddon", "economy");

// Проверка
List&lt;String&gt; missing = PluginCapabilityRegistry.validateMissing("ShopAddon");
if (!missing.isEmpty()) {
    getLogger().warning("Missing: " + missing);
}

Set&lt;String&gt; provided = PluginCapabilityRegistry.providedBy("MyPlugin");
</code></pre>
<hr>
<h2>33. PluginMessageBus</h2>
<p><strong>Файл:</strong> <code>io.github.fragmer2.bslib.api.messaging.PluginMessageBus</code></p>
<p>Локальная межплагинная шина сообщений по топикам:</p>
<pre><code class="language-java">import io.github.fragmer2.bslib.api.messaging.PluginMessageBus;

// Подписка
PluginMessageBus.subscribe("economy.update", (Object payload) -&gt; {
    Map&lt;String, Object&gt; data = (Map&lt;String, Object&gt;) payload;
    // обработка
});

// Публикация
PluginMessageBus.publish("economy.update", Map.of("player", "Steve", "amount", 500));

// Очистка
PluginMessageBus.clearTopic("economy.update");
PluginMessageBus.clearAll();
</code></pre>
<hr>
<h2>34. RemoteBridge</h2>
<p><strong>Файл:</strong> <code>io.github.fragmer2.bslib.api.messaging.RemoteBridge</code></p>
<p>SPI для будущей Redis/WebSocket синхронизации:</p>
<pre><code class="language-java">import io.github.fragmer2.bslib.api.messaging.RemoteBridge;

public class RedisRemoteBridge implements RemoteBridge {
    @Override
    public void publish(String channel, String payload) {
        // Redis publish
    }

    @Override
    public void subscribe(String channel, java.util.function.Consumer&lt;String&gt; consumer) {
        // Redis subscribe
    }

    @Override
    public boolean isConnected() {
        return redisClient.isConnected();
    }
}
</code></pre>
<hr>
<h2>35. Аннотации API Status</h2>
<p><strong>Файл:</strong> <code>io.github.fragmer2.bslib.api.annotation.ApiStatus</code></p>
<pre><code class="language-java">import io.github.fragmer2.bslib.api.annotation.ApiStatus;

@ApiStatus.Internal        // внутренний API, может измениться
public class InternalImpl { ... }

@ApiStatus.Experimental(since = "1.0.1", notes = "Может измениться")
public class BetaFeature { ... }
</code></pre>
<hr>
<h2>36. Структура проекта</h2>
<pre><code>bslib/
├── pom.xml                          # Родительский POM (Java 21, Paper 1.21.1)
├── bslib-api/                       # API модуль (интерфейсы, аннотации, утилиты)
│   ├── pom.xml
│   └── src/main/java/io/github/fragmer2/bslib/
│       ├── api/
│       │   ├── BSLib.java                    # Главная точка входа
│       │   ├── FrameworkPlugin.java          # Базовый класс плагина
│       │   ├── GuiManagerProvider.java       # Абстракция GuiManager
│       │   ├── animation/
│       │   │   ├── Animation.java            # Анимация кнопок
│       │   │   └── Frame.java                # Кадр анимации
│       │   ├── annotation/
│       │   │   └── ApiStatus.java            # @Internal, @Experimental
│       │   ├── button/
│       │   │   ├── Button.java               # Кнопка GUI
│       │   │   └── ClickContext.java          # Контекст клика
│       │   ├── capability/
│       │   │   └── PluginCapabilityRegistry.java
│       │   ├── command/
│       │   │   ├── Arg.java                  # Аннотация аргумента
│       │   │   ├── Command.java              # Аннотация команды
│       │   │   ├── CommandRegistry.java       # Интерфейс реестра
│       │   │   ├── CommandRegistryFactory.java
│       │   │   ├── ConsoleOnly.java
│       │   │   ├── Cooldown.java
│       │   │   ├── JoinArgs.java
│       │   │   ├── Optional.java
│       │   │   ├── Permission.java
│       │   │   ├── PlayerOnly.java
│       │   │   ├── Subcommand.java
│       │   │   ├── TabComplete.java
│       │   │   └── TabType.java
│       │   ├── config/
│       │   │   └── Config.java               # Конфигурация
│       │   ├── cooldown/
│       │   │   └── Cooldowns.java             # Кулдауны
│       │   ├── debug/
│       │   │   ├── Debug.java                 # Отладка, тайминги
│       │   │   └── GuiInspector.java          # GUI Inspector
│       │   ├── di/
│       │   │   ├── Inject.java                # @Inject
│       │   │   ├── Service.java               # @Service
│       │   │   └── ServiceContainer.java      # DI-контейнер
│       │   ├── event/
│       │   │   ├── Bus.java                   # Шина событий
│       │   │   └── Events.java                # Fluent listener API
│       │   ├── feature/
│       │   │   └── Features.java              # Feature flags
│       │   ├── interaction/
│       │   │   └── Interact.java              # Interaction API
│       │   ├── item/
│       │   │   ├── Item.java                  # Item builder
│       │   │   └── Items.java                 # Item serialization
│       │   ├── lifecycle/
│       │   │   ├── AutoScan.java              # @AutoScan
│       │   │   ├── EventListener.java         # @EventListener
│       │   │   ├── OnDisable.java
│       │   │   ├── OnEnable.java
│       │   │   ├── OnReload.java
│       │   │   └── PluginScanner.java         # Сканер классов
│       │   ├── menu/
│       │   │   ├── InventoryPolicy.java       # Политики безопасности
│       │   │   ├── LayoutMenu.java            # Меню по шаблону
│       │   │   ├── Menu.java                  # Базовое меню
│       │   │   ├── MenuView.java              # Интерфейс представления
│       │   │   └── ReactiveMenu.java          # Декларативное меню
│       │   ├── message/
│       │   │   └── Msg.java                   # Сообщения, локализация
│       │   ├── messaging/
│       │   │   ├── PluginMessageBus.java      # Локальная шина
│       │   │   └── RemoteBridge.java          # SPI для удалённых мостов
│       │   ├── module/
│       │   │   ├── AbstractModule.java
│       │   │   ├── BSModule.java
│       │   │   ├── Module.java                # Альтернативный интерфейс
│       │   │   ├── ModuleContext.java
│       │   │   ├── ModuleManager.java
│       │   │   └── ModuleRegistry.java
│       │   ├── placeholder/
│       │   │   ├── PlaceholderRegistry.java   # Интерфейс
│       │   │   └── Placeholders.java          # Фасад
│       │   ├── reactive/
│       │   │   ├── Reactive.java              # Реактивное значение
│       │   │   ├── ReactiveBinding.java       # Привязки к UI
│       │   │   ├── ReactiveList.java          # Реактивный список
│       │   │   ├── ReactiveMap.java           # Реактивная карта
│       │   │   └── Subscription.java          # Отписка
│       │   ├── service/
│       │   │   └── Services.java              # Глобальный реестр
│       │   ├── session/
│       │   │   ├── Session.java               # Данные сессии
│       │   │   └── Sessions.java              # Менеджер сессий
│       │   ├── state/
│       │   │   ├── State.java                 # @State
│       │   │   ├── StateKey.java              # @StateKey
│       │   │   ├── StateManager.java          # Менеджер типа
│       │   │   ├── StateSerializer.java       # Сериализация
│       │   │   └── States.java                # Фасад
│       │   ├── task/
│       │   │   ├── BukkitSchedulerAdapter.java
│       │   │   ├── FrameworkTask.java
│       │   │   ├── SchedulerAdapter.java
│       │   │   └── Tasks.java                 # Планировщик
│       │   └── thread/
│       │       ├── Async.java                 # Thread safety
│       │       └── AsyncChain.java            # Async цепочки
│       └── internal/
│           ├── error/
│           │   └── FrameworkExceptionHandler.java
│           └── package-info.java
│
└── bslib-paper/                     # Runtime плагин
    ├── pom.xml                      # Шейдит bslib-api
    └── src/main/
        ├── java/io/github/fragmer2/bslib/paper/
        │   ├── BSLibPlugin.java              # Главный плагин
        │   ├── PaperGuiManager.java          # Адаптер GuiManager
        │   ├── command/
        │   │   ├── CooldownManager.java
        │   │   ├── PaperCommandRegistry.java  # Реализация команд
        │   │   └── PaperCommandRegistryFactory.java
        │   ├── gui/
        │   │   ├── GuiManager.java            # Реализация GUI
        │   │   └── MenuViewImpl.java          # Реализация MenuView
        │   ├── module/
        │   │   ├── PaperModule.java
        │   │   ├── PaperModuleContext.java
        │   │   ├── PaperModuleManager.java
        │   │   └── PaperModuleRegistry.java
        │   └── placeholder/
        │       └── PaperPlaceholderRegistry.java
        └── resources/
            └── plugin.yml
</code></pre>
<hr>
<h2>Быстрый старт: полный плагин за 5 минут</h2>
<pre><code class="language-java">// ===== Plugin.java =====
package com.example.demo;

import io.github.fragmer2.bslib.api.FrameworkPlugin;
import io.github.fragmer2.bslib.api.lifecycle.AutoScan;

@AutoScan
public final class DemoPlugin extends FrameworkPlugin {}

// ===== DemoCommands.java =====
package com.example.demo;

import io.github.fragmer2.bslib.api.command.*;
import org.bukkit.entity.Player;

@Command(value = "demo", description = "Demo commands")
public class DemoCommands {

    @Subcommand("hello")
    @PlayerOnly
    public void hello(Player sender) {
        sender.sendMessage("§aHello from BSLib!");
    }

    @Subcommand("menu")
    @PlayerOnly
    public void menu(Player sender) {
        new DemoMenu().open(sender);
    }
}

// ===== DemoMenu.java =====
package com.example.demo;

import io.github.fragmer2.bslib.api.menu.LayoutMenu;
import io.github.fragmer2.bslib.api.button.Button;
import io.github.fragmer2.bslib.api.item.Item;
import org.bukkit.Material;

public class DemoMenu extends LayoutMenu {
    public DemoMenu() {
        super("§6Demo Menu", 3,
            "#########",
            "#..A..B.#",
            "#########"
        );
        secure();
    }

    @Override
    protected void setupLayout() {
        fill('#', Material.GRAY_STAINED_GLASS_PANE);
        bind('A', Button.of(
            Item.of(Material.DIAMOND).name("§bInfo").lore("§7Click me!").build()
        ).click(ctx -&gt; ctx.player().sendMessage("§bYou clicked the diamond!")));

        bind('B', Button.of(
            Item.of(Material.BARRIER).name("§cClose").build()
        ).click(ctx -&gt; ctx.close()));
    }
}

// ===== DemoListener.java =====
package com.example.demo;

import io.github.fragmer2.bslib.api.lifecycle.EventListener;
import org.bukkit.event.EventHandler;
import org.bukkit.event.player.PlayerJoinEvent;

@EventListener
public class DemoListener {
    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        event.getPlayer().sendMessage("§aWelcome! Use /demo for commands.");
    }
}
</code></pre>
<p><strong>plugin.yml:</strong></p>
<pre><code class="language-yaml">name: DemoPlugin
version: 1.0.0
main: com.example.demo.DemoPlugin
api-version: "1.21"
depend: [BSLib]
</code></pre>
<p>Всё. Три класса, нулевой бойлерплейт. BSLib найдёт и зарегистрирует всё автоматически.</p></body></html><!--EndFragment-->
</body>
</html># BSLib — Полная документация для разработчиков

> **Версия:** 1.0.0-SNAPSHOT  
> **Платформа:** Paper 1.21.1+  
> **Java:** 21+  
> **Автор:** fragmer2

---

## Содержание

1. [[Введение и архитектура](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#1-%D0%B2%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%B0%D1%80%D1%85%D0%B8%D1%82%D0%B5%D0%BA%D1%82%D1%83%D1%80%D0%B0)](#1-введение-и-архитектура)
2. [[Подключение BSLib](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#2-%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-bslib)](#2-подключение-bslib)
3. [[FrameworkPlugin — основа плагина](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#3-frameworkplugin--%D0%BE%D1%81%D0%BD%D0%BE%D0%B2%D0%B0-%D0%BF%D0%BB%D0%B0%D0%B3%D0%B8%D0%BD%D0%B0)](#3-frameworkplugin--основа-плагина)
4. [[AutoScan — нулевой бойлерплейт](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#4-autoscan--%D0%BD%D1%83%D0%BB%D0%B5%D0%B2%D0%BE%D0%B9-%D0%B1%D0%BE%D0%B9%D0%BB%D0%B5%D1%80%D0%BF%D0%BB%D0%B5%D0%B9%D1%82)](#4-autoscan--нулевой-бойлерплейт)
5. [[Dependency Injection (DI)](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#5-dependency-injection-di)](#5-dependency-injection-di)
6. [[Команды](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#6-%D0%BA%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4%D1%8B)](#6-команды)
7. [[Конфигурация](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#7-%D0%BA%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F)](#7-конфигурация)
8. [[GUI-система (меню)](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#8-gui-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%BC%D0%B5%D0%BD%D1%8E)](#8-gui-система-меню)
9. [[Reactive — реактивные значения](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#9-reactive--%D1%80%D0%B5%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%BD%D1%8B%D0%B5-%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D1%8F)](#9-reactive--реактивные-значения)
10. [[ReactiveList и ReactiveMap](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#10-reactivelist-%D0%B8-reactivemap)](#10-reactivelist-и-reactivemap)
11. [[ReactiveBinding — привязки к UI](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#11-reactivebinding--%D0%BF%D1%80%D0%B8%D0%B2%D1%8F%D0%B7%D0%BA%D0%B8-%D0%BA-ui)](#11-reactivebinding--привязки-к-ui)
12. [[ReactiveMenu — декларативные GUI](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#12-reactivemenu--%D0%B4%D0%B5%D0%BA%D0%BB%D0%B0%D1%80%D0%B0%D1%82%D0%B8%D0%B2%D0%BD%D1%8B%D0%B5-gui)](#12-reactivemenu--декларативные-gui)
13. [[Event API — события](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#13-event-api--%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D1%8F)](#13-event-api--события)
14. [[Bus — межплагинная шина](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#14-bus--%D0%BC%D0%B5%D0%B6%D0%BF%D0%BB%D0%B0%D0%B3%D0%B8%D0%BD%D0%BD%D0%B0%D1%8F-%D1%88%D0%B8%D0%BD%D0%B0)](#14-bus--межплагинная-шина)
15. [[Сессии игроков](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#15-%D1%81%D0%B5%D1%81%D1%81%D0%B8%D0%B8-%D0%B8%D0%B3%D1%80%D0%BE%D0%BA%D0%BE%D0%B2)](#15-сессии-игроков)
16. [[State — персистентное состояние](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#16-state--%D0%BF%D0%B5%D1%80%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BD%D1%82%D0%BD%D0%BE%D0%B5-%D1%81%D0%BE%D1%81%D1%82%D0%BE%D1%8F%D0%BD%D0%B8%D0%B5)](#16-state--персистентное-состояние)
17. [[Tasks — планировщик задач](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#17-tasks--%D0%BF%D0%BB%D0%B0%D0%BD%D0%B8%D1%80%D0%BE%D0%B2%D1%89%D0%B8%D0%BA-%D0%B7%D0%B0%D0%B4%D0%B0%D1%87)](#17-tasks--планировщик-задач)
18. [[AsyncChain — безопасные цепочки](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#18-asyncchain--%D0%B1%D0%B5%D0%B7%D0%BE%D0%BF%D0%B0%D1%81%D0%BD%D1%8B%D0%B5-%D1%86%D0%B5%D0%BF%D0%BE%D1%87%D0%BA%D0%B8)](#18-asyncchain--безопасные-цепочки)
19. [[Thread Safety — Async утилиты](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#19-thread-safety--async-%D1%83%D1%82%D0%B8%D0%BB%D0%B8%D1%82%D1%8B)](#19-thread-safety--async-утилиты)
20. [[Кулдауны](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#20-%D0%BA%D1%83%D0%BB%D0%B4%D0%B0%D1%83%D0%BD%D1%8B)](#20-кулдауны)
21. [[Сообщения и локализация (Msg)](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#21-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D0%BD%D0%B8%D1%8F-%D0%B8-%D0%BB%D0%BE%D0%BA%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F-msg)](#21-сообщения-и-локализация-msg)
22. [[Плейсхолдеры](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#22-%D0%BF%D0%BB%D0%B5%D0%B9%D1%81%D1%85%D0%BE%D0%BB%D0%B4%D0%B5%D1%80%D1%8B)](#22-плейсхолдеры)
23. [[Item Builder](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#23-item-builder)](#23-item-builder)
24. [[Item Serialization](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#24-item-serialization)](#24-item-serialization)
25. [[Interaction API](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#25-interaction-api)](#25-interaction-api)
26. [[Feature Flags](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#26-feature-flags)](#26-feature-flags)
27. [[Модульная система](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#27-%D0%BC%D0%BE%D0%B4%D1%83%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0)](#27-модульная-система)
28. [[Services — глобальный реестр сервисов](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#28-services--%D0%B3%D0%BB%D0%BE%D0%B1%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D1%80%D0%B5%D0%B5%D1%81%D1%82%D1%80-%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%BE%D0%B2)](#28-services--глобальный-реестр-сервисов)
29. [[Debug и диагностика](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#29-debug-%D0%B8-%D0%B4%D0%B8%D0%B0%D0%B3%D0%BD%D0%BE%D1%81%D1%82%D0%B8%D0%BA%D0%B0)](#29-debug-и-диагностика)
30. [[Lifecycle-хуки](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#30-lifecycle-%D1%85%D1%83%D0%BA%D0%B8)](#30-lifecycle-хуки)
31. [[Live Reload](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#31-live-reload)](#31-live-reload)
32. [[Capability Registry](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#32-capability-registry)](#32-capability-registry)
33. [[PluginMessageBus](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#33-pluginmessagebus)](#33-pluginmessagebus)
34. [[RemoteBridge](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#34-remotebridge)](#34-remotebridge)
35. [[Аннотации API Status](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#35-%D0%B0%D0%BD%D0%BD%D0%BE%D1%82%D0%B0%D1%86%D0%B8%D0%B8-api-status)](#35-аннотации-api-status)
36. [[Структура проекта](https://claude.ai/chat/2fbc24e6-bb6b-4f08-bb23-15916a0e4af9#36-%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)](#36-структура-проекта)

---

## 1. Введение и архитектура

BSLib — фреймворк для разработки плагинов Paper, устраняющий бойлерплейт-код. Архитектура разделена на два модуля Maven:

- **`bslib-api`** — все интерфейсы, аннотации, утилиты. Зависимость для плагинов-потребителей.
- **`bslib-paper`** — runtime-реализация. Содержит `BSLibPlugin`, GUI-менеджер, реализацию команд. Шейдит `bslib-api` внутрь JAR.

### Что даёт BSLib:
- **DI-контейнер** — `@Inject`, `@Service`, `ServiceContainer`
- **Команды** — аннотационная регистрация `@Command`, `@Subcommand`, автоматические конвертеры и tab-completion
- **GUI** — `Menu`, `LayoutMenu`, `ReactiveMenu` с автообновлением, навигацией, анимацией
- **Reactive** — наблюдаемые значения `Reactive<T>`, `ReactiveList<T>`, `ReactiveMap<K,V>`
- **Состояние** — `@State` с автосохранением, async I/O, dirty tracking
- **Сессии** — `Sessions.of(player)` с хуками join/quit
- **Задачи** — `Tasks.sync()`, `Tasks.async()`, `Tasks.compute()` с цепочками
- **Конфиг** — `Config.of()` с dot-notation и auto-reload при изменении файла
- **Сообщения** — `Msg.key()` с MiniMessage, плейсхолдерами, многоязычностью
- **События** — `Events.listen()` fluent API + `Bus` межплагинная шина
- **Feature Flags** — runtime toggle фич через конфиг
- **Debug** — `/bslib debug`, `/bslib doctor`, GUI Inspector

---

## 2. Подключение BSLib

### Maven (pom.xml вашего плагина)

```xml
<repositories>
    <repository>
        <id>papermc</id>
        <url>https://repo.papermc.io/repository/maven-public/</url>
    </repository>
</repositories>

<dependencies>
    <!-- Paper API -->
    <dependency>
        <groupId>io.papermc.paper</groupId>
        <artifactId>paper-api</artifactId>
        <version>1.21.1-R0.1-SNAPSHOT</version>
        <scope>provided</scope>
    </dependency>

    <!-- BSLib API -->
    <dependency>
        <groupId>io.github.fragmer2</groupId>
        <artifactId>bslib-api</artifactId>
        <version>1.0.0-SNAPSHOT</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

### plugin.yml вашего плагина

```yaml
name: MyPlugin
version: 1.0.0
main: com.example.myplugin.MyPlugin
api-version: "1.21"
depend: [BSLib]  # BSLib должен загрузиться первым
```

---

## 3. FrameworkPlugin — основа плагина

**Файл:** `io.github.fragmer2.bslib.api.FrameworkPlugin`

`FrameworkPlugin` заменяет `JavaPlugin`. Автоматически:
- Инжектит зависимости (`@Inject`)
- Получает `CommandRegistry`
- Вызывает `@OnEnable`, `@OnDisable`, `@OnReload` хуки
- Очищает все ресурсы при отключении

### Минимальный плагин (ручной режим)

```java
package com.example.myplugin;

import io.github.fragmer2.bslib.api.FrameworkPlugin;
import io.github.fragmer2.bslib.api.config.Config;
import io.github.fragmer2.bslib.api.di.Inject;

public class MyPlugin extends FrameworkPlugin {

    @Inject SomeService someService; // автоматически инжектится

    private Config settings;

    @Override
    protected void enable() {
        // Загрузить конфиг
        settings = config("settings.yml");

        // Зарегистрировать команды (объект получит @Inject автоматически)
        registerCommands(new MyCommands());

        // Зарегистрировать слушатели (объект получит @Inject автоматически)
        registerListener(new MyListener());
    }

    @Override
    protected void disable() {
        // Опционально: ваша логика отключения
    }
}
```

### Ключевые методы FrameworkPlugin

| Метод | Описание |
|---|---|
| `enable()` | Переопределите для ручной регистрации. Вызывается после DI и AutoScan. |
| `disable()` | Переопределите для своей очистки. Вызывается перед стандартной очисткой. |
| `config(String fileName)` | Создать/загрузить конфиг с авто-перезагрузкой. |
| `config()` | Шорткат для `config("config.yml")`. |
| `registerCommands(Object...)` | Зарегистрировать обработчики команд. Автоматически инжектит зависимости. |
| `registerListener(Listener...)` | Зарегистрировать слушателей событий. Автоматически инжектит зависимости. |
| `registerModule(BSModule)` | Зарегистрировать и включить модуль. |
| `manage(T object)` | Зарегистрировать объект для DI и lifecycle (инжекция + хуки). |
| `commands()` | Получить `CommandRegistry` этого плагина. |
| `liveReload()` | Горячая перезагрузка: конфиги + re-inject + `@OnReload`. |
| `hardReload()` | Полная перезагрузка: отключить всё → пересканировать → включить заново. |
| `reload()` | Лёгкая перезагрузка: конфиги + `@OnReload` хуки. |

---

## 4. AutoScan — нулевой бойлерплейт

**Файл:** `io.github.fragmer2.bslib.api.lifecycle.AutoScan`

С `@AutoScan` вы можете создать плагин с **нулевым бойлерплейтом**. BSLib автоматически найдёт и зарегистрирует:
- Все классы с `@Command` → как обработчики команд
- Все классы с `implements Listener` или `@EventListener` или методами `@EventHandler` → как слушатели
- Все классы с `@Service` → в DI-контейнер
- Все классы с `@State` → в систему персистентности

### Пример: нулевой бойлерплейт

```java
package com.example.shop;

import io.github.fragmer2.bslib.api.FrameworkPlugin;
import io.github.fragmer2.bslib.api.lifecycle.AutoScan;

@AutoScan
public final class ShopPlugin extends FrameworkPlugin {
    // Всё. BSLib сделает остальное.
}
```

### Пример: с настройкой сканирования

```java
package com.example.shop;

import io.github.fragmer2.bslib.api.FrameworkPlugin;
import io.github.fragmer2.bslib.api.lifecycle.AutoScan;

@AutoScan(
    packages = "com.example.shop",                    // сканировать только этот пакет
    excludePackages = "com.example.shop.internal",    // исключить из сканирования
    configs = true                                     // автозагрузка .yml (по умолчанию true)
)
public final class ShopPlugin extends FrameworkPlugin {
    // При необходимости можно добавить логику в enable()
    @Override
    protected void enable() {
        getLogger().info("Shop loaded with custom logic!");
    }
}
```

### @EventListener — альтернатива implements Listener

**Файл:** `io.github.fragmer2.bslib.api.lifecycle.EventListener`

Класс не обязан реализовывать `Listener`. BSLib обернёт его автоматически:

```java
package com.example.shop;

import io.github.fragmer2.bslib.api.lifecycle.EventListener;
import org.bukkit.event.EventHandler;
import org.bukkit.event.player.PlayerJoinEvent;

@EventListener
public class WelcomeHandler {
    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        event.getPlayer().sendMessage("Welcome to the shop!");
    }
}
```

### Как работает AutoScan (внутри)

**Файл:** `io.github.fragmer2.bslib.api.lifecycle.PluginScanner`

`PluginScanner.scan()` читает JAR вашего плагина, загружает классы и классифицирует их:

1. **`@Service` классы** → создаются, инжектятся, регистрируются в DI
2. **`@Command` классы** → создаются, инжектятся, регистрируются в `CommandRegistry`
3. **`Listener` классы** → создаются, инжектятся, регистрируются в Bukkit
4. **`@State` классы** → регистрируются через `States.register()`

Порядок важен: сервисы первыми (другие зависят от них).

---

## 5. Dependency Injection (DI)

### @Inject — инъекция зависимостей

**Файл:** `io.github.fragmer2.bslib.api.di.Inject`

```java
import io.github.fragmer2.bslib.api.di.Inject;

public class MyCommands {
    @Inject Economy economy;                  // по типу
    @Inject("mysql") Database db;             // по типу + имени
}
```

BSLib автоматически заполнит поля для всех объектов, зарегистрированных через `registerCommands()`, `registerListener()`, `manage()`, или при AutoScan.

### @Service — автоматическая регистрация

**Файл:** `io.github.fragmer2.bslib.api.di.Service`

```java
import io.github.fragmer2.bslib.api.di.Service;

@Service
public class VaultEconomy implements Economy {
    // Автоматически регистрируется в контейнере
    // и для интерфейса Economy, и для класса VaultEconomy
}

@Service("mysql")
public class MySQLDatabase implements Database {
    // Регистрируется с именем "mysql"
}
```

### ServiceContainer — ручное использование

**Файл:** `io.github.fragmer2.bslib.api.di.ServiceContainer`

```java
import io.github.fragmer2.bslib.api.di.ServiceContainer;
import io.github.fragmer2.bslib.api.BSLib;

ServiceContainer container = BSLib.getContainer();

// Регистрация
container.register(Economy.class, new VaultEconomy());
container.register(Database.class, "mysql", new MySQLDb());

// Ленивая регистрация (создаётся при первом доступе)
container.registerLazy(HeavyService.class, () -> new HeavyService());
container.registerLazy(HeavyService.class, "named", () -> new HeavyService());

// Получение
Economy eco = container.get(Economy.class);
Database db = container.get(Database.class, "mysql");
Economy ecoOrDefault = container.getOrDefault(Economy.class, fallbackEco);

// Проверка
boolean hasEco = container.has(Economy.class);
boolean hasMysql = container.has(Database.class, "mysql");

// Инъекция в объект (заполняет все @Inject поля)
container.inject(myObject);

// Очистка
container.clear();
```

---

## 6. Команды

### @Command и @Subcommand

**Файлы:**
- `io.github.fragmer2.bslib.api.command.Command`
- `io.github.fragmer2.bslib.api.command.Subcommand`
- `io.github.fragmer2.bslib.api.command.Arg`
- `io.github.fragmer2.bslib.api.command.Optional`
- `io.github.fragmer2.bslib.api.command.JoinArgs`
- `io.github.fragmer2.bslib.api.command.Permission`
- `io.github.fragmer2.bslib.api.command.PlayerOnly`
- `io.github.fragmer2.bslib.api.command.ConsoleOnly`
- `io.github.fragmer2.bslib.api.command.Cooldown`
- `io.github.fragmer2.bslib.api.command.TabComplete`
- `io.github.fragmer2.bslib.api.command.TabType`

### Полный пример: группа команд с подкомандами

```java
package com.example.shop;

import io.github.fragmer2.bslib.api.command.*;
import io.github.fragmer2.bslib.api.di.Inject;
import org.bukkit.Material;
import org.bukkit.entity.Player;

@Command(value = "shop", description = "Shop commands", aliases = {"store"})
@Permission("shop.use")
public class ShopCommands {

    @Inject Economy economy;

    // /shop buy <material> [amount]
    @Subcommand(value = "buy", description = "Buy an item")
    @PlayerOnly
    @Cooldown(value = 3, unit = java.util.concurrent.TimeUnit.SECONDS, bypassPermission = "shop.cooldown.bypass")
    public void buy(
            Player sender,
            @TabComplete(TabType.MATERIALS) Material item,
            @Optional @Arg(defaultValue = "1") int amount
    ) {
        double price = getPrice(item) * amount;
        if (economy.getBalance(sender) < price) {
            sender.sendMessage("§cNot enough money! Need $" + price);
            return;
        }
        economy.withdraw(sender, price);
        sender.getInventory().addItem(new org.bukkit.inventory.ItemStack(item, amount));
        sender.sendMessage("§aBought " + amount + "x " + item.name() + " for $" + price);
    }

    // /shop sell
    @Subcommand(value = "sell", description = "Sell held item")
    @PlayerOnly
    public void sell(Player sender) {
        var item = sender.getInventory().getItemInMainHand();
        if (item.getType() == Material.AIR) {
            sender.sendMessage("§cHold an item to sell!");
            return;
        }
        double price = getSellPrice(item.getType()) * item.getAmount();
        economy.deposit(sender, price);
        sender.getInventory().setItemInMainHand(null);
        sender.sendMessage("§aSold for $" + price);
    }

    // /shop price <material>
    @Subcommand(value = "price", description = "Check price")
    public void price(
            org.bukkit.command.CommandSender sender,
            @TabComplete(TabType.MATERIALS) Material item
    ) {
        sender.sendMessage("§e" + item.name() + " costs $" + getPrice(item));
    }

    // /shop msg <player> <message...>
    @Subcommand(value = "msg", description = "Send message to player")
    @Permission("shop.msg")
    public void msg(Player sender, Player target, @JoinArgs String message) {
        target.sendMessage("§e[Shop] " + sender.getName() + ": §f" + message);
    }

    // /shop reload
    @Subcommand(value = "reload", description = "Reload config")
    @ConsoleOnly
    @Permission("shop.admin")
    public void reload(org.bukkit.command.CommandSender sender) {
        sender.sendMessage("§aShop config reloaded!");
    }

    private double getPrice(Material m) { return 100.0; }
    private double getSellPrice(Material m) { return 50.0; }
}
```

### Вложенные подкоманды (inner classes)

```java
@Command("guild")
public class GuildCommands {

    @Subcommand("info")
    public void info(Player sender) {
        sender.sendMessage("Guild info here");
    }

    @Command("admin")
    @Permission("guild.admin")
    public class AdminCommands {
        @Subcommand("disband")
        public void disband(Player sender, @Arg("name") String guildName) {
            sender.sendMessage("Disbanded " + guildName);
        }
    }
}
// Результат: /guild info, /guild admin disband <name>
```

### Кастомные конвертеры аргументов

**Файл:** `io.github.fragmer2.bslib.api.command.CommandRegistry`

```java
import io.github.fragmer2.bslib.api.command.CommandRegistry;
import io.github.fragmer2.bslib.api.BSLib;
import org.bukkit.GameMode;
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

// В enable() плагина:
CommandRegistry registry = BSLib.getCommandRegistry(this);

// Простой конвертер
registry.registerConverter(GameMode.class, s -> GameMode.valueOf(s.toUpperCase()));

// Конвертер с tab-completion
registry.registerConverter(
    GameMode.class,
    s -> GameMode.valueOf(s.toUpperCase()),
    input -> Arrays.stream(GameMode.values())
            .map(gm -> gm.name().toLowerCase())
            .filter(n -> n.startsWith(input.toLowerCase()))
            .collect(Collectors.toList())
);
```

### @TabComplete — контроль автодополнения

```java
import io.github.fragmer2.bslib.api.command.TabComplete;
import io.github.fragmer2.bslib.api.command.TabType;

@Subcommand("tp")
public void tp(
    Player sender,
    @TabComplete(TabType.ONLINE_PLAYERS) Player target
) { ... }

@Subcommand("give")
public void give(
    Player sender,
    @TabComplete(TabType.MATERIALS) Material mat,
    @TabComplete(TabType.NUMBERS) int amount
) { ... }

@Subcommand("warp")
public void warp(
    Player sender,
    @TabComplete(suggest = {"spawn", "shop", "arena", "pvp"}) String warp
) { ... }
```

### Доступные TabType

| Значение | Описание |
|---|---|
| `NONE` | Без автодополнения |
| `ONLINE_PLAYERS` | Имена онлайн-игроков |
| `MATERIALS` | Все Material (не legacy, до 30 шт.) |
| `WORLDS` | Имена миров |
| `NUMBERS` | Числа 1–64 |
| `BOOLEAN` | `true` / `false` |

### Встроенные конвертеры типов

Автоматически работают без регистрации:

| Тип | Конвертация |
|---|---|
| `String` | Без конвертации |
| `int` / `Integer` | `Integer.parseInt()` |
| `double` / `Double` | `Double.parseDouble()` |
| `float` / `Float` | `Float.parseFloat()` |
| `long` / `Long` | `Long.parseLong()` |
| `boolean` / `Boolean` | `Boolean.parseBoolean()` |
| `Player` | `Bukkit.getPlayer(name)` |
| `Material` | `Material.getMaterial(name.toUpperCase())` |
| `World` | `Bukkit.getWorld(name)` |
| `UUID` | `UUID.fromString()` |
| Любой `enum` | `Enum.valueOf(type, input.toUpperCase())` |

### Регистрация команд

Команды регистрируются двумя способами:

**Способ 1: Через FrameworkPlugin (рекомендуется)**
```java
@Override
protected void enable() {
    registerCommands(new ShopCommands());
    registerCommands(new AdminCommands(), new ModCommands());
}
```

**Способ 2: Через AutoScan**
Просто пометьте класс `@Command` и добавьте `@AutoScan` на плагин.

**Важно:** команды, зарегистрированные через BSLib, **не нужно** указывать в `plugin.yml`. BSLib регистрирует их динамически через Bukkit CommandMap.

---

## 7. Конфигурация

**Файл:** `io.github.fragmer2.bslib.api.config.Config`

### Создание конфига

```java
import io.github.fragmer2.bslib.api.config.Config;

// В FrameworkPlugin:
Config settings = config("settings.yml");      // с авто-перезагрузкой
Config mainConfig = config();                   // шорткат для config.yml

// Вне FrameworkPlugin:
Config config = Config.of(plugin, "data.yml");
Config external = Config.fromFile(plugin, new File("/path/to/file.yml"));
```

### Чтение значений (dot-notation)

```java
// settings.yml:
// boss:
//   name: "Dragon"
//   hp: 500
//   speed: 1.5
//   invincible: false
// enabled-worlds:
//   - world
//   - world_nether
// rewards:
//   gold: 100

// Чтение
String name = config.node("boss.name").asString("Default");
int hp = config.node("boss.hp").asInt(100);
double speed = config.node("boss.speed").asDouble(1.0);
boolean invincible = config.node("boss.invincible").asBool(false);
long bigNumber = config.node("boss.bignum").asLong(0L);

// Списки
List<String> worlds = config.node("enabled-worlds").asStringList();
List<Integer> numbers = config.node("numbers").asIntList();
List<?> raw = config.node("data").asList();

// Объект
Object anything = config.node("some.path").asObject();

// Проверка существования
boolean exists = config.node("boss.name").exists();
boolean has = config.has("boss.name");
```

### Запись значений

```java
config.node("boss.hp").set(1000);
config.node("boss.name").set("Ender Dragon");
config.node("new-key").set(true);
config.save(); // Сохранить на диск
```

### Работа с ключами и подсекциями

```java
// Все ключи верхнего уровня
Set<String> topKeys = config.keys();          // {"boss", "enabled-worlds", "rewards"}

// Ключи секции
Set<String> bossKeys = config.keys("boss");   // {"name", "hp", "speed", "invincible"}

// Подноды
Config.Node boss = config.node("boss");
Config.Node bossHp = boss.child("hp");        // эквивалентно config.node("boss.hp")
int hp = bossHp.asInt();

Set<String> subKeys = boss.keys();            // {"name", "hp", "speed", "invincible"}
```

### Авто-перезагрузка

```java
// С колбэком
Config config = Config.of(plugin, "settings.yml")
    .autoReload(cfg -> {
        plugin.getLogger().info("Config reloaded!");
        // Применить изменения
        updateGameSettings(cfg);
    });

// Без колбэка
Config config = Config.of(plugin, "settings.yml").autoReload();
```

BSLib использует `WatchService` — при изменении файла на диске конфиг автоматически перезагружается через 200мс (с дебаунсом 500мс).

### Ручная перезагрузка и завершение

```java
config.reload();    // Перезагрузить с диска + вызвать колбэк
config.shutdown();  // Остановить WatchService (вызывается автоматически при отключении плагина)
```

### Доступ к raw FileConfiguration

```java
import org.bukkit.configuration.file.FileConfiguration;

FileConfiguration raw = config.raw();
// Стандартные методы Bukkit:
raw.getConfigurationSection("boss");
raw.getKeys(true);
```

---

## 8. GUI-система (меню)

### Menu — базовый класс

**Файл:** `io.github.fragmer2.bslib.api.menu.Menu`

```java
package com.example.shop;

import io.github.fragmer2.bslib.api.menu.Menu;
import io.github.fragmer2.bslib.api.menu.MenuView;
import io.github.fragmer2.bslib.api.menu.InventoryPolicy;
import io.github.fragmer2.bslib.api.button.Button;
import io.github.fragmer2.bslib.api.item.Item;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;

public class ShopMenu extends Menu {

    public ShopMenu() {
        super("§6Shop", 3); // Заголовок, кол-во строк (1-6)
    }

    @Override
    protected void setup() {
        // Статическая кнопка
        setButton(13, Button.of(
            Item.of(Material.DIAMOND).name("§bDiamond").lore("§7Click to buy").build()
        ).click(ctx -> {
            ctx.player().sendMessage("You bought a diamond!");
            ctx.close(); // закрыть меню
        }));

        // Динамическая кнопка (пересчитывается каждые 2 тика)
        setButton(15, Button.dynamic(view -> {
            int balance = getBalance(view.getPlayer());
            return Item.of(Material.GOLD_INGOT)
                .name("§6Balance: $" + balance)
                .build();
        }));

        // Заполнение фона
        ItemStack glass = Item.of(Material.GRAY_STAINED_GLASS_PANE).name(" ").build();
        for (int i = 0; i < 27; i++) {
            if (getButtons().get(i) == null) {
                setButton(i, Button.of(glass));
            }
        }
    }

    @Override
    public void onOpen(MenuView view) {
        view.getPlayer().sendMessage("Shop opened!");
    }

    @Override
    public void onClose(MenuView view) {
        view.getPlayer().sendMessage("Shop closed!");
    }

    private int getBalance(org.bukkit.entity.Player p) { return 500; }
}
```

### Открытие меню

```java
// Простое открытие
new ShopMenu().open(player);

// С навигационной историей (для кнопки "Назад")
new SubMenu().openWithHistory(player);
```

### Политики безопасности инвентаря

**Файл:** `io.github.fragmer2.bslib.api.menu.InventoryPolicy`

```java
// Заблокировать всё (рекомендуется для большинства меню)
new ShopMenu().secure();

// Конкретные политики
new ShopMenu()
    .policy(InventoryPolicy.NO_SHIFT)       // блок shift-click
    .policy(InventoryPolicy.NO_DRAG)        // блок перетаскивания
    .policy(InventoryPolicy.NO_NUMBER_KEY)  // блок hotbar swap
    .policy(InventoryPolicy.NO_COLLECT)     // блок double-click
    .policy(InventoryPolicy.NO_BOTTOM_INV)  // блок нижнего инвентаря
    .policy(InventoryPolicy.NO_PLACE)       // блок размещения предметов
    .policy(InventoryPolicy.NO_CLONE);      // блок creative clone
```

### Button — кнопки

**Файл:** `io.github.fragmer2.bslib.api.button.Button`

```java
import io.github.fragmer2.bslib.api.button.Button;
import io.github.fragmer2.bslib.api.button.ClickContext;

// Статическая кнопка
Button.of(itemStack)

// Статическая + обработчик клика (шорткат)
Button.of(itemStack, ctx -> handleClick(ctx))

// Динамическая (пересчитывается при рефреше)
Button.dynamic(view -> buildItemForPlayer(view.getPlayer()))

// Цепочка опций
Button.of(itemStack)
    .click(ctx -> { ... })               // обработчик клика
    .cancel(true)                         // отменить событие клика (по умолчанию true)
    .command("warp spawn")                // выполнить команду от игрока
    .consoleCommand("give {player} diamond 1") // выполнить от консоли
    .closeOnClick()                       // закрыть меню при клике
    .closeOnClick(false)                  // не закрывать при клике
    .animate(animation)                   // анимация кнопки
    .bind(() -> someValue)                // реактивная привязка (Supplier)
    .bind(reactiveValue)                  // реактивная привязка (Reactive)
    .bind(reactiveList)                   // реактивная привязка (ReactiveList)
    .bind(reactiveMap)                    // реактивная привязка (ReactiveMap)
```

### ClickContext — контекст клика

**Файл:** `io.github.fragmer2.bslib.api.button.ClickContext`

```java
Button.of(item).click(ctx -> {
    Player player = ctx.player();
    InventoryClickEvent event = ctx.event();
    MenuView view = ctx.view();

    // Тип клика
    if (ctx.isLeftClick()) { ... }
    if (ctx.isRightClick()) { ... }
    if (ctx.isShiftClick()) { ... }
    if (ctx.isShiftLeftClick()) { ... }
    if (ctx.isShiftRightClick()) { ... }
    if (ctx.isMiddleClick()) { ... }
    if (ctx.isNumberKey()) { ... }
    if (ctx.isDoubleClick()) { ... }

    ClickType type = ctx.getClickType();  // raw Bukkit ClickType
    int slot = ctx.getSlot();             // номер слота

    // Действия
    ctx.close();   // закрыть меню
    ctx.update();  // перерисовать меню
    ctx.back();    // вернуться к предыдущему меню (навигация)
});
```

### LayoutMenu — меню по шаблону

**Файл:** `io.github.fragmer2.bslib.api.menu.LayoutMenu`

```java
package com.example.shop;

import io.github.fragmer2.bslib.api.menu.LayoutMenu;
import io.github.fragmer2.bslib.api.button.Button;
import io.github.fragmer2.bslib.api.item.Item;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;

public class ShopMenu extends LayoutMenu {

    public ShopMenu() {
        super("§6Shop", 3,
            "#########",  // строка 0
            "#.A.B.C.#",  // строка 1
            "#########"   // строка 2
        );
    }

    @Override
    protected void setupLayout() {
        // '#' — стеклянная рамка
        bind('#', Button.of(new ItemStack(Material.GRAY_STAINED_GLASS_PANE)));

        // 'A' — алмаз
        bind('A', Button.of(
            Item.of(Material.DIAMOND).name("§bDiamond").build()
        ).click(ctx -> ctx.player().sendMessage("Diamond!")));

        // 'B' — изумруд
        bind('B', Button.of(
            Item.of(Material.EMERALD).name("§aEmerald").build()
        ).click(ctx -> ctx.player().sendMessage("Emerald!")));

        // 'C' — золото
        bind('C', Button.of(
            Item.of(Material.GOLD_INGOT).name("§6Gold").build()
        ).click(ctx -> ctx.player().sendMessage("Gold!")));

        // '.' — пустой слот (по умолчанию, не нужно bind)
    }
}
```

### Утилиты LayoutMenu

```java
// Заполнение символа материалом (шорткат)
fill('#', Material.GRAY_STAINED_GLASS_PANE);
fill('#', new ItemStack(Material.GRAY_STAINED_GLASS_PANE));

// Найти слот по символу
int diamondSlot = slotOf('A');          // первое вхождение, -1 если нет
int[] allBorders = slotsOf('#');        // все слоты с символом '#'

// Обновить привязку и перерисовать
updateBind('A', newButton);
```

### MenuView — представление меню

**Файл:** `io.github.fragmer2.bslib.api.menu.MenuView`

```java
// Доступен в Button.dynamic() и ClickContext
MenuView view = ...;

Player player = view.getPlayer();
view.update();       // перерисовать всё меню
view.close();        // закрыть меню

// Per-view state (данные привязанные к конкретному открытию)
view.set("page", 0);
int page = view.get("page");
```

### Анимация кнопок

**Файлы:**
- `io.github.fragmer2.bslib.api.animation.Animation`
- `io.github.fragmer2.bslib.api.animation.Frame`

```java
import io.github.fragmer2.bslib.api.animation.Animation;
import io.github.fragmer2.bslib.api.animation.Frame;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;

// Зацикленная анимация
Animation anim = Animation.of(
    new Frame(new ItemStack(Material.RED_WOOL), 10),     // 10 тиков (0.5 сек)
    new Frame(new ItemStack(Material.YELLOW_WOOL), 10),
    new Frame(new ItemStack(Material.GREEN_WOOL), 10)
);

// Однократная анимация
Animation once = Animation.once(
    new Frame(new ItemStack(Material.FIREWORK_ROCKET), 5),
    new Frame(new ItemStack(Material.DIAMOND), 40)
);

// Применение к кнопке
Button.of(new ItemStack(Material.RED_WOOL)).animate(anim);
```

### Навигация между меню

```java
// Открыть подменю с сохранением истории
public class MainMenu extends Menu {
    @Override
    protected void setup() {
        setButton(13, Button.of(subMenuIcon).click(ctx -> {
            new SubMenu().openWithHistory(ctx.player());
        }));
    }
}

// В подменю — кнопка "Назад"
public class SubMenu extends Menu {
    @Override
    protected void setup() {
        setButton(0, Button.of(backIcon).click(ctx -> {
            ctx.back(); // вернётся в MainMenu
        }));
    }
}
```

### GuiManagerProvider — программное управление

**Файл:** `io.github.fragmer2.bslib.api.GuiManagerProvider`

```java
import io.github.fragmer2.bslib.api.GuiManagerProvider;

GuiManagerProvider.GuiManager gm = GuiManagerProvider.get();
gm.openMenu(player, menu);               // открыть
gm.openMenu(player, menu, true);         // открыть с историей
gm.closeMenu(player);                    // закрыть
gm.back(player);                         // назад
```

---

## 9. Reactive — реактивные значения

**Файл:** `io.github.fragmer2.bslib.api.reactive.Reactive`

`Reactive<T>` — наблюдаемое значение. При изменении уведомляет подписчиков и обновляет привязанные UI-элементы.

### Создание

```java
import io.github.fragmer2.bslib.api.reactive.Reactive;

Reactive<Integer> coins = Reactive.of(0);
Reactive<String> name = Reactive.of("Steve");
Reactive<Boolean> vip = Reactive.of(false);

// Типизированные шорткаты
Reactive<Integer> hp = Reactive.ofInt(100);
Reactive<Double> speed = Reactive.ofDouble(1.5);
Reactive<Boolean> flag = Reactive.ofBool(true);
Reactive<String> text = Reactive.ofString("hello");
```

### Чтение и запись

```java
int value = coins.get();
coins.set(500);

// Атомарное обновление
coins.update(v -> v + 100);

// Тихая запись (без уведомления слушателей)
coins.setSilent(999);

// Числовые шорткаты
coins.increment();    // +1
coins.decrement();    // -1
coins.add(50);        // +50
coins.add(-10);       // -10
```

### Подписка на изменения

```java
import io.github.fragmer2.bslib.api.reactive.Subscription;

// onChange — получает old и new значение
coins.onChange((oldVal, newVal) -> {
    player.sendMessage("Coins: " + oldVal + " → " + newVal);
});

// onSet — получает только новое значение
coins.onSet(value -> {
    updateScoreboard(value);
});

// С возможностью отписки
Subscription sub = coins.subscribeSet(value -> { ... });
sub.unsubscribe(); // отписаться

Subscription sub2 = coins.subscribeChange((old, newVal) -> { ... });
sub2.unsubscribe();

// Очистить всех слушателей
coins.clearListeners();
```

### Производные (derived) реактивные значения

```java
// map — трансформация
Reactive<Integer> coins = Reactive.of(100);
Reactive<String> display = coins.map(c -> "§6" + c + " coins");
// При coins.set(200) → display автоматически станет "§6200 coins"

// combine — комбинация двух
Reactive<Integer> hp = Reactive.of(100);
Reactive<Integer> maxHp = Reactive.of(200);
Reactive<String> hpBar = Reactive.combine(hp, maxHp,
    (h, m) -> "§c❤ " + h + "/" + m);

// distinctUntilChanged — пропускает одинаковые значения
Reactive<Integer> filtered = coins.distinctUntilChanged();

// throttle — не чаще чем раз в N тиков
Reactive<Integer> throttled = coins.throttle(20); // max 1 раз в секунду

// debounce — ждёт N тиков без изменений
Reactive<Integer> debounced = coins.debounce(10); // ждёт 0.5 сек тишины
```

### Пакетные обновления (batch)

```java
coins.beginBatch();
coins.set(100);
coins.set(200);
coins.set(300);
coins.endBatch(); // слушатели получат ОДНО уведомление со значением 300
```

### Async-инициализация

```java
// Загрузить значение асинхронно
Reactive<Integer> balance = Reactive.computeAsync(0, () -> db.loadBalance(uuid));
// Начальное значение 0, после загрузки обновится автоматически

// Обновить существующее значение
balance.refreshAsync(() -> db.loadBalance(uuid));
```

### Версионирование

```java
long version = coins.version(); // увеличивается при каждом set()
```

### Плейсхолдер из Reactive

```java
coins.asPlaceholder("coins"); // Теперь {coins} доступен в Msg и т.д.

Reactive.asPlayerPlaceholder("level",
    player -> States.of(player, PlayerData.class).level);
```

### Уничтожение

```java
coins.destroy();           // отписывает все слушатели, уничтожает производные
boolean dead = coins.isDestroyed();
```

---

## 10. ReactiveList и ReactiveMap

### ReactiveList

**Файл:** `io.github.fragmer2.bslib.api.reactive.ReactiveList`

```java
import io.github.fragmer2.bslib.api.reactive.ReactiveList;

// Создание
ReactiveList<String> friends = ReactiveList.of("Steve", "Alex");
ReactiveList<String> empty = ReactiveList.empty();
ReactiveList<String> fromCollection = ReactiveList.of(existingList);

// Мутации (все вызывают слушателей)
friends.add("Notch");
friends.add(0, "Herobrine");
friends.remove("Alex");
friends.remove(0);
friends.set(0, "NewName");
friends.clear();
friends.addAll(List.of("A", "B", "C"));
friends.replaceAll(newList);
friends.sort(String::compareTo);

// Чтение
String first = friends.get(0);
int size = friends.size();
boolean empty2 = friends.isEmpty();
boolean has = friends.contains("Steve");
int idx = friends.indexOf("Steve");
List<String> snapshot = friends.asList(); // неизменяемая копия

// Подписка
friends.onChange(list -> updateScoreboard(list));

// Привязка к кнопке GUI
Button.dynamic(view -> ...).bind(friends);

// Версия (для dirty tracking)
long ver = friends.version();
```

### ReactiveMap

**Файл:** `io.github.fragmer2.bslib.api.reactive.ReactiveMap`

```java
import io.github.fragmer2.bslib.api.reactive.ReactiveMap;

// Создание
ReactiveMap<String, Integer> stats = ReactiveMap.empty();
ReactiveMap<String, Integer> fromMap = ReactiveMap.of(existingMap);

// Мутации
stats.put("kills", 10);
stats.remove("deaths");
stats.putAll(Map.of("kills", 20, "deaths", 5));
stats.clear();

// Чтение
int kills = stats.get("kills");
int deaths = stats.getOrDefault("deaths", 0);
boolean hasKills = stats.containsKey("kills");
int size = stats.size();
boolean empty = stats.isEmpty();
Map<String, Integer> snapshot = stats.asMap(); // неизменяемая копия

// Подписка
stats.onChange(map -> updateDisplay());                     // полная карта
stats.onChange((key, value) -> logChange(key, value));       // по записи (value=null при удалении)

// Привязка к GUI
Button.dynamic(view -> ...).bind(stats);
```

---

## 11. ReactiveBinding — привязки к UI

**Файл:** `io.github.fragmer2.bslib.api.reactive.ReactiveBinding`

### Scoreboard

```java
import io.github.fragmer2.bslib.api.reactive.ReactiveBinding;
import io.github.fragmer2.bslib.api.reactive.Reactive;
import org.bukkit.plugin.Plugin;

Reactive<Integer> coins = Reactive.of(500);
Reactive<Integer> kills = Reactive.of(0);
Reactive<String> rank = Reactive.of("§aVIP");

ReactiveBinding.Destroyable binding = ReactiveBinding.scoreboard(player, "§6My Server")
    .line(0, coins.map(c -> "§6Coins: §f" + c))
    .line(1, kills.map(k -> "§cKills: §f" + k))
    .line(2, Reactive.of("§7----------"))  // статическая строка
    .line(3, rank)
    .build(plugin);

// Теперь при coins.set(1000) скорборд обновится автоматически!

// Удалить привязку
binding.destroy();
```

### BossBar

```java
import net.kyori.adventure.bossbar.BossBar;

Reactive<Integer> bossHp = Reactive.of(100);

ReactiveBinding.Destroyable bar = ReactiveBinding.bossbar(player, BossBar.Color.RED)
    .title(bossHp.map(h -> "<red>Boss HP: " + h + "%"))
    .progress(bossHp.map(h -> h / 100.0f))
    .overlay(BossBar.Overlay.NOTCHED_10)
    .build(plugin);

// bossHp.set(50) → бар обновится автоматически
```

### ActionBar

```java
Reactive<Integer> balance = Reactive.of(1000);

ReactiveBinding.Destroyable ab = ReactiveBinding.actionbar(player)
    .text(balance.map(b -> "<gold>" + b + " coins"))
    .interval(15) // как часто обновлять (тиков, по умолчанию 20)
    .build(plugin);
```

### Очистка привязок

```java
// Удалить все привязки игрока (вызывается автоматически при выходе)
ReactiveBinding.destroyAll(player);

// Удалить все глобально (при отключении плагина)
ReactiveBinding.clear();

// Диагностика
int playerCount = ReactiveBinding.activePlayerCount();
int bindingCount = ReactiveBinding.activeBindingCount();
```

---

## 12. ReactiveMenu — декларативные GUI

**Файл:** `io.github.fragmer2.bslib.api.menu.ReactiveMenu`

React-стиль: описываете что рисовать, BSLib обновляет при изменении состояния.

### Базовый пример

```java
import io.github.fragmer2.bslib.api.menu.ReactiveMenu;
import io.github.fragmer2.bslib.api.reactive.Reactive;
import org.bukkit.Material;

Reactive<Integer> coins = Reactive.of(0);

ReactiveMenu.create("§6Shop", 3)
    .render(ctx -> {
        ctx.button(13)
           .item(Material.DIAMOND)
           .text("§bCoins: " + coins.get())
           .lore("§7Click to earn!")
           .onClick(e -> coins.add(10));

        ctx.fill(Material.GRAY_STAINED_GLASS_PANE);
    })
    .bind(coins)  // при изменении coins → перерисовка
    .secure()
    .build()
    .open(player);
```

### Пагинация

```java
Reactive<Integer> page = Reactive.of(0);
List<ItemStack> shopItems = getShopItems(); // 100 товаров
int perPage = 45;

ReactiveMenu.create("§6Shop", 6)
    .render(ctx -> {
        int offset = page.get() * perPage;
        for (int i = 0; i < perPage && offset + i < shopItems.size(); i++) {
            int idx = offset + i;
            ctx.button(i)
               .item(shopItems.get(idx))
               .onClick(e -> buyItem(e.player(), idx));
        }

        // Навигация
        ctx.button(45).item(Material.ARROW).text("§e← Previous")
           .onClick(e -> { if (page.get() > 0) page.decrement(); });
        ctx.button(53).item(Material.ARROW).text("§eNext →")
           .onClick(e -> page.increment());

        // Инфо
        ctx.button(49).item(Material.PAPER)
           .text("§7Page " + (page.get() + 1))
           .done();

        ctx.border(Material.BLACK_STAINED_GLASS_PANE);
    })
    .bind(page)
    .secure()
    .open(player);
```

### RenderContext API

```java
.render(ctx -> {
    // Кнопка в слоте
    ctx.button(slot).item(Material.DIAMOND).text("Title").lore("Line1", "Line2")
       .onClick(e -> { ... }).done();

    // Кнопка с готовым ItemStack
    ctx.button(slot).item(itemStack);

    // Закрыть при клике
    ctx.button(slot).item(Material.BARRIER).text("Close").closeOnClick();

    // Команда при клике
    ctx.button(slot).item(Material.COMPASS).text("Spawn").command("spawn");

    // Заполнить пустые слоты
    ctx.fill(Material.GRAY_STAINED_GLASS_PANE);
    ctx.fill(itemStack);

    // Рамка
    ctx.border(Material.BLACK_STAINED_GLASS_PANE);
    ctx.border(itemStack);

    // Строка
    ctx.row(2, button); // вся строка 2

    // Доступ к Menu
    Menu menu = ctx.menu();
})
```

---

## 13. Event API — события

**Файл:** `io.github.fragmer2.bslib.api.event.Events`

### Базовое использование

```java
import io.github.fragmer2.bslib.api.event.Events;
import org.bukkit.event.EventPriority;
import org.bukkit.event.player.PlayerJoinEvent;
import org.bukkit.event.player.PlayerMoveEvent;
import org.bukkit.event.block.BlockBreakEvent;

// Простой слушатель
Events.listen(PlayerJoinEvent.class, e -> {
    e.getPlayer().sendMessage("Welcome!");
}).register(plugin);

// С приоритетом и фильтром
Events.listen(PlayerMoveEvent.class, e -> handleMove(e))
    .priority(EventPriority.HIGH)
    .ignoreCancelled()
    .filter(e -> e.getPlayer().getWorld().getName().equals("arena"))
    .register(plugin);

// Автоматическое удаление после N вызовов
Events.listen(BlockBreakEvent.class, e -> { ... })
    .expireAfter(100)
    .register(plugin);

// Привязка к конкретному игроку (автоудаление при выходе)
Events.listen(PlayerMoveEvent.class, e -> trackMovement(e))
    .forPlayer(player)
    .register(plugin);
```

### Управление слушателями

```java
// Получить handle для ручного удаления
Events.ManagedListener<?> listener = Events.listen(...).register(plugin);
listener.unregister();
boolean active = listener.isRegistered();

// Удалить все слушатели плагина
Events.unregisterAll(plugin);

// Удалить вообще все (BSLib disable)
Events.clear();
```

---

## 14. Bus — межплагинная шина

**Файл:** `io.github.fragmer2.bslib.api.event.Bus`

Лёгкая шина событий. Любой класс может быть событием — интерфейсы не нужны.

```java
import io.github.fragmer2.bslib.api.event.Bus;

// Определить событие (обычный класс или record)
public record PlayerLevelUp(org.bukkit.entity.Player player, int newLevel) {}

// Подписаться
Bus.subscribe(PlayerLevelUp.class, event -> {
    event.player().sendMessage("Level up! Now level " + event.newLevel());
});

// Подписаться с привязкой к плагину (для массовой отписки)
Bus.subscribe(PlayerLevelUp.class, event -> { ... }, myPlugin);

// Опубликовать
Bus.publish(new PlayerLevelUp(player, 10));

// Publish возвращает событие (для проверки/модификации)
PlayerLevelUp event = Bus.publish(new PlayerLevelUp(player, 10));

// Отписка
Bus.Subscription<PlayerLevelUp> sub = Bus.subscribe(PlayerLevelUp.class, e -> { ... });
sub.cancel();
Bus.unsubscribe(sub);

// Отписать все подписки плагина
Bus.unsubscribeAll(myPlugin);

// Очистить всё (BSLib disable)
Bus.clear();
```

---

## 15. Сессии игроков

**Файлы:**
- `io.github.fragmer2.bslib.api.session.Sessions`
- `io.github.fragmer2.bslib.api.session.Session`

### Доступ к сессии

```java
import io.github.fragmer2.bslib.api.session.Sessions;
import io.github.fragmer2.bslib.api.session.Session;

Session session = Sessions.of(player);

// Запись
session.set("coins", 100);
session.set("vip", true);
session.set("guild", "Warriors");

// Чтение
int coins = session.getInt("coins");          // 100
int coins2 = session.getInt("coins", 0);      // с дефолтом
boolean vip = session.getBool("vip");          // true
String guild = session.getString("guild");     // "Warriors"
double speed = session.getDouble("speed", 1.0);
long big = session.getLong("bignum");
Object raw = session.get("anything");
String typed = session.get("guild");           // автокаст

// Проверка
boolean has = session.has("coins");

// Удаление
session.remove("coins");
session.clear();

// Всё содержимое
Map<String, Object> all = session.all(); // read-only snapshot
```

### Хуки жизненного цикла

```java
import io.github.fragmer2.bslib.api.session.Sessions.SessionContext;

// При входе игрока
Sessions.onJoin(ctx -> {
    Player player = ctx.player();
    Session session = ctx.session();
    session.set("coins", db.loadCoins(player));
    session.set("login-time", System.currentTimeMillis());
});

// При выходе игрока
Sessions.onQuit((player, session) -> {
    db.saveCoins(player, session.getInt("coins"));
    long playTime = System.currentTimeMillis() - session.getLong("login-time");
    db.savePlayTime(player, playTime);
});
```

### Автозагрузка @State

```java
// Автоматически загружать PlayerData при входе, сохранять при выходе
Sessions.autoLoad(plugin, PlayerData.class);

// Теперь при любом входе PlayerData уже загружена:
PlayerData data = States.of(player, PlayerData.class);
```

---

## 16. State — персистентное состояние

**Файлы:**
- `io.github.fragmer2.bslib.api.state.State`
- `io.github.fragmer2.bslib.api.state.StateKey`
- `io.github.fragmer2.bslib.api.state.States`
- `io.github.fragmer2.bslib.api.state.StateManager`
- `io.github.fragmer2.bslib.api.state.StateSerializer`

### Определение состояния

```java
package com.example.shop;

import io.github.fragmer2.bslib.api.state.State;
import io.github.fragmer2.bslib.api.state.StateKey;
import io.github.fragmer2.bslib.api.reactive.Reactive;
import io.github.fragmer2.bslib.api.reactive.ReactiveList;
import io.github.fragmer2.bslib.api.reactive.ReactiveMap;

import java.util.ArrayList;
import java.util.List;
import java.util.UUID;

@State(
    value = "player-data",           // папка хранения: plugins/BSLib/state/player-data/
    autosaveSeconds = 300,           // автосохранение каждые 5 минут (0 = выключено)
    backend = State.Backend.YAML     // YAML (по умолчанию) или JSON
)
public class PlayerData {
    @StateKey UUID uuid;                                    // ключ (обязательно)

    Reactive<Integer> coins = Reactive.of(0);               // реактивное, сериализуется
    Reactive<Integer> level = Reactive.of(1);
    Reactive<String> rank = Reactive.of("default");
    ReactiveList<String> homes = ReactiveList.empty();      // реактивный список
    ReactiveMap<String, Integer> stats = ReactiveMap.empty(); // реактивная карта
    List<String> friends = new ArrayList<>();                // обычный список тоже работает
    int kills = 0;                                          // примитивы тоже
    boolean vip = false;

    // transient поля НЕ сериализуются
    transient long lastLogin;
}
```

### Регистрация

```java
import io.github.fragmer2.bslib.api.state.States;

// Ручная регистрация (в enable())
States.register(plugin, PlayerData.class);

// Или через AutoScan — автоматически при @AutoScan на плагине
```

### Использование с игроками

```java
// Получить или создать (мгновенно, из кэша или дефолт)
PlayerData data = States.of(player, PlayerData.class);
data.coins.set(500);
data.homes.add("base");

// Загрузить с диска (асинхронно → колбэк на main thread)
States.load(player, PlayerData.class, data -> {
    data.coins.set(100);
    player.sendMessage("Data loaded! Coins: " + data.coins.get());
});

// Сохранить (асинхронно)
States.save(player, PlayerData.class);

// Выгрузить (сохранить + убрать из кэша, при выходе)
States.unload(player, PlayerData.class);
// Или выгрузить все типы для игрока:
States.unloadAll(player);
```

### Глобальное (не-игроковое) состояние

```java
@State(value = "server-data", backend = State.Backend.JSON)
public class ServerData {
    @StateKey String id = "global";
    Reactive<Integer> totalKills = Reactive.of(0);
    Reactive<String> motd = Reactive.of("Welcome!");
}

// Использование
ServerData data = States.get(plugin, ServerData.class);
data.totalKills.increment();

// Сохранение
States.saveGlobal(plugin, ServerData.class);

// Асинхронная загрузка
States.loadGlobal(plugin, ServerData.class, serverData -> {
    // serverData загружена
});
```

### Произвольные ключи

```java
States.of("guild-warriors", GuildData.class);
States.load("guild-warriors", GuildData.class, data -> { ... });
States.save("guild-warriors", GuildData.class);
States.unload("guild-warriors", GuildData.class);
States.delete("guild-warriors", GuildData.class);  // удалить с диска
boolean exists = States.exists("guild-warriors", GuildData.class);
```

### Массовые операции

```java
States.saveAllDirty(PlayerData.class);  // сохранить только изменённые
States.saveAll(PlayerData.class);       // сохранить все кэшированные
States.shutdown();                       // сохранить и остановить все менеджеры
States.shutdown(plugin);                 // только менеджеры конкретного плагина
```

### Что сериализуется

| Тип поля | Сериализация |
|---|---|
| `Reactive<T>` | Значение `.get()` сохраняется, при десериализации `.setSilent()` |
| `ReactiveList<T>` | Как `List` |
| `ReactiveMap<K,V>` | Как `Map` |
| `int`, `long`, `double`, `boolean`, `String` | Напрямую |
| `UUID` | Как строка |
| `List<T>`, `Map<K,V>` | Напрямую |
| `Enum` | Как `.name()` |
| `transient` поля | **Не** сериализуются |
| `static` поля | **Не** сериализуются |
| `@StateKey` поля | Обрабатываются отдельно (не в данных) |

---

## 17. Tasks — планировщик задач

**Файл:** `io.github.fragmer2.bslib.api.task.Tasks`

```java
import io.github.fragmer2.bslib.api.task.Tasks;
import io.github.fragmer2.bslib.api.task.FrameworkTask;
import org.bukkit.scheduler.BukkitTask;

// ====== Синхронные (main thread) ======

// Немедленное выполнение
Tasks.sync().run(() -> player.teleport(loc));

// С задержкой (в тиках, 20 тиков = 1 секунда)
Tasks.sync().delay(40).run(() -> player.sendMessage("2 sec later"));

// Повторяющееся
BukkitTask task = Tasks.sync().delay(0).repeat(20).run(() -> updateScoreboard());
task.cancel(); // остановить

// Повторяющееся с self-cancel
Tasks.sync().repeat(20).run(bukkitTask -> {
    if (shouldStop()) {
        bukkitTask.cancel();
        return;
    }
    doWork();
});

// С трекингом (рекомендуется)
FrameworkTask tracked = Tasks.sync().repeat(20).runTracked(() -> doWork());
tracked.cancel();
boolean cancelled = tracked.isCancelled();
int taskId = tracked.getTaskId();

// ====== Асинхронные ======

Tasks.async().run(() -> saveToDatabase());
Tasks.async().delay(100).run(() -> loadData());
Tasks.async().repeat(1200).run(() -> autoSave()); // каждую минуту

// ====== Шорткат для таймера ======
Tasks.timer(20).run(() -> tick()); // эквивалент sync().repeat(20)

// ====== Диагностика ======
int count = Tasks.trackedTaskCount(); // сколько задач отслеживается
```

---

## 18. AsyncChain — безопасные цепочки

**Файл:** `io.github.fragmer2.bslib.api.thread.AsyncChain`

```java
import io.github.fragmer2.bslib.api.task.Tasks;

// Базовое: async вычисление → sync использование
Tasks.compute(() -> heavyDatabaseQuery())
     .thenSync(result -> player.sendMessage("Result: " + result));

// Цепочка: async → transform async → sync
Tasks.compute(() -> loadFromDB(uuid))
     .thenAsync(data -> enrichWithAPI(data))
     .thenSync(enriched -> applyToPlayer(player, enriched));

// С обработкой ошибок
Tasks.compute(() -> riskyOperation())
     .thenSync(result -> useResult(result))
     .onError(error -> player.sendMessage("§cFailed: " + error.getMessage()));

// С таймаутом
Tasks.compute(() -> slowOperation())
     .timeout(5, java.util.concurrent.TimeUnit.SECONDS)
     .thenSync(result -> use(result))
     .onTimeout(() -> player.sendMessage("§cTimed out!"));

// С Reactive
Tasks.compute(() -> fetchBalance(uuid))
     .thenSync(balance::set); // обновит Reactive → все привязки обновятся

// Отмена
AsyncChain<?> chain = Tasks.compute(() -> longTask())
     .thenSync(r -> { ... });
chain.cancel();
boolean cancelled = chain.isCancelled();
```

---

## 19. Thread Safety — Async утилиты

**Файл:** `io.github.fragmer2.bslib.api.thread.Async`

```java
import io.github.fragmer2.bslib.api.thread.Async;

// Проверки
boolean isMain = Async.isMainThread();
Async.ensureSync();  // throws если не main thread
Async.ensureAsync(); // throws если main thread

// Безопасное выполнение
Async.sync(() -> player.teleport(loc));   // всегда на main thread
Async.async(() -> saveToDatabase());       // всегда асинхронно

// Получить значение синхронно из async контекста (блокирует!)
ItemStack[] contents = Async.syncGet(() -> player.getInventory().getContents());

// Async → Sync паттерн
Async.run(
    () -> loadFromDB(uuid),                  // async
    data -> applyToPlayer(player, data)       // sync
);

// Guard — предупреждение без исключения
Async.guard(); // логирует warning если вызван из async потока

// Режим отладки
Async.setDebug(true); // включает stack trace в guard/ensureSync
```

---

## 20. Кулдауны

**Файл:** `io.github.fragmer2.bslib.api.cooldown.Cooldowns`

```java
import io.github.fragmer2.bslib.api.cooldown.Cooldowns;
import java.util.concurrent.TimeUnit;

// Проверить и установить кулдаун (true = НЕ на кулдауне, действие разрешено)
if (Cooldowns.of(player).key("shop.buy").seconds(5).check()) {
    // Действие выполняется, кулдаун установлен на 5 сек
    buyItem(player);
} else {
    long remaining = Cooldowns.of(player).key("shop.buy").remaining();
    player.sendMessage("§cWait " + remaining + "s");
}

// С bypass-пермишеном
Cooldowns.of(player).key("heal").seconds(10)
    .bypass("admin.heal.bypass")
    .check();

// Разные единицы
Cooldowns.of(player).key("teleport").minutes(5).check();
Cooldowns.of(player).key("special").duration(30, TimeUnit.SECONDS).check();

// Глобальный кулдаун (не привязан к игроку)
if (Cooldowns.global().key("world-event").minutes(30).check()) {
    startWorldEvent();
}

// Быстрая проверка
boolean onCooldown = Cooldowns.isOnCooldown(player, "shop.buy");

// Ручное управление
Cooldowns.of(player).key("pvp").set(30, TimeUnit.SECONDS);
Cooldowns.of(player).key("pvp").clear();

// Оставшееся время
long secondsLeft = Cooldowns.of(player).key("pvp").remaining();
long minutesLeft = Cooldowns.of(player).key("pvp").remaining(TimeUnit.MINUTES);

// Очистить все
Cooldowns.clear();
```

---

## 21. Сообщения и локализация (Msg)

**Файл:** `io.github.fragmer2.bslib.api.message.Msg`

### Инициализация

```java
import io.github.fragmer2.bslib.api.message.Msg;

// В enable():
Msg.init(plugin, "messages.yml");
Msg.setPrefix("§6[Shop] §7");

// Многоязычность
Msg.addLanguage("ru", Config.of(plugin, "messages_ru.yml"));
Msg.addLanguage("en", Config.of(plugin, "messages_en.yml"));
Msg.setDefaultLanguage("en");
```

### messages.yml

```yaml
prefix: "§6[Shop] §7"
shop:
  buy:
    success: "<green>You bought {item} for {price}!"
    fail: "<red>Not enough money! Need {price}."
  sell:
    success: "<green>Sold {item} for {price}!"
welcome:
  title: "<gold><bold>Welcome!"
  subtitle: "<gray>Enjoy your stay"
balance:
  display: "<gold>{player}: {coins} coins"
```

### Отправка сообщений

```java
// Из конфига с заменами
Msg.key("shop.buy.success")
   .replace("item", "Diamond Sword")
   .replace("price", "$500")
   .send(player);

// С префиксом
Msg.key("shop.buy.fail")
   .replace("price", "$1000")
   .prefixed()
   .send(player);

// Без конфига (raw текст)
Msg.of("<red>Error!").send(player);
Msg.of("<green>Done!").prefixed().send(player);

// CommandSender (работает для консоли тоже)
Msg.key("some.key").send(commandSender);

// Title
Msg.key("welcome.title").sendTitle(player);
Msg.key("welcome.title").sendTitle(player,
    java.time.Duration.ofMillis(500),  // fadeIn
    java.time.Duration.ofSeconds(3),    // stay
    java.time.Duration.ofMillis(1000)   // fadeOut
);

// Subtitle
Msg.key("welcome.subtitle").sendSubtitle(player, "welcome.title");

// ActionBar
Msg.key("balance.display").sendActionBar(player);

// Broadcast
Msg.key("some.announcement").broadcast();

// Получить как текст
String text = Msg.key("shop.buy.success")
    .replace("item", "Diamond")
    .replace("price", "$100")
    .text(player);

// Получить как Component
net.kyori.adventure.text.Component comp = Msg.key("welcome.title").component(player);
```

Плейсхолдеры `{player}`, `{world}` и другие зарегистрированные в системе применяются автоматически.

---

## 22. Плейсхолдеры

**Файлы:**
- `io.github.fragmer2.bslib.api.placeholder.Placeholders`
- `io.github.fragmer2.bslib.api.placeholder.PlaceholderRegistry`

### Регистрация плейсхолдеров

```java
import io.github.fragmer2.bslib.api.placeholder.Placeholders;

// Игроковый плейсхолдер
Placeholders.register("coins", player -> String.valueOf(getCoins(player)));
Placeholders.register("rank", player -> getRank(player));

// Статический (без игрока)
Placeholders.register("server_name", () -> org.bukkit.Bukkit.getServer().getName());
Placeholders.register("online", () -> String.valueOf(org.bukkit.Bukkit.getOnlinePlayers().size()));

// Из Reactive
Reactive<Integer> serverCoins = Reactive.of(0);
Placeholders.asPlaceholder("total_coins", serverCoins);

// Per-player Reactive
Placeholders.asPlaceholder("coins",
    player -> States.of(player, PlayerData.class).coins);
```

### Применение

```java
String result = Placeholders.apply(player, "Hello {player}, you have {coins} coins!");
String noPlayer = Placeholders.apply("Server: {server_name}"); // без игрока
```

### Встроенные плейсхолдеры (Paper)

Регистрируются автоматически в `PaperPlaceholderRegistry`:

| Плейсхолдер | Описание |
|---|---|
| `{player}` | Имя игрока |
| `{uuid}` | UUID игрока |
| `{displayname}` | Отображаемое имя |
| `{world}` | Текущий мир |
| `{online}` | Онлайн-игроков |
| `{max_players}` | Макс. слотов |
| `{health}` | Здоровье (int) |
| `{food}` | Уровень еды |
| `{level}` | Уровень опыта |
| `{ping}` | Пинг (мс) |
| `{gamemode}` | Режим игры |

---

## 23. Item Builder

**Файл:** `io.github.fragmer2.bslib.api.item.Item`

```java
import io.github.fragmer2.bslib.api.item.Item;
import org.bukkit.Material;
import org.bukkit.enchantments.Enchantment;
import org.bukkit.inventory.ItemFlag;
import org.bukkit.inventory.ItemStack;

// Простой предмет
ItemStack diamond = Item.of(Material.DIAMOND).build();

// Полная настройка
ItemStack sword = Item.of(Material.DIAMOND_SWORD)
    .amount(1)
    .name("§6Legendary Sword")
    .lore("§7A powerful weapon", "§7Damage: §c100", "", "§eClick to use!")
    .lore(List.of("Additional line"))   // добавляет к существующим
    .enchant(Enchantment.SHARPNESS, 5)
    .enchant(Enchantment.UNBREAKING, 3)
    .glow()                              // свечение (через невидимый чар)
    .unbreakable()
    .hideFlags()                         // скрыть все ItemFlag
    .addFlags(ItemFlag.HIDE_ENCHANTS)   // или конкретные
    .model(1001)                         // CustomModelData
    .build();

// С плейсхолдерами (нужен игрок)
ItemStack personalized = Item.of(Material.PAPER)
    .name("§6{player}'s Stats")
    .lore("§7Coins: {coins}", "§7Level: {level}")
    .build(player); // плейсхолдеры заменяются

// Головы игроков
ItemStack skull = Item.of(Material.PLAYER_HEAD)
    .skullOwner("Notch")                // по нику
    .name("§6Notch's Head")
    .build();

// Кастомная текстура головы (base64)
ItemStack customHead = Item.of(Material.PLAYER_HEAD)
    .skullTexture("eyJ0ZXh0dXJlcyI6ey...")
    .name("§6Custom Head")
    .build();
```

---

## 24. Item Serialization

**Файл:** `io.github.fragmer2.bslib.api.item.Items`

```java
import io.github.fragmer2.bslib.api.item.Items;
import org.bukkit.inventory.ItemStack;

// Сериализация в Base64 строку (для БД)
String data = Items.serialize(itemStack);
// → "rO0ABXNyABpvcmcuYnVra2l0..."

// Десериализация
ItemStack item = Items.deserialize(data);

// Массив предметов (инвентарь)
String invData = Items.serializeArray(player.getInventory().getContents());
ItemStack[] items = Items.deserializeArray(invData);

// Null-safe
String nullResult = Items.serialize(null);         // → null
ItemStack nullItem = Items.deserialize(null);       // → null
ItemStack[] emptyArr = Items.deserializeArray(null); // → ItemStack[0]
```

---

## 25. Interaction API

**Файл:** `io.github.fragmer2.bslib.api.interaction.Interact`

```java
import io.github.fragmer2.bslib.api.interaction.Interact;
import org.bukkit.Material;

// Правый клик с предметом
Interact.onRightClick()
    .with(Material.STICK)
    .handle(ctx -> ctx.player().sendMessage("Magic wand!"))
    .register(plugin);

// Левый клик
Interact.onLeftClick()
    .with(Material.BLAZE_ROD)
    .handle(ctx -> launchFireball(ctx.player()))
    .register(plugin);

// Любой клик с фильтром
Interact.onClick()
    .filter(ctx -> ctx.player().isSneaking())
    .handle(ctx -> ctx.player().sendMessage("Sneaky click!"))
    .register(plugin);

// С пермишеном и без отмены события
Interact.onRightClick()
    .with(Material.COMPASS)
    .permission("myplugin.compass")
    .allowDefault()  // не отменять стандартное действие
    .handle(ctx -> openMenu(ctx.player()))
    .register(plugin);

// Контекст взаимодействия
// ctx.player() — игрок
// ctx.event() — PlayerInteractEvent
// ctx.cancel() — отменить событие
```

---

## 26. Feature Flags

**Файл:** `io.github.fragmer2.bslib.api.feature.Features`

```java
import io.github.fragmer2.bslib.api.feature.Features;

// Инициализация (в enable())
Features.init(plugin, "features.yml");
```

**features.yml:**
```yaml
new-shop: true
pvp-arena: false
beta-gui: true
```

```java
// Проверка
if (Features.isEnabled("new-shop")) {
    enableNewShop();
}
if (Features.isDisabled("pvp-arena")) {
    disablePvP();
}

// Runtime toggle (без перезагрузки конфига)
Features.enable("pvp-arena");
Features.disable("new-shop");
Features.toggle("beta-gui");
Features.set("feature-x", true);

// Сбросить override (вернуть значение из конфига)
Features.reset("pvp-arena");
Features.resetAll();

// Подписка на изменения
Features.onChange("new-shop", enabled -> {
    if (enabled) startShop();
    else stopShop();
});

// Все ключи
Set<String> all = Features.all();
```

Конфиг авто-перезагружается при изменении файла на диске.

---

## 27. Модульная система

BSLib имеет **две** модульные системы:

### API Modules (BSModule) — для потребителей

**Файлы:**
- `io.github.fragmer2.bslib.api.module.BSModule`
- `io.github.fragmer2.bslib.api.module.AbstractModule`
- `io.github.fragmer2.bslib.api.module.ModuleContext`
- `io.github.fragmer2.bslib.api.module.ModuleManager`
- `io.github.fragmer2.bslib.api.module.ModuleRegistry`

```java
import io.github.fragmer2.bslib.api.module.BSModule;
import io.github.fragmer2.bslib.api.module.AbstractModule;
import io.github.fragmer2.bslib.api.module.ModuleContext;

// Способ 1: интерфейс BSModule
public class ScoreboardModule implements BSModule {
    @Override
    public String getId() { return "scoreboard"; }

    @Override
    public String getName() { return "Scoreboard Module"; }

    @Override
    public String getVersion() { return "1.0.0"; }

    @Override
    public String[] getDependencies() { return new String[]{"core"}; }

    @Override
    public void onEnable(ModuleContext ctx) {
        ctx.container().register(ScoreboardManager.class, new ScoreboardManagerImpl());
        ctx.logger().info("Scoreboard module enabled!");
        ctx.plugin(); // доступ к Plugin
    }

    @Override
    public void onDisable() { /* очистка */ }
}

// Способ 2: AbstractModule (удобнее)
public class MyModule extends AbstractModule {
    @Override
    public String getId() { return "my-module"; }

    @Override
    public void onEnable(ModuleContext context) {
        super.onEnable(context); // сохраняет context
        registerListeners(new MyListener());
    }
}
```

### Регистрация модулей

```java
// Способ 1: В ModuleRegistry (глобально, загружается автоматически)
// Файл: ModuleRegistry.java
static {
    modules.add(ScoreboardModule::new);
    modules.add(MyModule::new);
}

// Способ 2: Runtime через API
BSLib.getModuleManager().register(new ScoreboardModule());
BSLib.getModuleManager().enable("scoreboard");

// Способ 3: Через FrameworkPlugin
registerModule(new ScoreboardModule());

// Проверка
boolean enabled = BSLib.isModuleEnabled("scoreboard");
BSModule module = BSLib.getModule("scoreboard");
```

### Paper Modules — внутренние модули BSLib

**Файлы:**
- `io.github.fragmer2.bslib.paper.module.PaperModule`
- `io.github.fragmer2.bslib.paper.module.PaperModuleContext`
- `io.github.fragmer2.bslib.paper.module.PaperModuleManager`
- `io.github.fragmer2.bslib.paper.module.PaperModuleRegistry`

Для внутренних компонентов BSLib Paper:

```java
// В PaperModuleRegistry.java:
static {
    modules.add(GuiPaperModule::new);
    modules.add(CommandsPaperModule::new);
}
```

---

## 28. Services — глобальный реестр сервисов

**Файл:** `io.github.fragmer2.bslib.api.service.Services`

В отличие от `ServiceContainer` (внутренний DI), `Services` — глобальный реестр для межплагинной интеграции.

```java
import io.github.fragmer2.bslib.api.service.Services;

// Плагин-провайдер
Services.provide(Economy.class, new VaultEconomy());
Services.provide(Database.class, "mysql", new MySQLDb());

// Ленивая регистрация
Services.provideLazy(HeavyService.class, HeavyService::new);
Services.provideLazy(HeavyService.class, "named", () -> new HeavyService());

// Плагин-потребитель
Economy eco = Services.get(Economy.class);
Database db = Services.get(Database.class, "mysql");
Economy fallback = Services.getOrDefault(Economy.class, new FallbackEconomy());

// Проверка
boolean hasEco = Services.has(Economy.class);
boolean hasMysql = Services.has(Database.class, "mysql");

// Слушатель регистрации (вызывается когда сервис появится)
Services.onProvide(Economy.class, eco -> {
    getLogger().info("Economy service available!");
    setupShop(eco);
});
// Если сервис уже зарегистрирован — колбэк вызовется немедленно

// Удаление
Services.remove(Economy.class);
Services.remove(Database.class, "mysql");

// Диагностика
int count = Services.registeredCount();
int lazyCount = Services.lazyCount();
Set<String> keys = Services.serviceKeys();

// Очистка (BSLib disable)
Services.clear();
```

**Важно:** `Services.provide()` автоматически регистрирует сервис и в `BSLib.getContainer()` для поддержки `@Inject`.

---

## 29. Debug и диагностика

### Debug — отчёты и тайминги

**Файл:** `io.github.fragmer2.bslib.api.debug.Debug`

```java
import io.github.fragmer2.bslib.api.debug.Debug;

// Включить/выключить
Debug.enable();
Debug.disable();
Debug.toggle();
boolean on = Debug.isEnabled();

// Замер времени
Debug.trackTime("shop-update", () -> updateShop());

// Ручной замер
long start = Debug.startTiming();
doWork();
Debug.endTiming("my-task", start);

// try-with-resources
try (Debug.TraceScope scope = Debug.trace("complex-operation")) {
    doComplexWork();
}

// С возвратом значения
Result result = Debug.trace("compute", () -> computeResult());

// Отчёт в чат
Debug.report(sender);       // память, TPS, игроки, тайминги
Debug.doctor(sender, plugin); // расширенная диагностика (services, reactive, tasks)

// Получить тайминги программно
Map<String, String> timings = Debug.timingSummary();

// Сброс таймингов
Debug.resetTimings();
```

### GuiInspector — отладка GUI

**Файл:** `io.github.fragmer2.bslib.api.debug.GuiInspector`

```java
import io.github.fragmer2.bslib.api.debug.GuiInspector;

// Управление dev-режимом
GuiInspector.enable(player);   // включить (клики показывают debug-инфо)
GuiInspector.disable(player);  // выключить
GuiInspector.toggle(player);   // переключить
boolean dev = GuiInspector.isEnabled(player);

// Средний рендер (для диагностики)
double avgMs = GuiInspector.averageRenderMillis();

// Очистка
GuiInspector.clearStats();
GuiInspector.clearPlayer(player);
```

Когда dev-режим включён, клик по любому слоту GUI показывает:
- Класс меню, размер, номер слота (ряд/колонка)
- Тип кнопки (static/dynamic), реактивность
- Время рендера, cancel-политика
- Статистика рендеров (кол-во, обновлений/сек, среднее время)
- Политики безопасности

### Команды BSLib

| Команда | Пермишен | Описание |
|---|---|---|
| `/bslib` | — | Справка |
| `/bslib debug` | `bslib.debug` | Отчёт (память, TPS, плагины, тайминги) |
| `/bslib doctor` | `bslib.debug` | Глубокая диагностика |
| `/bslib inspect gui` | `bslib.debug` | GUI-статистика |
| `/bslib inspect reactive` | `bslib.debug` | Reactive-привязки |
| `/bslib inspect services` | `bslib.debug` | Зарегистрированные сервисы |
| `/bslib dev` | `bslib.dev` | Переключить GUI Inspector |
| `/bslib reload <plugin>` | `bslib.reload` | Live reload плагина |
| `/bslib reload hard <plugin>` | `bslib.reload` | Hard reload плагина |
| `/bslib plugins` | `bslib.debug` | Список FrameworkPlugin |
| `/bslib modules` | `bslib.debug` | Список Paper-модулей |

---

## 30. Lifecycle-хуки

**Файлы:**
- `io.github.fragmer2.bslib.api.lifecycle.OnEnable`
- `io.github.fragmer2.bslib.api.lifecycle.OnDisable`
- `io.github.fragmer2.bslib.api.lifecycle.OnReload`

```java
import io.github.fragmer2.bslib.api.lifecycle.OnEnable;
import io.github.fragmer2.bslib.api.lifecycle.OnDisable;
import io.github.fragmer2.bslib.api.lifecycle.OnReload;

public class MyService {

    @OnEnable
    public void startup() {
        // Вызывается при включении плагина
        // (после enable(), для всех managed объектов)
    }

    @OnDisable
    public void shutdown() {
        // Вызывается при отключении плагина
        // (после disable(), для всех managed объектов)
    }

    @OnReload
    public void reload() {
        // Вызывается при /bslib reload <plugin>
        // (после перезагрузки конфигов)
    }
}
```

Хуки вызываются для:
- Самого `FrameworkPlugin`
- Всех объектов из `registerCommands()`, `registerListener()`, `manage()`
- Всех объектов, найденных через `@AutoScan`

---

## 31. Live Reload

```java
// Из кода:
FrameworkPlugin plugin = ...;

// Лёгкая: конфиги + re-inject + @OnReload
plugin.reload();

// Горячая: конфиги + re-inject + @OnReload + пересоздание меню
plugin.liveReload();

// Полная: отключить всё → пересканировать → включить заново
plugin.hardReload();
```

Или через команды:
```
/bslib reload MyPlugin       — liveReload
/bslib reload hard MyPlugin  — hardReload
```

---

## 32. Capability Registry

**Файл:** `io.github.fragmer2.bslib.api.capability.PluginCapabilityRegistry`

Экспериментальный реестр возможностей плагинов:

```java
import io.github.fragmer2.bslib.api.capability.PluginCapabilityRegistry;

// Плагин объявляет свои возможности
PluginCapabilityRegistry.provide("MyPlugin", "economy", "shops");

// Плагин объявляет требования
PluginCapabilityRegistry.require("ShopAddon", "economy");

// Проверка
List<String> missing = PluginCapabilityRegistry.validateMissing("ShopAddon");
if (!missing.isEmpty()) {
    getLogger().warning("Missing: " + missing);
}

Set<String> provided = PluginCapabilityRegistry.providedBy("MyPlugin");
```

---

## 33. PluginMessageBus

**Файл:** `io.github.fragmer2.bslib.api.messaging.PluginMessageBus`

Локальная межплагинная шина сообщений по топикам:

```java
import io.github.fragmer2.bslib.api.messaging.PluginMessageBus;

// Подписка
PluginMessageBus.subscribe("economy.update", (Object payload) -> {
    Map<String, Object> data = (Map<String, Object>) payload;
    // обработка
});

// Публикация
PluginMessageBus.publish("economy.update", Map.of("player", "Steve", "amount", 500));

// Очистка
PluginMessageBus.clearTopic("economy.update");
PluginMessageBus.clearAll();
```

---

## 34. RemoteBridge

**Файл:** `io.github.fragmer2.bslib.api.messaging.RemoteBridge`

SPI для будущей Redis/WebSocket синхронизации:

```java
import io.github.fragmer2.bslib.api.messaging.RemoteBridge;

public class RedisRemoteBridge implements RemoteBridge {
    @Override
    public void publish(String channel, String payload) {
        // Redis publish
    }

    @Override
    public void subscribe(String channel, java.util.function.Consumer<String> consumer) {
        // Redis subscribe
    }

    @Override
    public boolean isConnected() {
        return redisClient.isConnected();
    }
}
```

---

## 35. Аннотации API Status

**Файл:** `io.github.fragmer2.bslib.api.annotation.ApiStatus`

```java
import io.github.fragmer2.bslib.api.annotation.ApiStatus;

@ApiStatus.Internal        // внутренний API, может измениться
public class InternalImpl { ... }

@ApiStatus.Experimental(since = "1.0.1", notes = "Может измениться")
public class BetaFeature { ... }
```

---

## 36. Структура проекта

```
bslib/
├── pom.xml                          # Родительский POM (Java 21, Paper 1.21.1)
├── bslib-api/                       # API модуль (интерфейсы, аннотации, утилиты)
│   ├── pom.xml
│   └── src/main/java/io/github/fragmer2/bslib/
│       ├── api/
│       │   ├── BSLib.java                    # Главная точка входа
│       │   ├── FrameworkPlugin.java          # Базовый класс плагина
│       │   ├── GuiManagerProvider.java       # Абстракция GuiManager
│       │   ├── animation/
│       │   │   ├── Animation.java            # Анимация кнопок
│       │   │   └── Frame.java                # Кадр анимации
│       │   ├── annotation/
│       │   │   └── ApiStatus.java            # @Internal, @Experimental
│       │   ├── button/
│       │   │   ├── Button.java               # Кнопка GUI
│       │   │   └── ClickContext.java          # Контекст клика
│       │   ├── capability/
│       │   │   └── PluginCapabilityRegistry.java
│       │   ├── command/
│       │   │   ├── Arg.java                  # Аннотация аргумента
│       │   │   ├── Command.java              # Аннотация команды
│       │   │   ├── CommandRegistry.java       # Интерфейс реестра
│       │   │   ├── CommandRegistryFactory.java
│       │   │   ├── ConsoleOnly.java
│       │   │   ├── Cooldown.java
│       │   │   ├── JoinArgs.java
│       │   │   ├── Optional.java
│       │   │   ├── Permission.java
│       │   │   ├── PlayerOnly.java
│       │   │   ├── Subcommand.java
│       │   │   ├── TabComplete.java
│       │   │   └── TabType.java
│       │   ├── config/
│       │   │   └── Config.java               # Конфигурация
│       │   ├── cooldown/
│       │   │   └── Cooldowns.java             # Кулдауны
│       │   ├── debug/
│       │   │   ├── Debug.java                 # Отладка, тайминги
│       │   │   └── GuiInspector.java          # GUI Inspector
│       │   ├── di/
│       │   │   ├── Inject.java                # @Inject
│       │   │   ├── Service.java               # @Service
│       │   │   └── ServiceContainer.java      # DI-контейнер
│       │   ├── event/
│       │   │   ├── Bus.java                   # Шина событий
│       │   │   └── Events.java                # Fluent listener API
│       │   ├── feature/
│       │   │   └── Features.java              # Feature flags
│       │   ├── interaction/
│       │   │   └── Interact.java              # Interaction API
│       │   ├── item/
│       │   │   ├── Item.java                  # Item builder
│       │   │   └── Items.java                 # Item serialization
│       │   ├── lifecycle/
│       │   │   ├── AutoScan.java              # @AutoScan
│       │   │   ├── EventListener.java         # @EventListener
│       │   │   ├── OnDisable.java
│       │   │   ├── OnEnable.java
│       │   │   ├── OnReload.java
│       │   │   └── PluginScanner.java         # Сканер классов
│       │   ├── menu/
│       │   │   ├── InventoryPolicy.java       # Политики безопасности
│       │   │   ├── LayoutMenu.java            # Меню по шаблону
│       │   │   ├── Menu.java                  # Базовое меню
│       │   │   ├── MenuView.java              # Интерфейс представления
│       │   │   └── ReactiveMenu.java          # Декларативное меню
│       │   ├── message/
│       │   │   └── Msg.java                   # Сообщения, локализация
│       │   ├── messaging/
│       │   │   ├── PluginMessageBus.java      # Локальная шина
│       │   │   └── RemoteBridge.java          # SPI для удалённых мостов
│       │   ├── module/
│       │   │   ├── AbstractModule.java
│       │   │   ├── BSModule.java
│       │   │   ├── Module.java                # Альтернативный интерфейс
│       │   │   ├── ModuleContext.java
│       │   │   ├── ModuleManager.java
│       │   │   └── ModuleRegistry.java
│       │   ├── placeholder/
│       │   │   ├── PlaceholderRegistry.java   # Интерфейс
│       │   │   └── Placeholders.java          # Фасад
│       │   ├── reactive/
│       │   │   ├── Reactive.java              # Реактивное значение
│       │   │   ├── ReactiveBinding.java       # Привязки к UI
│       │   │   ├── ReactiveList.java          # Реактивный список
│       │   │   ├── ReactiveMap.java           # Реактивная карта
│       │   │   └── Subscription.java          # Отписка
│       │   ├── service/
│       │   │   └── Services.java              # Глобальный реестр
│       │   ├── session/
│       │   │   ├── Session.java               # Данные сессии
│       │   │   └── Sessions.java              # Менеджер сессий
│       │   ├── state/
│       │   │   ├── State.java                 # @State
│       │   │   ├── StateKey.java              # @StateKey
│       │   │   ├── StateManager.java          # Менеджер типа
│       │   │   ├── StateSerializer.java       # Сериализация
│       │   │   └── States.java                # Фасад
│       │   ├── task/
│       │   │   ├── BukkitSchedulerAdapter.java
│       │   │   ├── FrameworkTask.java
│       │   │   ├── SchedulerAdapter.java
│       │   │   └── Tasks.java                 # Планировщик
│       │   └── thread/
│       │       ├── Async.java                 # Thread safety
│       │       └── AsyncChain.java            # Async цепочки
│       └── internal/
│           ├── error/
│           │   └── FrameworkExceptionHandler.java
│           └── package-info.java
│
└── bslib-paper/                     # Runtime плагин
    ├── pom.xml                      # Шейдит bslib-api
    └── src/main/
        ├── java/io/github/fragmer2/bslib/paper/
        │   ├── BSLibPlugin.java              # Главный плагин
        │   ├── PaperGuiManager.java          # Адаптер GuiManager
        │   ├── command/
        │   │   ├── CooldownManager.java
        │   │   ├── PaperCommandRegistry.java  # Реализация команд
        │   │   └── PaperCommandRegistryFactory.java
        │   ├── gui/
        │   │   ├── GuiManager.java            # Реализация GUI
        │   │   └── MenuViewImpl.java          # Реализация MenuView
        │   ├── module/
        │   │   ├── PaperModule.java
        │   │   ├── PaperModuleContext.java
        │   │   ├── PaperModuleManager.java
        │   │   └── PaperModuleRegistry.java
        │   └── placeholder/
        │       └── PaperPlaceholderRegistry.java
        └── resources/
            └── plugin.yml
```

---

## Быстрый старт: полный плагин за 5 минут

```java
// ===== Plugin.java =====
package com.example.demo;

import io.github.fragmer2.bslib.api.FrameworkPlugin;
import io.github.fragmer2.bslib.api.lifecycle.AutoScan;

@AutoScan
public final class DemoPlugin extends FrameworkPlugin {}

// ===== DemoCommands.java =====
package com.example.demo;

import io.github.fragmer2.bslib.api.command.*;
import org.bukkit.entity.Player;

@Command(value = "demo", description = "Demo commands")
public class DemoCommands {

    @Subcommand("hello")
    @PlayerOnly
    public void hello(Player sender) {
        sender.sendMessage("§aHello from BSLib!");
    }

    @Subcommand("menu")
    @PlayerOnly
    public void menu(Player sender) {
        new DemoMenu().open(sender);
    }
}

// ===== DemoMenu.java =====
package com.example.demo;

import io.github.fragmer2.bslib.api.menu.LayoutMenu;
import io.github.fragmer2.bslib.api.button.Button;
import io.github.fragmer2.bslib.api.item.Item;
import org.bukkit.Material;

public class DemoMenu extends LayoutMenu {
    public DemoMenu() {
        super("§6Demo Menu", 3,
            "#########",
            "#..A..B.#",
            "#########"
        );
        secure();
    }

    @Override
    protected void setupLayout() {
        fill('#', Material.GRAY_STAINED_GLASS_PANE);
        bind('A', Button.of(
            Item.of(Material.DIAMOND).name("§bInfo").lore("§7Click me!").build()
        ).click(ctx -> ctx.player().sendMessage("§bYou clicked the diamond!")));

        bind('B', Button.of(
            Item.of(Material.BARRIER).name("§cClose").build()
        ).click(ctx -> ctx.close()));
    }
}

// ===== DemoListener.java =====
package com.example.demo;

import io.github.fragmer2.bslib.api.lifecycle.EventListener;
import org.bukkit.event.EventHandler;
import org.bukkit.event.player.PlayerJoinEvent;

@EventListener
public class DemoListener {
    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        event.getPlayer().sendMessage("§aWelcome! Use /demo for commands.");
    }
}
```

**plugin.yml:**
```yaml
name: DemoPlugin
version: 1.0.0
main: com.example.demo.DemoPlugin
api-version: "1.21"
depend: [BSLib]
```

Всё. Три класса, нулевой бойлерплейт. BSLib найдёт и зарегистрирует всё автоматически.