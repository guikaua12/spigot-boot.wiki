# Custom Injectors Explained

The default injection pipeline looks up beans by type and qualifier. That covers most cases, but sometimes you need injection driven by a custom annotation, a computed value, or a resource reference that has no corresponding bean. Custom injectors extend the pipeline at exactly that point, running before the default lookup and fully controlling what gets injected into a field, setter, or constructor parameter.

## A custom injector based on a custom annotation

```java
public class ServerNameInjector implements CustomInjector {

    @Override
    public boolean supports(InjectionPoint injectionPoint) {
        return injectionPoint.getRawType() == String.class
            && injectionPoint.getAnnotatedElement().isAnnotationPresent(InjectServerName.class);
    }

    @Override
    public InjectionResult resolve(InjectionPoint injectionPoint) {
        String serverName = System.getProperty("server.name", "unnamed");
        return InjectionResult.handled(serverName);
    }

    @Override
    public int getOrder() {
        return 0;
    }
}
```

```java
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
public @interface InjectServerName {}
```

```java
@Component
public class StatusReporter {

    @InjectServerName
    private String serverName; // no @Inject required
}
```

Because `ServerNameInjector.resolve(...)` returns `InjectionResult.handled(...)`, the field receives the computed value. The field does not need `@Inject`.

## The CustomInjector interface

```java
public interface CustomInjector {
    boolean supports(InjectionPoint injectionPoint);
    InjectionResult resolve(InjectionPoint injectionPoint);
    default int getOrder() { return 0; }
}
```

`supports(InjectionPoint)` is called for every injection point during field injection, setter injection, and constructor parameter resolution. Keep this method cheap: it runs frequently. A quick annotation presence check or type equality check is the right level of work here.

`resolve(InjectionPoint)` is only called when `supports` returns `true`. If your injector needs collaborators, inject them into the object that constructs the injector and capture them there. The injector API itself does not receive a `DependencyManager` argument.

## InjectionPoint

An `InjectionPoint` wraps a single injection target. It exposes:

- `getType()`: the declared generic type of the field, method parameter, or constructor parameter.
- `getRawType()`: the raw class when the type can be resolved to one.
- `getAnnotatedElement()`: the underlying `Field`, `Parameter`, or setter `Method`.
- `getQualifier()`: the qualifier name, if one was declared.

If you need annotation metadata, inspect `getAnnotatedElement()` and cast it to the specific reflective type you expect.

An `InjectionPoint` can represent:

- A constructor parameter.
- A field.
- A setter method parameter.

The same `CustomInjector` can handle all three by inspecting the type and annotations without needing to know which kind of injection point it is.

## InjectionResult

Two factory methods cover every outcome:

- `InjectionResult.handled(value)`: the injector takes responsibility and provides a value. The value may be `null`. Calling `handled(null)` is not a separate factory; it is this same `handled(Object)` method invoked with a `null` argument, which explicitly injects `null` and stops the container from falling through to other injectors or the default pipeline.
- `InjectionResult.notHandled()`: the injector declines. The container moves to the next injector in the chain, or to the default bean lookup if no injector handles the point.

## Execution order

Custom injectors run before the default DI lookup. When multiple custom injectors exist:

1. They are sorted by `getOrder()`. Lower values run first.
2. The first injector whose `supports(...)` returns `true` is called.
3. If it returns `handled(...)`, the pipeline stops and the result is used.
4. If it returns `notHandled()`, the next injector in the sorted list is tried.
5. If no injector handles the point, the default bean resolution runs.

This means custom injectors can shadow each other if their `supports(...)` methods overlap. Use distinct `getOrder()` values and specific `supports(...)` checks to avoid unintended interception.

## Injection without @Inject

This is the most important behavioral rule: if a custom injector returns `handled(...)` for a field, injection happens even if that field has no `@Inject` annotation.

The container's injection loop works like this for fields:

