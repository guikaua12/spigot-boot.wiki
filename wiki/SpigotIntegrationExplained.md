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
2. Registers each one via one of two paths. A non-proxied listener is registered natively with
   `plugin.getServer().getPluginManager().registerEvents(listener, plugin)`. A proxied listener
   (where `ProxyUtils.isProxy(listener)` is true) is instead bound through
   `proxiedListenerEventBinder.register(plugin, listener)`, because the proxy subclass drops the
   `@EventHandler` annotations and native registration would discover no handlers on it.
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

## Detecting the server version

```java
@Service
public class FeatureService {

    private final ServerVersion serverVersion;

    public FeatureService(ServerVersion serverVersion) {
        this.serverVersion = serverVersion;
    }

    public boolean supportsBundleItems() {
        return serverVersion.isAtLeast(1, 21);
    }
}
```

`ServerVersion` is a small immutable value object that reports the Minecraft version of the running
server. The `spigot-boot-core-spigot` module contributes it as a bean through a `@Configuration`, so
any component can inject it and branch on the version without parsing strings by hand. See
[Configuration Beans Explained](ConfigurationBeansExplained) for how those `@Bean` definitions are
discovered.

Bukkit itself only hands you `Bukkit.getBukkitVersion()`, a raw string such as
`1.21.4-R0.1-SNAPSHOT`, and the package name behind `Bukkit.getServer().getClass()`, whose
`v1_19_R3`-style suffix disappeared on Paper 1.20.5 and newer. Every plugin that needs
version-dependent behavior tends to re-implement the same brittle regex, usually capturing only the
minor number and mishandling the modern un-versioned package. `ServerVersion` does that parsing once,
correctly, and hands back a comparable value.

You can reach the version two ways. Inside the container, inject `ServerVersion` as in the example
above. Outside the container, where injection is not available such as a static helper or an early
bootstrap path, call the cached static accessor:

```java
ServerVersion version = ServerVersion.current();
```

`current()` reads Bukkit once and caches the result for the rest of the process, since a running
server never changes its version while it is up. The injected bean is the very same value `current()`
returns.

Compare versions with the helper methods rather than inspecting the numbers yourself:

- `isAtLeast(int major, int minor)` and `isAtLeast(int major, int minor, int patch)` report whether
  the server is at or above the given version. `isAtLeast(1, 20)` means `1.20.0` or newer.
- `isOlderThan(int major, int minor)` is the exact complement of `isAtLeast(major, minor)`.
- `ServerVersion` implements `Comparable<ServerVersion>`, ordered by the `(major, minor, patch)`
  triple, so two instances can be compared or sorted directly.

The raw components remain available through `getMajor()`, `getMinor()`, and `getPatch()`, and the
original string through `getRawVersion()`. `getPatch()` returns `0` when the version omits a patch, so
a bare `1.21` parses as `1.21.0`.

For the rare code that still reaches into NMS, `getNmsPackageSuffix()` returns an `Optional<String>`
holding the legacy CraftBukkit suffix such as `v1_19_R3`, or an empty `Optional` on modern
un-versioned servers; `hasVersionedNmsPackage()` is the boolean form of the same question. The suffix
is metadata only and does not participate in equality, hashing, or ordering, so two `ServerVersion`
values with the same numbers are equal even when one carries a suffix and the other does not.

Detection never throws. If the version string cannot be parsed, the three components are `-1`,
`getRawVersion()` still returns whatever Bukkit reported, and every `isAtLeast(...)` call returns
`false` (so `isOlderThan(...)` returns `true`). Bean creation therefore stays safe even on an exotic
or future server whose version string does not match the expected shape.

*Note:* the comparison helpers assume the conventional `1.x` numbering. On a renumbered scheme whose
version string leads with a different major, for example a hypothetical `26.x`, the numbers are still
reported faithfully, so `getMajor()` returns `26`, but `isAtLeast(1, 20)` stops being a meaningful
"is this modern" test. Branch on the specific component you care about in that situation.

To override the detected value, for instance to pin a version inside a test harness, register your
own `ServerVersion` bean. The framework's binding is guarded by `@ConditionalOnMissingBean`, so a
plugin-provided bean takes precedence; see [Conditions Explained](ConditionsExplained) for how that
guard resolves.

## Utilities in spigot-boot-core-spigot

The `spigot-boot-core-spigot` artifact ships several Bukkit-specific helpers alongside the adapter layer: `ItemBuilder` and `ItemUtils` for items, `ColorUtil` and `ChatMarkup` for coloured and interactive text, `SoundCompat` for cross-version sounds, `PlatformScheduler` for Folia-aware scheduling, `Utils` for miscellaneous conveniences, and `ChatUtils` for temporary player chat conversations. All of these have a dedicated page in [Utilities Explained](UtilitiesExplained). Apart from `PlatformScheduler`, which is an injected bean, they are plain helper classes the container does not manage.

## Maven dependency

```xml
<dependency>
    <groupId>tech.guilhermekaua.spigot-boot</groupId>
    <artifactId>spigot-boot-core-spigot</artifactId>
    <version>3.2.0</version>
</dependency>
```

`spigot-boot-core-spigot` depends on `spigot-boot-core` transitively, so you do not need to add both. Adding
`spigot-boot-core-spigot` is sufficient for a Bukkit-based plugin.

The module auto-discovery marker is bundled inside the artifact:

```
META-INF/spigot-boot/modules/tech.guilhermekaua.spigotboot.core.spigot.SpigotCoreModule
```

No manual module registration is required. Shading and relocation are handled by the `ModuleDiscovery` FQCN
rewriting mechanism. See [Getting Started](Home) for the full Maven setup.
