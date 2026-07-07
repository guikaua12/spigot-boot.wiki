# Modules Explained

Modules are the initialization hook for features that need to wire themselves into the container before it finishes starting up. They run after component scanning but before instantiation, which is the exact window where you can still register beans, create infrastructure resources, and influence what the container will resolve for the rest of the application.

## A complete module class

```java
@Order(-500)
public class DatabaseModule implements Module {

    @Inject
    private ComponentRegistry componentRegistry;

    @Inject
    private DependencyManager dependencyManager;

    @Override
    public void onInitialize(Context context) throws Exception {
        // obtain the bean-definition registry from the injected DependencyManager
        BeanDefinitionRegistry definitionRegistry = dependencyManager.getBeanDefinitionRegistry();

        DataSource dataSource = buildDataSource(context.getPlugin());
        context.registerBean(dataSource);

        context.registerShutdownHook(() -> {
            ((HikariDataSource) dataSource).close();
        });
    }

    private DataSource buildDataSource(BootPlugin plugin) {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:h2:./" + plugin.getName() + "/db");
        return new HikariDataSource(config);
    }
}
```

This class uses `@Order` to declare its position in the load sequence, injects `ComponentRegistry` and the `DependencyManager` via field injection, creates a `DataSource` that is not a scanned component, registers it so the rest of the application can inject it, and hooks shutdown to close the pool cleanly. Note that `BeanDefinitionRegistry` is not itself a resolvable bean (the container never registers it), so you cannot field-inject it directly. Reach it through the injected `DependencyManager` via `dependencyManager.getBeanDefinitionRegistry()`, as shown above.

## The Module interface

```java
public interface Module {
    void onInitialize(Context context) throws Exception;
}
```

That is the entire contract. One method, one argument, exceptions allowed. The context passed in is the live `PluginContext` for the current plugin, and it is in the MODULES lifecycle phase when your method is called.

## Classpath discovery via marker files

The preferred way to ship a module is as a classpath marker file. Create an empty file at:

```
META-INF/spigot-boot/modules/<fully.qualified.ClassName>
```

The filename is the fully qualified class name of your module. The file content is empty; only its existence matters. When auto-discovery is enabled, `ModuleDiscovery` scans all classpath resources under `META-INF/spigot-boot/modules/` and collects the filenames as FQCNs to load.

On Spigot, this only works if the module artifact is actually inside your plugin jar at runtime. In practice, that means the module must be shaded into the plugin jar so its classes and its `META-INF/spigot-boot/modules/...` marker file are visible to the plugin classloader. Declaring the module as a normal Maven dependency is not enough for auto-discovery by itself.

Examples from the repository:

- `META-INF/spigot-boot/modules/tech.guilhermekaua.spigotboot.data.ormLite.DataOrmLiteModule`
- `META-INF/spigot-boot/modules/tech.guilhermekaua.spigotboot.core.spigot.SpigotCoreModule`
- `META-INF/spigot-boot/modules/tech.guilhermekaua.spigotboot.placeholder.PlaceholderModule`

Each of these ships with its respective artifact. When the artifact is on the classpath, the module is discovered automatically.

## Auto-discovery vs. explicit builder registration

**Auto-discovery:**

```java
SpigotBoot.initialize(bootPlugin);
```

Calling `SpigotBoot.initialize(BootPlugin)` with no module list enables auto-discovery. The builder calls `autoDiscover()` internally, and `ModuleDiscovery` picks up every marker file on the classpath.

For a typical plugin, "on the classpath" effectively means "packaged into the plugin jar". If you expect a module from another artifact to be auto-discovered, shade that artifact into the final plugin jar. Otherwise the marker file is not present at runtime, and nothing is discovered.

You can also reach this through the builder:

```java
SpigotBoot.builder(bootPlugin)
    .autoDiscover()
    .initialize();
```

**Explicit registration:**

```java
SpigotBoot.builder(bootPlugin)
    .module(DatabaseModule.class)
    .module(CacheModule.class)
    .initialize();
```

Explicit entries are loaded in the order you declare them (subject to ordering rules below). No marker file is needed when you register explicitly.

**Mixing both:**

```java
SpigotBoot.builder(bootPlugin)
    .autoDiscover()
    .module(MyOverrideModule.class, -200)
    .initialize();
```

When you combine auto-discovery with explicit entries, the container merges them. An explicit entry for a class that was also discovered via the classpath takes precedence, meaning the explicit registration's order value wins and no duplicate module is added. Exclusions are applied after merging.

## Load order

Three mechanisms control module load order, applied from highest to lowest precedence:

- Explicit order via `SpigotBootBuilder.module(Class, int)`: this integer overrides everything else for that module.
- `@Order` on the module class: used when no explicit order is set.
- Default order `0`: applied when neither of the above is present.

Modules with the same effective order value are not guaranteed any particular relative sequence.

```java
@Order(100)
public class LowPriorityModule implements Module { ... }

@Order(-100)
public class HighPriorityModule implements Module { ... }
```

Lower `@Order` values run first. `SpigotCoreModule` uses `@Order(-1000)` to guarantee it runs before any other module.

