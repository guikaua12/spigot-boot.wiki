# Spigot Integration Explained

The core container knows nothing about Bukkit. The Spigot layer is a separate module that adapts the container
to the Bukkit platform. This separation means the core DI system is testable in plain JUnit without a running
server, and it leaves the door open for other platform adapters in the future.

## A component that handles events and injects the plugin

```java
@Component
public class JoinListener implements Listener {

    private final MyPlugin plugin;
    private final WelcomeService welcomeService;

    public JoinListener(MyPlugin plugin, WelcomeService welcomeService) {
        this.plugin = plugin;
        this.welcomeService = welcomeService;
    }

    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        welcomeService.greet(event.getPlayer());
        plugin.getLogger().info(event.getPlayer().getName() + " joined");
    }
}
```

No call to `Bukkit.getPluginManager().registerEvents(...)` anywhere. Spigot Boot discovers `JoinListener` as a
`@Component`, instantiates it with its dependencies, and registers it as a Bukkit listener automatically. When the
plugin disables, the listener is unregistered automatically as well.

Injecting `MyPlugin` works because `SpigotCoreModule` registers the unwrapped plugin class into the container
before any user-defined beans are instantiated.

## SpigotBootPlugin

`SpigotBootPlugin` wraps your `JavaPlugin` and implements the `BootPlugin` interface the container expects.

```java
public class Main extends JavaPlugin {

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

`SpigotBootPlugin` delegates all `BootPlugin` methods to the wrapped `JavaPlugin`. The `getMainClass()` method
calls `ProxyUtils.getRealClass(javaPlugin)` to unwrap any proxy layers and return the actual plugin class. Equality
between two `SpigotBootPlugin` instances is based on the wrapped `JavaPlugin`, not the wrapper.

## SpigotCoreModule

`SpigotCoreModule` is auto-discovered via its marker file at
`META-INF/spigot-boot/modules/tech.guilhermekaua.spigotboot.core.spigot.SpigotCoreModule` and carries
`@Order(-1000)`, so it always initializes before any user-defined module.

What it registers into the container:

- `Plugin` (the Bukkit interface)
- `JavaPlugin`
- The real main plugin class (the unwrapped result of `ProxyUtils.getRealClass(javaPlugin)`)

Because all three are registered, constructor injection of any of those types works without any manual setup:

```java
@Component
public class MyService {

    public MyService(JavaPlugin plugin) {
        // works
    }
}
```

```java
@Component
public class MyService {

    public MyService(MyPlugin plugin) {
        // also works, because the real class is registered
    }
}
```

**Important:** The container registers these during the `MODULES` phase at order `-1000`. Any module with a higher
order number can safely constructor-inject the plugin.

## BukkitListenerAutoRegistrar

`BukkitListenerAutoRegistrar` is a `ContextReadyListener` that runs after all beans have been instantiated and
native plugin injection is complete (default order 0). It:

1. Scans all instantiated beans for those implementing Bukkit's `Listener` interface.
2. Calls `Bukkit.getPluginManager().registerEvents(listener, plugin)` for each one.
3. Registers a context shutdown hook that unregisters all those listeners when the plugin disables.

The result is zero boilerplate for event registration. Any bean, regardless of stereotype, that implements
`Listener` is auto-registered. A `@Configuration` class implementing `Listener` would be registered too, though
that is an unusual pattern.

*Note:* `BukkitListenerAutoRegistrar` uses `getBeansByType(Listener.class)` on the `BeanInstanceRegistry`, which
returns instantiated beans only. If a bean implementing `Listener` is not instantiated by the end of the `INSTANTIATE`
phase (which would be unusual since all scanned components are eagerly resolved), it will not be picked up.

## Injecting the plugin instance

Since `SpigotCoreModule` registers `Plugin`, `JavaPlugin`, and the concrete class, you can inject the plugin
in constructors, fields, or setters just like any other bean:

```java
@Service
public class TaskService {

    private final JavaPlugin plugin;

    public TaskService(JavaPlugin plugin) {
        this.plugin = plugin;
    }

    public void runLater(Runnable task, long delayTicks) {
        Bukkit.getScheduler().runTaskLater(plugin, task, delayTicks);
    }
}
```

## Utilities in spigot-boot-core-spigot

The `spigot-boot-core-spigot` artifact ships several Bukkit-specific utilities alongside the adapter layer:

- `ColorUtil`: translates `&`-prefixed color codes and handles hex colors.
- `ItemBuilder`: fluent builder for `ItemStack` construction with meta manipulation.
- `ItemUtils`: common item inspection and comparison helpers.
- `Utils`: miscellaneous Bukkit conveniences that do not fit the other categories.

These are plain utility classes; they are not beans and are not managed by the container.

## Maven dependency

```xml
<dependency>
    <groupId>tech.guilhermekaua.spigot-boot</groupId>
    <artifactId>spigot-boot-core-spigot</artifactId>
    <version>3.0.0</version>
</dependency>
```

`spigot-boot-core-spigot` depends on `spigot-boot-core` transitively, so you do not need to add both. Adding
`spigot-boot-core-spigot` is sufficient for a Bukkit-based plugin.

The module auto-discovery marker is bundled inside the artifact:

```
META-INF/spigot-boot/modules/tech.guilhermekaua.spigotboot.core.spigot.SpigotCoreModule
```

No manual module registration is required. Shading and relocation are handled by the `ModuleDiscovery` FQCN
rewriting mechanism. See [Getting Started](GettingStarted) for the full Maven setup.
