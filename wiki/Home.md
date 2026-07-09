# Getting Started

Here is a complete, minimal plugin class. Everything below this snippet explains what each piece does and why it exists.

```java
public class MyPlugin extends JavaPlugin {

    private BootPlugin bootPlugin;

    @Override
    public void onEnable() {
        bootPlugin = new SpigotBootPlugin(this);
        SpigotBoot.initialize(bootPlugin);
    }

    @Override
    public void onDisable() {
        SpigotBoot.onDisable(bootPlugin);
    }
}
```

That is the entire bootstrap. No manual `registerEvents()`. No `getCommand(...).setExecutor(...)`. No service locator. The framework scans your classpath, wires dependencies, and hands you ready-to-use beans.

## What Spigot Boot replaces

In a typical Bukkit plugin, `onEnable()` becomes a wall of imperative wiring:

```java
// the old way
MyService service = new MyService(this);
getServer().getPluginManager().registerEvents(new JoinListener(service), this);
getCommand("mycommand").setExecutor(new MyCommandExecutor(service));
```

Every time you add a class you touch `onEnable()`. Every dependency change propagates manually. Spigot Boot removes that entirely. You declare what a class needs via constructor parameters or `@Inject` annotations, and the container resolves the graph automatically.

## Maven setup

Add the relevant dependencies to your `pom.xml`. For a Bukkit plugin, `spigot-boot-core-spigot` is the adapter artifact and it already pulls in `spigot-boot-core` transitively. If you prefer declaring both artifacts explicitly, these are the coordinates.

```xml
<dependency>
    <groupId>tech.guilhermekaua.spigot-boot</groupId>
    <artifactId>spigot-boot-core</artifactId>
    <version>3.2.0</version>
</dependency>
```

```xml
<dependency>
    <groupId>tech.guilhermekaua.spigot-boot</groupId>
    <artifactId>spigot-boot-core-spigot</artifactId>
    <version>3.2.0</version>
</dependency>
```

The two-module split is intentional. `spigot-boot-core` contains the entire DI container, lifecycle engine, component scanning, configuration processing, and module system with no Bukkit dependency. `spigot-boot-core-spigot` sits on top and contributes the `SpigotBootPlugin` adapter, the `SpigotCoreModule` that registers `Plugin` and `JavaPlugin` as beans, and `BukkitListenerAutoRegistrar` which auto-registers every `Listener` bean with Bukkit at startup.

If you declare only `spigot-boot-core-spigot`, Maven will still bring in `spigot-boot-core` for you.

If you are building a module that should work outside of Spigot (for testing or reuse), depend only on `spigot-boot-core`.

## Your first component

Any class annotated with `@Component` (or a meta-stereotype like `@Service`) is automatically discovered and registered as a bean. Bukkit `Listener` classes get an extra benefit: `BukkitListenerAutoRegistrar` finds all beans that implement `Listener` and calls `registerEvents` on them without you writing a single line in `onEnable()`.

```java
@Component
@RequiredArgsConstructor
public class JoinListener implements Listener {

    private final WelcomeService welcomeService;

    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        welcomeService.greet(event.getPlayer());
    }
}
```

`WelcomeService` will be injected via the single constructor automatically. There is no need for `@Inject` when there is exactly one constructor.

```java
@Service
@RequiredArgsConstructor
public class WelcomeService {

    private final JavaPlugin plugin;

    public void greet(Player player) {
        player.sendMessage(plugin.getName() + ": Welcome!");
    }
}
```

`JavaPlugin` is registered as a bean by `SpigotCoreModule`, so it can be injected anywhere.

## How auto-discovery works

When you call `SpigotBoot.initialize(bootPlugin)`, the framework enables auto-discovery. It scans classpath resources under `META-INF/spigot-boot/modules/` to find module descriptor files. Each file name is the fully qualified class name of a `Module` implementation. Those modules are loaded in `@Order` sequence.

The `SCAN` phase then scans:

- `tech.guilhermekaua.spigotboot.core` (always)
- the package of your plugin main class
- the package of each active module's class (one package per module)

Package roots are minimized before scanning so that if your main class is in `com.example.plugin` and a module adds `com.example.plugin.util`, only `com.example.plugin` is scanned. No class is visited twice.

You do not need to list modules or scan roots explicitly unless you want fine-grained control.

## Fine-grained control with SpigotBootBuilder

`SpigotBoot.initialize(bootPlugin)` is a convenience shortcut. For production plugins, `SpigotBootBuilder` gives you explicit control.

```java
SpigotBoot.builder(bootPlugin)
    .autoDiscover()
    .exclude(SomeLegacyModule.class)
    .module(MyCustomModule.class)
    .module(AnotherModule.class, -500)
    .initialize();
```

- `autoDiscover()` enables classpath discovery exactly as the shortcut does.
- `exclude(Class)` removes a discovered module from the load list. Useful when a dependency ships a module you do not want.
- `module(Class)` registers an explicit module. Explicit entries override discovered ones when they refer to the same class.
- `module(Class, int)` registers with an explicit order that overrides both the discovered order and any `@Order` annotation.
- `initialize()` triggers the full context startup.

In non-auto-discover mode, duplicate explicit registrations are deduplicated by class, with the last explicit entry winning.

## Retrieving the context after startup

`SpigotBoot.initialize(...)` does return the context. Use it if you need to access any bean programmatically:

```java
Context context = SpigotBoot.initialize(bootPlugin);
MyService service = context.getBean(MyService.class);
```

Inside components, inject what you need via the constructor. Reaching for `getContext` from application code is usually a sign the dependency should be injected instead.

## Teardown on disable

Always call `SpigotBoot.onDisable(bootPlugin)` from `onDisable()`. It runs shutdown hooks registered by modules and components, invokes `ContextPreDestroyProcessor` beans (which includes shutting down executor services), and clears the dependency registry.

Skipping `onDisable` leaks resources and leaves the context in a stale state if the plugin is reloaded.

## Where to go next

For commands, see the [Commands](Commands_Home) section. The commands subsystem uses its own annotation model built on top of the core container.

For database access, see [Data JDBC Explained](DataJDBC_DataJdbcExplained). The data-jdbc module provides repositories, entity mapping, and query methods backed by the same DI container.

For typed configuration, see the [Config](Config_Home) section. The config-spigot module binds YAML into injectable config classes that stay live across reloads, with Bukkit type serializers, folder-based collections, and cross-config references.

For the Bukkit-specific helpers that ship alongside the container, building items, translating colours, resolving sounds, scheduling on the right thread, and holding a temporary chat conversation with a player, read [Utilities Explained](UtilitiesExplained).

For a complete understanding of how the container initializes, read [Lifecycle Explained](LifecycleExplained).
