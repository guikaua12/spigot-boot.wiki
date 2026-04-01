# Core Sharp Edges and Tips

This page is a concentrated reference for the behavioral surprises and common mistakes in the core module. Read it
before writing a module, before adding a method handler, and before debugging a mysterious startup failure.

## MethodHandlerRegistry is static global state

`MethodHandlerRegistry` is a static field shared across every context and every plugin in the JVM. When a context
initializes, it clears and rebuilds the registry from the handlers discovered in that context's scan.

This means: in a multi-plugin environment where both plugins use Spigot Boot, the second plugin to initialize
will erase the method handlers registered by the first plugin. Any proxy created by the first plugin that later
tries to dispatch through `MethodHandlerRegistry` will find none of its expected handlers.

There is currently no workaround short of ensuring only one Spigot Boot context initializes at a time, or using
shading to give each plugin its own isolated static state. This is a known hazard.

## ConditionEvaluator.debugReport is also static global state

`ConditionEvaluator.debugReport` shares the same multi-plugin problem as `MethodHandlerRegistry`. Debug reports
from one plugin context can be clobbered or mixed with those from another. Do not rely on the debug report being
accurate in environments with multiple Spigot Boot plugins.

## @Bean method iteration order is not stable

`ConfigurationProcessor.collectBeanMethods(...)` collects methods into a plain `Set` via `Collectors.toSet()`.
The iteration order of that set is not defined and may change between JVM runs.

This matters for conditions: if a `@Bean` method uses `@ConditionalOnBean` or `@ConditionalOnMissingBean` and
depends on a sibling `@Bean` method in the same configuration class having been registered first, that dependency
is fragile. The sibling may not have been processed yet.

**Warning:** Do not use bean-aware conditions between `@Bean` methods in the same `@Configuration` class. Use
`@Primary`, qualifiers, or restructure into separate configuration classes with explicit ordering instead.

## @ConditionalOnBean and @ConditionalOnMissingBean are definition-order-dependent

Bean-aware conditions evaluate against the `BeanDefinitionRegistry` state at the exact moment the condition
runs. They only see definitions that have already been registered.

Discovery order for scanned components is not stable (scan results are collected into sets). A condition that
passes reliably in development may fail unpredictably in production if class loading order shifts.

*Note:* This applies to component-level conditions too, not just `@Bean` methods. If component A's registration
depends on component B being absent, and B happens to scan before A in one run, the condition may behave
differently in a subsequent run.

## Context.registerBean(...) is pre-instantiation only

`DefaultBeanRegistrar` rejects registration requests once the lifecycle has advanced to the `INSTANTIATE` phase.
Calling `context.registerBean(...)` after `SpigotBoot.initialize(...)` returns will throw.

The valid registration window is:

- Inside `Module.onInitialize(context)`, which runs during the `MODULES` phase (before `INSTANTIATE`).
- Inside a `BeanDefinitionsReadyListener`, which runs during `DEFINITIONS_READY` (before `INSTANTIATE`).

There is no post-startup dynamic registration API. If you need to introduce a bean at runtime, design your system
so the long-lived owner bean is registered at startup and manages its own dynamic state internally.

## Field and setter injection do not traverse inherited members

`DependencyManager` calls `getDeclaredFields()` and `getDeclaredMethods()` on the specific class passed to
`injectDependencies(...)`. Fields and setter methods declared in a superclass are not visited.

```java
public abstract class BaseService {
    @Inject
    protected Logger logger; // NOT injected automatically
}

@Component
public class ConcreteService extends BaseService {
    @Inject
    private MyRepository repo; // injected
}
```

In the example above, `logger` in `BaseService` will not be injected because `DependencyManager` only inspects
the fields of `ConcreteService` directly.

The workaround is to use constructor injection, which fully supports inheritance because constructor selection
happens on the concrete class and all parameters are resolved uniformly.

## Module classes must not carry @Component or any meta-stereotype

`ModuleRegistry` validates each module class during the `MODULES` phase and throws if the class is also annotated
with `@Component`, `@Service`, `@Configuration`, or any annotation meta-annotated with `@Component`. The module
class is registered as a bean separately through an explicit path.

```java
// This will throw at startup
@Component // Wrong
public class MyModule implements Module {
    @Override
    public void onInitialize(Context context) { }
}
```

```java
// Correct: no stereotype on the module class
public class MyModule implements Module {
    @Override
    public void onInitialize(Context context) { }
}
```

## Handler dispatch is first-match only with no ordering mechanism

