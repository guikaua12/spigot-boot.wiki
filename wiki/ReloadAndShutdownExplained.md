# Reload and Shutdown Explained

Plugins reload configuration without a server restart. Orderly shutdown prevents resource leaks: database connections
left open, thread pools that never terminate, and Bukkit listeners that outlive your plugin. Spigot Boot gives you
first-class hooks for both concerns.

## A component that reacts to reload and a module that owns cleanup

```java
@Component
public class AnnouncementService {

    private AnnouncementConfig config;

    public AnnouncementService(AnnouncementConfig config) {
        this.config = config;
    }

    @OnReload
    public void onReload(AnnouncementConfig freshConfig) {
        this.config = freshConfig;
    }

    public void broadcast(Player player) {
        player.sendMessage(config.getWelcomeMessage());
    }
}
```

```java
public class ConnectionPoolModule implements Module {

    @Override
    public void onInitialize(Context context) throws Exception {
        HikariDataSource pool = buildPool();
        context.registerBean(pool);

        context.registerShutdownHook(() -> {
            pool.close();
        });
    }
}
```

When the server operator runs `/plugin reload`, your plugin calls `SpigotBoot.getContext(bootPlugin).reload()`. The
`AnnouncementService` resolves whatever `AnnouncementConfig` bean is currently registered when the `@OnReload` method runs. When the server
stops, `pool.close()` is called before anything else tears down.

## @OnReload

`@OnReload` is a method-level annotation. Place it on any method of a scanned component or a bean registered through
`context.registerBean(...)`, and Spigot Boot attaches a reload callback automatically.

```java
@OnReload
public void refresh(MyConfig config, Logger logger) {
    logger.info("Refreshing with new config: " + config);
    this.config = config;
}
```

Method parameters are resolved from the current `DependencyManager` at reload time, using the same injection
rules as constructor or field injection. Any registered bean type is valid as a parameter.

**Warning:** If a parameter type has no registered bean when reload is triggered, the invocation throws. Make sure
every type you reference in an `@OnReload` method stays registered for the lifetime of the context.

The callback is created by `BeanUtils.createDependencyReloadCallback(clazz)`, which finds all declared methods
annotated `@OnReload` on that class and wires them up. It is attached automatically for:

- Every scanned component discovered during the `SCAN` phase.
- Every bean registered through `context.registerBean(...)` inside a module during the `MODULES` phase.

You do not wire anything manually.

## Context.reload()

```java
context.reload();
```

This delegates to `DependencyManager.reloadDependencies()`, which walks every instantiated bean that has a reload
callback and invokes it. The sequence is:

- No beans are recreated.
- No conditions are re-evaluated.
- No registry rebuild happens.
- No new beans are discovered or removed.

Reload is purely a notification mechanism: beans that care about changes declare `@OnReload` methods and pull fresh
state from the DI container when asked.

*Note:* Configuration beans (`@Configuration` / `@Bean`) are instantiated once. If you want a reload to reflect
new values from a config file, your config-loading logic must run inside the `@OnReload` method, not in the
constructor or `@Bean` factory.

## Shutdown hooks

```java
context.registerShutdownHook(() -> {
    myCache.flush();
});
```

Shutdown hooks are `Runnable` instances registered per context. They run in the order they were registered, and they
execute before any `ContextPreDestroyProcessor` beans run. Register them from modules or from any code that has a
reference to the context.

To cancel a hook that is no longer needed:

```java
Runnable hook = () -> myCache.flush();
context.registerShutdownHook(hook);
// ...later...
context.unregisterShutdownHook(hook);
```

The canonical place to register hooks is inside `Module.onInitialize(context)`, right after allocating the resource
the hook will release. That keeps allocation and cleanup in the same place.

## ContextPreDestroyProcessor

`ContextPreDestroyProcessor` is an interface for cleanup logic that must run after all shutdown hooks have completed.

```java
@Component
public class MetricsFlushProcessor implements ContextPreDestroyProcessor {

    private final MetricsRegistry metrics;

    public MetricsFlushProcessor(MetricsRegistry metrics) {
        this.metrics = metrics;
    }

    @Override
    public void onPreDestroy(Context context) {
        metrics.flush();
    }
}
```

Any instantiated bean that implements `ContextPreDestroyProcessor` is discovered and invoked automatically during
`context.destroy()`. The destroy sequence is:

1. All registered shutdown hooks run.
2. All `ContextPreDestroyProcessor` beans run.
3. Dependency manager registries are cleared.
4. Context state is set to not-initialized.

Use shutdown hooks for resource cleanup that belongs to the owner of that resource. Use `ContextPreDestroyProcessor`
when the cleanup depends on other beans still being alive (since they are not yet torn down when processors run).

## ShutdownExecutorServicesContextPreDestroyProcessor

Spigot Boot ships a built-in `ContextPreDestroyProcessor` that shuts down every `ExecutorService` bean in the
context. It is auto-discovered and always active.

**Warning:** This processor is not scoped to any specific executor. It calls `shutdown()` on every
`ExecutorService` bean registered in the context, waits up to three seconds, and then falls back to `shutdownNow()` if needed. If you register a custom `ExecutorService`
bean for something unrelated to the async service system, it will be terminated on context destroy. That is usually
the right behavior, but do not register executor services you intend to outlive the plugin context.

## Full teardown in onDisable()

```java
@Override
public void onDisable() {
    SpigotBoot.onDisable(bootPlugin);
}
```

`SpigotBoot.onDisable(bootPlugin)` retrieves the context and calls `context.destroy()`, which drives the entire
sequence: shutdown hooks, pre-destroy processors, registry clear. You do not need to manage the order yourself.

## Extension points during startup

Before beans exist, the `BeanDefinitionsReadyListener` lets you register additional bean definitions after scanning
is complete but before instantiation starts. After all beans are instantiated, the `ContextReadyListener` gives
you access to live instances for final integration setup.

These listeners integrate naturally with reload and shutdown planning: a `ContextReadyListener` that registers
a shutdown hook is a common pattern for platform integrations. See
[Lifecycle Explained](LifecycleExplained) for the full phase-by-phase breakdown.
