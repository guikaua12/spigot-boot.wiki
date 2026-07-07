# Lifecycle Explained

Understanding how the context initializes means you always know exactly where to put your code. Hook in too early and the beans you need do not exist yet. Hook in too late and you have already missed your window to register definitions. This page walks every phase from container boot to the running state, and maps each one to the correct extension point.

## A ContextReadyListener running post-startup logic

The most common integration point is `ContextReadyListener`. It fires after every bean has been instantiated and field/setter-injected, which is the earliest safe moment to touch live bean instances.

```java
@Component
public class MyStartupTask implements ContextReadyListener {

    private final MyService myService;

    public MyStartupTask(MyService myService) {
        this.myService = myService;
    }

    @Override
    public void onContextReady(Context context) {
        myService.warmUpCache();
    }
}
```

Mark the class with `@Component`, declare your dependencies in the constructor, and implement `onContextReady`. The container resolves the constructor, instantiates the bean, and calls the listener callback in sorted order once startup finishes.

## The 7 phases

The container runs exactly these phases in order every time `initialize()` is called on a fresh or destroyed context.

### 1. REGISTER_CORE

The container registers its own core infrastructure into the `DependencyManager` before anything else runs:

- the plugin `Logger` (registered both as a raw instance and explicitly under `Logger.class`)
- the `BootPlugin` instance
- the `Context` instance
- the `DependencyManager` itself
- the `CustomInjectorRegistry` sourced from the dependency manager

Nothing from your plugin code runs here. This phase exists only to bootstrap the minimum set of types needed by the phases that follow.

### 2. SCAN

The container determines which packages to scan, then runs three processors across all of them.

**Package set construction:**

The scan always includes `tech.guilhermekaua.spigotboot.core`. It also adds the package of the plugin main class and the package of every loaded module. After assembling the raw list, the container runs package root minimization (see below) to remove redundant nested entries.

**What runs in each scanned package:**

- `ComponentRegistry.registerComponents(...)` discovers all `@Component`-annotated classes and registers them as bean definitions.
- `ConfigurationProcessor.processFromPackage(...)` discovers `@Configuration` classes, evaluates class-level conditions, builds Javassist subclass proxies for singleton semantics, and registers `@Bean` methods as lazy resolver-backed definitions.
- `MethodHandlerProcessor.processFromPackage(...)` discovers `@RegisterMethodHandler` classes and registers their `@MethodHandler` methods into `MethodHandlerRegistry`.

**Important:** `MethodHandlerRegistry` is static global state. The container calls `MethodHandlerRegistry.clear()` at the very start of the SCAN phase. If you have multiple plugin contexts, initializing a second one clears the handler registry that the first context's proxies still consult at invocation time. This is documented in detail in [Method Handlers Explained](MethodHandlersExplained).

### 3. MODULES

The container resolves the `ModuleRegistry` bean, then initializes each loaded module in sorted order. For each module:

1. A condition context is built from the current bean definitions and bean instances.
2. If any condition on the module class fails, the module is skipped entirely.
3. The container asserts that the module class does not carry stereotype annotations (`@Component`, `@Service`, `@Configuration`, or any custom stereotype). If it does, `ModuleRegistry` throws at startup.
4. The module class is registered as a bean and resolved from the context.
5. `module.onInitialize(context)` is called.

Modules may call `context.registerBean(...)` during this phase because the lifecycle has not yet reached INSTANTIATE. See [Modules Explained](ModulesExplained) for full module authoring details.

### 4. DEFINITIONS_READY

After scanning and module initialization have both finished, the container looks for any beans implementing `BeanDefinitionsReadyListener`. It instantiates them if necessary, sorts them by `Ordered.getOrder()`, and calls `onBeanDefinitionsReady(context, definitionRegistry, beanRegistrar)` on each.

This is the last phase where you can still register new bean definitions. The `BeanRegistrar` argument is the correct tool for this: prefer it over mutating `BeanDefinitionRegistry` directly.

**What you can do here:**

