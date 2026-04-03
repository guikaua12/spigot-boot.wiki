# Reload and Shutdown Explained

Plugins often need two different behaviors: a low-level manual reload signal, and orderly shutdown that prevents
resource leaks. Spigot Boot keeps `Context.reload()` as a manual API, but annotation-based lifecycle is now expressed
through `@OnEnable` and `@OnDisable`.

## A component with startup and shutdown callbacks, and a module that owns cleanup

```java
@Component
public class AnnouncementService {

    private AnnouncementConfig config;

    public AnnouncementService(AnnouncementConfig config) {
        this.config = config;
    }

    @OnEnable
    public void onEnable(AnnouncementConfig freshConfig) {
        this.config = freshConfig;
    }

    @OnDisable
    public void onDisable() {
        // optional cleanup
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

On startup, `AnnouncementService` receives its `@OnEnable` callback after beans are instantiated and before
`ContextReadyListener` runs. When the server stops, `@OnDisable` runs before shutdown hooks, and `pool.close()` is
called before anything else tears down the registry.

## @OnEnable and @OnDisable

`@OnEnable` and `@OnDisable` are method-level lifecycle annotations. They are discovered by walking instantiated
bean instances and inspecting `ProxyUtils.getRealClass(instance).getDeclaredMethods()`.

```java
@OnEnable
public void refresh(MyConfig config, Logger logger) {
    logger.info("Initializing with config: " + config);
    this.config = config;
}
```

Method parameters are resolved from the current `DependencyManager` at lifecycle invocation time, using the same injection
rules as constructor or field injection. Any registered bean type is valid as a parameter.

Lifecycle callbacks apply uniformly to scanned components, configuration class proxies, `@Bean` products, beans
registered through `context.registerBean(...)`, module-registered beans, placeholder-discovered beans, and native
plugin beans that are already instantiated.

Ordering is:

- `Ordered#getOrder()` when implemented by the bean instance
- otherwise class-level `@Order`
- otherwise `0`
- then bean identifier to break ties deterministically

`@OnEnable` failure is fail-fast and aborts initialization. `@OnDisable` failure is logged and remaining disable
callbacks, shutdown hooks, and pre-destroy processors still run.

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

Reload is now a low-level/manual notification mechanism. No annotation maps to `Context.reload()` automatically.
If you want reload behavior, you must register reload callbacks manually.

## Shutdown hooks

```java
context.registerShutdownHook(() -> {
    myCache.flush();
});
```

Shutdown hooks are `Runnable` instances registered per context. They run in the order they were registered, after
`@OnDisable` callbacks and before any `ContextPreDestroyProcessor` beans run. Register them from modules or from any
code that has a reference to the context.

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

1. All instantiated `@OnDisable` callbacks run.
2. All registered shutdown hooks run.
3. All `ContextPreDestroyProcessor` beans run.
4. Dependency manager registries are cleared.
5. Context state is set to not-initialized.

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
sequence: `@OnDisable`, shutdown hooks, pre-destroy processors, registry clear. You do not need to manage the order
yourself.

## Extension points during startup

Before beans exist, the `BeanDefinitionsReadyListener` lets you register additional bean definitions after scanning
is complete but before instantiation starts. After all beans are instantiated and `@OnEnable` has run, the
`ContextReadyListener` gives you access to live instances for final integration setup.

These listeners integrate naturally with reload and shutdown planning: a `ContextReadyListener` that registers
a shutdown hook is a common pattern for platform integrations. See
[Lifecycle Explained](LifecycleExplained) for the full phase-by-phase breakdown.