When multiple `@MethodHandler` definitions could match the same method invocation, `ComponentProxy.invoke(...)`
returns the result from the first matching handler it finds. There is no chain, no ordering annotation, and no
explicit priority mechanism for handlers.

Discovery order for handler classes is scan-based, which is not stable. Overlapping handler metadata (same
`classAnnotatedWith` and `methodAnnotatedWith` combination on two different handlers) creates non-deterministic
behavior.

**Warning:** If you write a custom method handler, make your matching criteria as narrow as possible. Two
handlers that could both match the same method is a hazard.

## Final classes cannot be proxied without an interface

When the container determines that a bean needs a `ComponentProxy` (because a method handler applies to it), it
creates a Javassist-based proxy subclass. Final classes cannot be subclassed.

If the `BeanDefinition.requestedType` is an interface that the bean class implements, the proxy implements that
interface instead of subclassing the concrete class, and final classes are handled cleanly.

If no such interface is available and the class is final, container startup fails with an exception.

The fix is to extract an interface for your class and ensure beans are injected using that interface type.

## Self-invocation bypasses method-handler proxying

The method-handler proxy wraps the bean reference that other beans hold. When code inside the bean calls
`this.someMethod()`, it is calling the real object directly, not through the proxy. The handler is not invoked.

```java
@Service
public class UserService {

    @Service
    public CompletableFuture<User> findUser(UUID id) { ... }

    public void processAndFind(UUID id) {
        // This call is NOT intercepted. Runs on calling thread.
        this.findUser(id);
    }
}
```

To have a method invocation intercepted, it must come from outside the object through the injected bean reference.

## @Service async interception requires method-level @Service

Class-level `@Service` alone does not trigger async interception. The `ServiceMethodHandler` requires both the
class annotation and the method annotation. A class annotated only at the class level will not be intercepted, and
in practice it usually will not even be proxied because proxying also checks for at least one matching method.

See [Async Services Explained](AsyncServicesExplained) for the full explanation with examples.

## ShutdownExecutorServicesContextPreDestroyProcessor shuts down all ExecutorService beans

This built-in pre-destroy processor does not discriminate between the built-in `serviceAsyncExecutor` and any
`ExecutorService` beans you register yourself. On context destroy, all of them are shut down.

If you need an executor that persists beyond the plugin context, do not register it as a bean. Manage its
lifecycle outside the container.

## getBeansByType(type) returns instantiated beans only

`getBeansByType(type)` reads from `BeanInstanceRegistry`, not from `BeanDefinitionRegistry`. It returns beans
that have already been instantiated.

During or before the `INSTANTIATE` phase, most beans do not exist yet in the instance registry. Calling
`getBeansByType(...)` from a `BeanDefinitionsReadyListener` will likely return an empty collection for any
user-defined component.

After full startup (once `SpigotBoot.initialize(...)` returns), nearly all scanned components are instantiated,
so `getBeansByType(...)` behaves as expected at that point.

## @OnReload argument resolution happens at reload time

When `Context.reload()` is called, reload callbacks invoke their `@OnReload` methods by resolving arguments
from the current `DependencyManager`. If a type referenced as a parameter has no registered bean at that
moment, the invocation throws.

This is easy to miss if you deregister or replace a bean definition between startup and reload. Ensure every
type referenced in your `@OnReload` methods remains registered for the lifetime of the context.

## ListenerRegister annotation is unused

The `@ListenerRegister` annotation is declared in core but no runtime code checks for it. Do not annotate
components with it expecting any behavior. It has no effect.

## DependencyInjectType enum is unused

The `DependencyInjectType` enum is declared in core but no runtime code in this repository references it for
any dispatch or behavioral difference. Do not branch logic on it expecting container support.

## Multi-constructor classes require exactly one @Inject constructor

`DependencyManager.findInjectConstructor(...)` throws `MultipleConstructorException` if a class declares more
than one constructor and none of them carries `@Inject`. It also throws if more than one constructor carries
`@Inject`.

The rule is: one constructor must be unambiguously selected. For classes with multiple constructors, annotate
exactly one with `@Inject`.

```java
@Component
public class MyService {

    private final Dep dep;

    @Inject
    public MyService(Dep dep) {
        this.dep = dep;
    }

    public MyService() {
        // This second constructor makes @Inject mandatory on the first
        this.dep = null;
    }
}
```

If Lombok's `@RequiredArgsConstructor` generates the only constructor, no `@Inject` annotation is needed because
the single-constructor rule applies.