```
for each declared field:
    if any custom injector returns handled(...) for this field:
        inject the handled value
    else if the field has @Inject:
        resolve the bean by type/qualifier and inject
    else:
        skip the field
```

This enables truly annotation-driven injection. Your injector can look for `@InjectServerName` on a `String` field and inject the value without the field owner needing `@Inject`. The field is completely transparent from the component's perspective.

The same rule applies to setter methods and constructor parameters.

## Registering a custom injector

The canonical registration pattern is to expose a `CustomInjectorRegistryCustomizer` bean from a `@Configuration` class.

```java
@Configuration
public class MyInjectorConfiguration {

    @Bean
    public CustomInjectorRegistryCustomizer serverNameInjectorCustomizer() {
        return registry -> registry.register(new ServerNameInjector());
    }
}
```

`CustomInjectorRegistryFactory` runs as a `BeanDefinitionsReadyListener`. During the DEFINITIONS_READY phase, it collects all `CustomInjectorRegistryCustomizer` beans, sorts them, and applies them to the `CustomInjectorRegistry`. The registry is then used for all injection during the INSTANTIATE phase.

*Note:* The DEFINITIONS_READY phase runs before INSTANTIATE, so all custom injectors are registered and sorted before any component is instantiated.

`CustomInjectorRegistryCustomizer` is a single-method interface:

```java
public interface CustomInjectorRegistryCustomizer extends Ordered {
    void customize(CustomInjectorRegistry registry);
}
```

Register multiple injectors in a single customizer:

```java
@Bean
public CustomInjectorRegistryCustomizer myInjectors() {
    return registry -> {
        registry.register(new ServerNameInjector());
        registry.register(new EnvironmentVariableInjector());
    };
}
```

## Multiple customizers and ordering

Multiple `CustomInjectorRegistryCustomizer` beans are sorted by `Ordered.getOrder()` before being applied. Lower values run first. This controls which customizer registers its injectors first, which in turn affects their relative order in the registry (since each customizer appends to the registry in the order it calls `register`).

If two customizers both add an injector with `getOrder() == 0`, the resulting injector order is determined by customizer sort order first, then by the sequence of `register` calls within each customizer.

## The FolderConfigInjector example

`FolderConfigInjector` in the `config` module (package `tech.guilhermekaua.spigotboot.config.injector`) is the canonical real-world example. It handles two types:

- `FolderConfigRef<T>`: a live reference to a folder-based configuration object.
- `FolderConfigSnapshot<T>`: a snapshot copy.

The injector's `supports(...)` method checks whether the field's raw type is `FolderConfigRef` or `FolderConfigSnapshot`. It also reads `@FolderConfigName` from the field to determine which configuration file to load.

Fields using these types do not need `@Inject`:

```java
@Component
public class WorldConfiguration {

    @FolderConfigName("worlds")
    private FolderConfigRef<WorldsConfig> worldsConfig;
}
```

The injector handles the field solely because the raw type matches. No `@Inject` annotation is involved.

`FolderConfigInjector`, `ConfigRefInjector`, and `ConfigValueInjector` are all registered by `ConfigConfiguration` in the `config` module, whose `configInjectors()` `@Bean` returns a `CustomInjectorRegistryCustomizer`, exactly as the pattern above shows. The separate `ConfigConfiguration` in `config-spigot` registers no custom injectors: it exposes only a `TypeSerializerRegistryCustomizer` (the `bukkitTypeSerializers()` bean).

## When to use a custom injector vs. a @Bean

Use a custom injector when:

- The value comes from an annotation on the injection point itself (the injector reads metadata from the point).
- The same type is injected in many places but with different values per injection point.
- You want annotation-driven injection without requiring `@Inject` on every field.

Use a `@Bean` when:

- There is exactly one value per type in the context.
- The value is the same regardless of where it is injected.
- You want the value to participate in conditions, reload callbacks, or post-processing.

Custom injectors are evaluated per injection point, so they can return different values for the same type in different components. `@Bean` registers a singleton: every injection point of that type gets the same instance.