- Inspect the full definition set to make decisions about what else to register.
- Call `beanRegistrar.registerDefinition(clazz, qualifier, primary)` to add a class-based definition, or `beanRegistrar.registerInstance(instance, qualifier, primary)` to register a ready instance.
- Read from `BeanInstanceRegistry` only for beans that were explicitly pre-instantiated; most beans have not been created yet.

**What you cannot do here:**

- Rely on most beans being instantiated. INSTANTIATE has not run.
- Call `context.registerBean(...)` on a context that is still in this phase (it still works, but only because the registrar accepts it before INSTANTIATE; make your calls through the provided `BeanRegistrar` argument for clarity).

The built-in `CustomInjectorRegistryFactory` runs as a `BeanDefinitionsReadyListener`. It collects all `CustomInjectorRegistryCustomizer` beans, sorts them, and applies them to the registry before normal injection starts. This is why custom injectors are available during the INSTANTIATE phase.

### 5. INSTANTIATE

`ComponentRegistry.resolveAllComponents(...)` walks every bean definition and resolves it. This is eager instantiation: after this phase completes, virtually every definition has a corresponding live instance in `BeanInstanceRegistry`.

After all component definitions are resolved, the container field/setter-injects the native plugin instance. The class used for injection is `ProxyUtils.getRealClass(nativePlugin)`, not the raw Bukkit class.

**The critical registerBean caveat:** `DefaultBeanRegistrar` refuses registration once the lifecycle reaches INSTANTIATE. Any call to `context.registerBean(...)` that arrives at or after this phase throws. This means that `context.registerBean(...)` is a pre-instantiation API only, not a way to dynamically add beans to a running context.

### 6. READY

The container finds all beans implementing `ContextReadyListener`, sorts them by `Ordered.getOrder()`, and calls `onContextReady(context)` on each.

This is where the canonical Spigot integration runs. `BukkitListenerAutoRegistrar` (from `platform-spigot/core-spigot`) finds all beans that implement Bukkit's `Listener` interface and registers them with the Bukkit plugin manager. It also registers a shutdown hook at this point to unregister those listeners during teardown.

At this phase:

- All beans are instantiated and fully injected.
- The native plugin instance has been field/setter-injected.
- You can safely call any method on any bean you receive through injection.

### 7. RUNNING

The context is fully live. `SpigotBoot.initialize(...)` returns to the caller. `context.isInitialized()` returns `true`.

## Package root minimization

Before scanning begins, the container deduplicates the package list with a minimization algorithm. The goal is to avoid scanning any package that is already covered by one of its ancestors.

Given this raw set:

```
com.example.plugin
com.example.plugin.listeners
com.example.plugin.service
com.example.plugin.module
```

The algorithm produces:

```
com.example.plugin
```

Because every other entry in the list starts with `com.example.plugin.`, they are all already covered. Scanning `com.example.plugin` recursively will find the classes in the nested packages.

This matters when your modules and your main plugin share the same root package. Adding modules does not cause redundant re-scanning as long as their packages are nested under one you already scan.

## BeanDefinitionsReadyListener

Use this when you need to react to the full definition set but must still be able to register new definitions.

```java
@Component
public class MyDefinitionAuditor implements BeanDefinitionsReadyListener {

    @Override
    public void onBeanDefinitionsReady(
            Context context,
            BeanDefinitionRegistry definitionRegistry,
            BeanRegistrar beanRegistrar) {

        boolean hasOverride = definitionRegistry
                .getDefinitions(MyPort.class)
                .stream()
                .anyMatch(BeanDefinition::isPrimary);

        if (!hasOverride) {
            beanRegistrar.registerDefinition(MyDefaultImpl.class, null, false);
        }
    }
}
```

The `BeanRegistrar` argument is what you use to add definitions. Calling `context.registerBean(...)` from inside this callback works as a side effect of timing, but using the explicit `BeanRegistrar` argument is the cleaner and more intention-revealing pattern.

Ordering: multiple `BeanDefinitionsReadyListener` beans are sorted by `Ordered.getOrder()`. Lower values run first.