Override a discovered module's order from the builder without modifying the module class:

```java
SpigotBoot.builder(bootPlugin)
    .autoDiscover()
    .module(SomeLibraryModule.class, -900)
    .initialize();
```

## The stereotype-on-module-class prohibition

**Warning:** A module class must not be annotated with `@Component`, `@Service`, or any custom annotation that is meta-annotated with `@Component`. If it is, `ModuleRegistry` throws at startup when it detects the stereotype. The check works by matching the module class against the set of discovered component annotations (`@Component` plus every annotation that is itself meta-annotated with `@Component`, such as `@Service`). `@Configuration` is not meta-annotated with `@Component` (it carries only the discovery-category marker), so it is not part of that set and does not trigger the throw. Still avoid it: a module class is not a configuration class, and mixing the two roles makes no sense.

This is not a style preference. The module system and the component system use different registration paths. A class that participates in both would get registered twice in incompatible ways.

```java
// Wrong: will throw at startup
@Component
@Order(-500)
public class BrokenModule implements Module { ... }

// Correct
@Order(-500)
public class WorkingModule implements Module { ... }
```

The module class itself is registered as a bean by the container during the MODULES phase (so that dependency injection works on it), but that registration is handled internally. You must not trigger the component scanning path in addition to it.

## What modules can do

**Dependency injection:** Modules support constructor injection, field injection, and setter injection. Use whichever style fits your module's needs. Field injection is common in modules that need internal registries.

```java
public class MyModule implements Module {

    @Inject
    private DependencyManager dependencyManager;

    @Override
    public void onInitialize(Context context) throws Exception {
        // dependencyManager is injected before onInitialize is called
    }
}
```

**Pre-instantiation bean registration:** You can call `context.registerBean(instance)` during `onInitialize`. The lifecycle is still in the MODULES phase, before INSTANTIATE, so the registrar accepts the call.

```java
@Override
public void onInitialize(Context context) throws Exception {
    RedisClient client = RedisClient.create(redisUri());
    context.registerBean(client);
}
```

After this, `RedisClient` is available for constructor injection in any component or configuration class.

**Shutdown hooks:** Modules often create resources that need cleanup. Register a shutdown hook instead of implementing `ContextPreDestroyProcessor` when the cleanup logic belongs naturally to the module that created the resource.

```java
context.registerShutdownHook(() -> client.shutdown());
```

Shutdown hooks run before pre-destroy processors during `context.destroy()`.

## Conditions on modules

Conditions evaluate before the module's `onInitialize` method is called. A module that fails its conditions is skipped entirely: it is not instantiated and its code never runs.

**Skip a module when a class is absent:**

```java
@ConditionalOnClass("me.clip.placeholderapi.expansion.PlaceholderExpansion")
@Order(500)
public class PlaceholderIntegrationModule implements Module { ... }
```

**Skip a module when a bean already provides the same capability:**

```java
@ConditionalOnMissingBean(CacheProvider.class)
public class DefaultCacheModule implements Module { ... }
```

See [Conditions Explained](ConditionsExplained) for full condition semantics.

## Relocation and shading support

When you shade `core` into your plugin jar and relocate its base package, the FQCNs stored in your own marker files stay the same, but the FQCNs recorded in shaded library marker files get rewritten by the shading tool. `ModuleDiscovery` handles this automatically.

At runtime, `ModuleDiscovery` reads the original base package from `META-INF/spigot-boot/discovery.properties` (`original-base-package=tech.guilhermekaua.spigotboot`) and compares it to the runtime base package inferred from the `ModuleDiscovery` class location. If they differ (because shading renamed the package), discovered FQCNs are rewritten to use the new base package before the container attempts to load them.

This means shaded modules resolve correctly without any additional configuration.

## Real examples in the repository

### SpigotCoreModule

Located in `platform-spigot/core-spigot`. Annotated `@Order(-1000)` to run before all other modules. Its job is to register Bukkit-specific types into the container:

- The raw `Plugin` interface
- `JavaPlugin`
- The real main plugin class (resolved via `ProxyUtils.getRealClass(nativePlugin)`)

Without this module, components that inject `JavaPlugin` directly would fail to resolve.

### PlaceholderModule

Located in `platform-spigot/placeholder`. Demonstrates two patterns:

- `@ConditionalOnClass("me.clip.placeholderapi.expansion.PlaceholderExpansion")`: the entire module is skipped if PlaceholderAPI is not on the classpath, so including this module as a dependency does not break servers without PlaceholderAPI.
- An additional runtime check via the Bukkit plugin manager before registering the expansion, because the class being present does not guarantee the plugin is enabled.
- A shutdown hook that unregisters the placeholder expansion when the context is destroyed.

### DataOrmLiteModule

Located in `modules/data-orm-lite`. Demonstrates field injection and runtime bean registration together. It injects internal registries via `@Inject` fields, creates a connection source using plugin configuration at initialization time, and registers it via `context.registerBean(connectionSource)`. The rest of the application then injects `ConnectionSource` through normal constructor or field injection.
