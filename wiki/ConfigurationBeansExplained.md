# Configuration Beans Explained

Here is a `@Configuration` class with two `@Bean` methods where one calls the other. This is the canonical pattern that demonstrates why the `ConfigurationClassProxy` exists.

```java
@Configuration
@RequiredArgsConstructor
public class DatabaseConfiguration {

    private final JavaPlugin plugin;

    @Bean
    public HikariDataSource dataSource() {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:sqlite:" + plugin.getDataFolder() + "/data.db");
        config.setMaximumPoolSize(5);
        return new HikariDataSource(config);
    }

    @Bean
    public JdbcTemplate jdbcTemplate() {
        // dataSource() looks like a plain method call here.
        // The proxy intercepts it and returns the already-cached singleton.
        return new JdbcTemplate(dataSource());
    }

    @Bean
    public SchemaManager schemaManager() {
        // Same thing: same singleton DataSource, not a second one.
        return new SchemaManager(dataSource());
    }
}
```

Without the proxy, `dataSource()` would construct a new `HikariDataSource` twice: once for `jdbcTemplate()` and once for `schemaManager()`. With the proxy, the first call creates and caches the instance; subsequent calls return the cache.

## Why @Configuration classes exist

`@Component` works well for your own classes. But sometimes you need to register:

- third-party objects whose source you cannot annotate
- beans whose construction requires logic, branching, or external parameters
- a coherent group of related definitions that belong together conceptually

`@Configuration` solves all three. Factory methods can contain any Java logic. They receive their parameters from the container just like constructor parameters. And grouping them in one class keeps related infrastructure together.

## ConfigurationClassProxy: how singleton semantics are enforced

During the `SCAN` phase, `ConfigurationProcessor` detects each `@Configuration` class and uses Javassist to generate a subclass proxy. The proxy overrides every `@Bean` method with an interceptor that:

1. checks whether an instance for this method's qualifier already exists in `BeanInstanceRegistry`
2. if it does, returns the cached instance immediately
3. if it does not, calls the original method, then stores and returns the result

This interception applies regardless of whether the call comes from the container resolving a dependency or from another `@Bean` method in the same class calling `dataSource()` directly. Both paths go through the same proxy.

**Important:** because the proxy is a Javassist subclass, your `@Configuration` class must not be declared `final`. Final classes cannot be subclassed, and the proxy generation will fail at startup.

The proxy constructor mirrors the original class constructor. The container resolves constructor arguments for the proxy the same way it does for any other bean.

## @Bean resolution pipeline

When a `@Bean`-backed bean is first requested, the container does the following:

1. resolves all parameters of the factory method from the `DependencyManager`
2. calls the factory method on the proxy instance (which ensures singleton semantics as described above)
3. rejects a `null` return value immediately with an exception
4. passes the result through `DependencyManager.initializeBean(...)`
5. caches the result in `BeanInstanceRegistry` under the bean's qualifier

Step 4 is important. `@Bean` results are not raw factory outputs. They go through the full `initializeBean` pipeline.

## initializeBean: the shared post-construction pipeline

`DependencyManager.initializeBean(definition, rawInstance)` takes the bean's `BeanDefinition` and the raw instance, and runs three steps in order:

1. setter injection: any `@Inject`-annotated setter on the instance is called with the resolved dependency
2. field injection: any `@Inject`-annotated field on the instance is set
3. bean post processors: every registered `BeanPostProcessor` runs against the instance

The most significant built-in post processor is `MethodHandlerProxyBeanPostProcessor`. If any registered method handler could apply to the bean's class (decided by `MethodHandlerDrivenProxyDecider`), the bean is wrapped in a `ComponentProxy` before it is returned.

This means a `@Bean` result can receive field injection and can be wrapped in a method-handler proxy. The bean returned from a `@Bean` method is not necessarily the raw object the method constructed.

## Qualifier rules in detail

The qualifier for a `@Bean` method is resolved as follows:

- if the method has `@Qualifier("someName")`, the qualifier is `someName`
- otherwise, the qualifier is the method name exactly as written

```java
@Bean
public DataSource primaryDataSource() { ... }
// qualifier is "primaryDataSource"

@Bean
@Qualifier("readOnly")
public DataSource primaryDataSource() { ... }
// qualifier is "readOnly"

@Bean
@Primary
public DataSource dataSource() { ... }
// qualifier is "dataSource"; this is the primary candidate
```

When multiple `@Bean` methods return the same type, use `@Qualifier` on injection points that need a non-primary one. See [Dependency Injection Explained](DependencyInjectionExplained) for how primary resolution works at the injection point.

## @Bean method order is not stable

`ConfigurationProcessor` collects `@Bean` methods using `Collectors.toSet()`. Java sets have no guaranteed iteration order. This means two `@Bean` methods in the same `@Configuration` class may be registered in either order across JVM runs.

**Warning:** do not write a `@ConditionalOnMissingBean` on one `@Bean` method that references a type produced by a sibling `@Bean` method in the same class. The condition may or may not fire depending on which method was processed first, and the result will be inconsistent.

Putting the definitions in separate `@Configuration` classes avoids the sibling-method problem inside one class, but it does not create a hard ordering guarantee by itself. Configuration scanning still happens during the `SCAN` phase for both plugin and module packages, so module order does not make bean-aware conditions deterministic here.

## @ConditionalOnMissingBean: the override pattern

The intended use of `@ConditionalOnMissingBean` on a `@Bean` method is to provide a default implementation that users of your library or module can replace. To make that work you must name the type (or qualifier name) explicitly. `OnMissingBeanCondition` reads only the annotation's `value()` and `name()`; it does not infer the `@Bean` method's return type. A bare `@ConditionalOnMissingBean` with neither `value` nor `name` set always evaluates to `true`, so the annotated `@Bean` is always registered and never actually checks for a user-supplied bean.

```java
// In your module's configuration
@Bean
@ConditionalOnMissingBean(CacheStrategy.class)
public CacheStrategy defaultCacheStrategy() {
    return new InMemoryCacheStrategy();
}
```

```java
// In the user's plugin configuration
@Bean
public CacheStrategy cacheStrategy() {
    return new RedisBackedCacheStrategy(redisClient());
}
```

The important caveat is that this pattern is still definition-order-dependent. `@ConditionalOnMissingBean` only sees definitions that have already been registered, and both plugin and module packages are scanned during the `SCAN` phase. Putting one configuration in a module package and the other in the plugin package does not create a guaranteed sequence on its own.

If you need a stable override story, prefer one explicit extension point: a user bean marked `@Primary`, a named bean selected with `@Qualifier`, or a dedicated configuration hook that your library reads instead of competing bean-aware conditions.

## Constructor injection into @Configuration classes

A `@Configuration` class participates in DI like any other bean. It can receive dependencies via its constructor. The same constructor selection rules apply:

- a single constructor is used automatically
- multiple constructors require `@Inject` on exactly one of them

```java
@Configuration
public class SecurityConfiguration {

    private final EncryptionKeyProvider keyProvider;
    private final JavaPlugin plugin;

    @Inject
    public SecurityConfiguration(EncryptionKeyProvider keyProvider, JavaPlugin plugin) {
        this.keyProvider = keyProvider;
        this.plugin = plugin;
    }

    @Bean
    public Encryptor encryptor() {
        return new AesEncryptor(keyProvider.getKey());
    }
}
```

The `@Configuration` class is itself registered as a bean, so you can also inject the configuration object into other beans if you need to call its public methods. That is an unusual pattern but it is supported.

For the full set of conditions available for use on `@Bean` methods, see [Conditions Explained](ConditionsExplained). For how `@Bean` results interact with the method-handler proxy system, see [Method Handlers Explained](MethodHandlersExplained).