## ContextReadyListener

Use this when you need live bean instances. Every bean in the context is available by the time this runs.

```java
@Component
public class RouteRegistrar implements ContextReadyListener, Ordered {

    private final List<CommandHandler> handlers;

    public RouteRegistrar(List<CommandHandler> handlers) {
        this.handlers = handlers;
    }

    @Override
    public void onContextReady(Context context) {
        handlers.forEach(CommandHandler::register);
    }

    @Override
    public int getOrder() {
        return 100;
    }
}
```

Implementing `Ordered` controls the call sequence when multiple listeners exist. The canonical built-in example is `BukkitListenerAutoRegistrar` in `platform-spigot/core-spigot`, which collects every Bukkit `Listener` bean and registers it with the plugin manager in one batch.

## ContextPreDestroyProcessor

Any instantiated bean implementing `ContextPreDestroyProcessor` is called during `context.destroy()`, after shutdown hooks have already run.

```java
@Component
public class ConnectionCloser implements ContextPreDestroyProcessor {

    private final DatabasePool pool;

    public ConnectionCloser(DatabasePool pool) {
        this.pool = pool;
    }

    @Override
    public void onPreDestroy(Context context) {
        pool.closeAll();
    }
}
```

The built-in `ShutdownExecutorServicesContextPreDestroyProcessor` is a `ContextPreDestroyProcessor` that shuts down every `ExecutorService` bean registered in the context. **Warning:** this means every `ExecutorService` bean, not only the one used by `AsyncMethodHandler`. If you register multiple executor services, they will all be shut down on context destroy.

## The destroy sequence

When `context.destroy()` is called (typically from `SpigotBoot.onDisable(plugin)`), the container runs these steps in order:

1. Invoke every bean's `@OnDisable` lifecycle callback (via `BeanLifecycleInvoker.invokeOnDisable`).
2. Execute every registered shutdown hook (registered via `context.registerShutdownHook(...)`), then clear the hook list. Both happen inside the same `callShutdownHooks` step.
3. Find all instantiated `ContextPreDestroyProcessor` beans and invoke them.
4. Clear the `DependencyManager` registries.
5. Set `initialized = false`.

*Note:* `ContextLifecycle.destroy(...)` drives the destroy phase states defined in `ContextPhase`. It sets `currentPhase` to `DESTROY` before running the disable callbacks and shutdown hooks, to `PRE_DESTROY_PROCESSORS` before invoking the pre-destroy processors, and to `CLEARED` after clearing the `DependencyManager`. `PluginContext.destroy()` simply delegates to `lifecycle.destroy(...)` with three callbacks, so the phase transitions are driven by `ContextLifecycle`, not by procedural code in `PluginContext`.

## ContextManager and context identity

`ContextManager` stores contexts in a `ConcurrentHashMap<BootPlugin, Context>`. It does not remove entries when a context is destroyed. When `SpigotBoot.initialize(plugin)` is called a second time for the same plugin (for example, after a reload), the same context object is reused if it was previously destroyed, and `initialize()` runs through all phases again on that object.

`SpigotBoot.getContext(plugin)` reads from this map and returns the stored context regardless of whether it is currently initialized or destroyed.

## Context.registerBean is pre-instantiation only

This bears repeating because it is a frequent source of confusion.

```java
// This is safe: called during MODULES phase, before INSTANTIATE
public class MyModule implements Module {
    @Override
    public void onInitialize(Context context) throws Exception {
        MyService svc = new MyService(createConnection());
        context.registerBean(svc); // works fine
    }
}
```

```java
// This will throw: called after SpigotBoot.initialize() has returned
SpigotBoot.initialize(bootPlugin);
Context ctx = SpigotBoot.getContext(bootPlugin);
ctx.registerBean(new LateService()); // throws: lifecycle is past INSTANTIATE
```

If you need a bean that depends on runtime state not available at startup, register it during MODULES or DEFINITIONS_READY, or use a `ContextReadyListener` that retrieves what it needs through normal injection rather than trying to register new beans post-startup.
