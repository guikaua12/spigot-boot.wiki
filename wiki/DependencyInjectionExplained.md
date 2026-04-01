# Dependency Injection Explained

Here is a service class that demonstrates constructor injection with a qualifier, a `@Inject`-annotated field, and a collection injection all at once.

```java
@Service
public class ReportService {

    private final ReportFormatter formatter;
    private final DataSource dataSource;

    @Inject
    private AuditLogger auditLogger;

    private List<ReportPlugin> plugins;

    @Inject
    public ReportService(
            ReportFormatter formatter,
            @Qualifier("readOnly") DataSource dataSource,
            List<ReportPlugin> plugins) {
        this.formatter = formatter;
        this.dataSource = dataSource;
        this.plugins = plugins;
    }

    public void run(UUID requestId) {
        plugins.forEach(p -> p.beforeReport(requestId));
        auditLogger.log("Report started: " + requestId);
    }
}
```

`ReportFormatter` is resolved by type. `DataSource` is resolved by the qualifier `"readOnly"`. `List<ReportPlugin>` collects every registered `ReportPlugin` bean. `AuditLogger` is injected into the field after construction.

## Why DI is the foundation

The problem with `new` is that the caller owns the dependency's lifetime and must supply all transitive dependencies. In a plugin, that means `onEnable()` becomes a construction script. When you add a new dependency to any class, you update every place that constructs it.

DI inverts this. Classes declare their dependencies as constructor parameters or annotated fields. The container builds the graph, resolves the construction order, and ensures each bean is created once. You add a dependency to one class and nothing else changes.

## Constructor selection rules

The container must pick exactly one constructor to use. The rules are applied in this order:

- if any constructor is annotated `@Inject`, that constructor is used
- if more than one constructor has `@Inject`, `MultipleConstructorException` is thrown at startup
- if no constructor has `@Inject` and there is exactly one declared constructor, that constructor is used
- if no constructor has `@Inject` and there are multiple constructors, `MultipleConstructorException` is thrown

```java
// single constructor: used automatically, no @Inject needed
@Service
public class SimpleService {
    private final Dependency dep;

    public SimpleService(Dependency dep) {
        this.dep = dep;
    }
}
```

```java
// multiple constructors: @Inject required on exactly one
@Service
public class FlexibleService {
    private final Dependency dep;

    @Inject
    public FlexibleService(Dependency dep) {
        this.dep = dep;
    }

    public FlexibleService() {
        this(null);
    }
}
```

Lombok `@RequiredArgsConstructor` generates a single constructor for `final` fields, which satisfies the single-constructor rule cleanly.

## Field injection

Annotate any field with `@Inject` and the container will set it after the object is constructed.

```java
@Component
public class StatusChecker {

    @Inject
    private ServerStatusProvider statusProvider;
}
```

**Important:** field injection uses `getDeclaredFields()` on the exact class being injected. Inherited fields from superclasses are not traversed. If `StatusChecker` extends `BaseChecker` and `BaseChecker` has an `@Inject` field, that field will not be injected.

If you rely on inheritance, prefer constructor injection so that the parent constructor receives its dependencies explicitly.

## Setter injection

Setters annotated with `@Inject` are called after construction and before field injection.

```java
@Component
public class CacheManager {

    private MetricsCollector metrics;

    @Inject
    public void setMetrics(MetricsCollector metrics) {
        this.metrics = metrics;
    }
}
```

The same inherited-member caveat applies. `getDeclaredMethods()` is used, not `getMethods()`. Setter injection runs before field injection.

## @Qualifier: requesting a specific bean by name

When multiple beans of the same type exist, use `@Qualifier` to pick one explicitly.

```java
@Component
@RequiredArgsConstructor
public class BackupTask {

    private final @Qualifier("readOnly") DataSource readSource;
    private final @Qualifier("primary") DataSource writeSource;
}
```

On `@Bean` methods in `@Configuration` classes, the qualifier is the method name unless you set `@Qualifier` explicitly. On class-based beans, the qualifier is the decapitalized simple class name. See [Components Explained](ComponentsExplained) for the full qualifier rules.

## @Primary: the default candidate

When a type has multiple definitions and an injection point does not specify a qualifier, the container requires exactly one `@Primary` definition to exist. If none are `@Primary` the container throws. If multiple are `@Primary` the container also throws.

```java
@Bean
@Primary
public MessageSender consoleSender() { ... }

@Bean
@Qualifier("discord")
public MessageSender discordSender() { ... }
```

An unqualified `MessageSender` injection point gets `consoleSender`. A `@Qualifier("discord")` injection point gets `discordSender`.

## Primary resolution in detail

Resolution of a single bean by type follows this logic:

- if exactly one definition matches the type, use it regardless of `@Primary`
- if multiple definitions match and exactly one is `@Primary`, use the primary one
- if multiple definitions match and zero are `@Primary`, throw with a list of the matching definitions
- if multiple definitions match and more than one are `@Primary`, throw

## Collection injection

Inject `List<T>`, `Set<T>`, or `Collection<T>` to receive all registered beans of type `T`.

```java
@Service
@RequiredArgsConstructor
public class EventDispatcher {

    private final List<EventHandler> handlers;

    public void dispatch(GameEvent event) {
        handlers.forEach(h -> h.handle(event));
    }
}
```

Collection injection rules:

- qualifiers are ignored; all beans assignable to `T` are included
- if no beans of `T` exist, an empty collection is injected (no error)
- `List<T>` and `Collection<T>` preserve definition registration order
- `Set<T>` uses `HashSet`, which has no guaranteed order

**Important:** for auto-scanned components, the registration order within a scan pass can be unstable because discovery uses sets internally. Do not write order-sensitive logic that relies on the natural scan order of `List<T>` injection. If order matters, use `@Order` on the component types and sort the list yourself, or register beans explicitly in a module in a known sequence.

## BeanDefinition equality: type and qualifier only

`BeanDefinition` computes `equals` and `hashCode` from the `type` and `qualifierName` fields only. The `requestedType` field is excluded. This is deliberate: when a concrete class is registered under both its own class and an interface, those two registrations share one instance slot in `BeanInstanceRegistry`.

Practical consequence: if you register `UserRepositoryImpl` as a bean and also as `UserRepository`, there is only one instance. Resolving either type gives you the same object.

## Circular dependency detection

The container runs `BeanUtils.detectCircularDependencies(...)` at registration time, before any beans are instantiated. It analyzes:

- the selected constructor parameters
- fields annotated with `@Inject`
- setters annotated with `@Inject`

If any cycle is found in the dependency graph, `CircularDependencyException` is thrown during the `SCAN` or `MODULES` phase, before the context is considered initialized.

Limitations to know:

- detection is class-based, not instance-based
- it does not model custom injectors: if a custom injector introduces a dependency chain, circular detection will not catch it
- it does not model condition outcomes: a bean that only exists conditionally still participates in the static graph

## Programmatic lookup

You can always look up a bean from the context directly if injection is not convenient:

```java
Context context = SpigotBoot.getContext(bootPlugin);
MyService service = context.getBean(MyService.class);
MyService named = context.getBean(MyService.class, "myService");
```

`getBeansByType(type)` returns all instantiated beans of a type from `BeanInstanceRegistry`. It only returns beans that have already been instantiated. After full startup that is almost everything, but during the `MODULES` phase or in `BeanDefinitionsReadyListener` code it may return an incomplete set.

Prefer constructor injection over programmatic lookup everywhere it is feasible. Programmatic lookup makes dependencies invisible to the container's circular-dependency detection and makes classes harder to test in isolation.

For a detailed look at when beans become available during startup, see [Lifecycle Explained](LifecycleExplained). For injecting types that require specialized resolution logic, see [Custom Injectors Explained](CustomInjectorsExplained).
