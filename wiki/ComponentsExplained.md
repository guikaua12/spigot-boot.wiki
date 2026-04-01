# Components Explained

Here are the two most common patterns side by side: a `@Service` class with constructor injection, and a `@Configuration` class producing a bean via a factory method.

```java
@Service
@RequiredArgsConstructor
public class PlayerDataService {

    private final PlayerDataRepository repository;
    private final JavaPlugin plugin;

    public void save(UUID id, String data) {
        repository.persist(id, data);
        plugin.getLogger().info("Saved data for " + id);
    }
}
```

```java
@Configuration
@RequiredArgsConstructor
public class AppConfiguration {

    private final JavaPlugin plugin;

    @Bean
    public HikariDataSource dataSource() {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:sqlite:" + plugin.getDataFolder() + "/data.db");
        return new HikariDataSource(config);
    }
}
```

Both beans are discovered automatically. Both participate in the same injection graph. You did not write a line of wiring code.

## Why the annotation model exists

Without a DI container, adding a new dependency to a service means editing every call site that constructs that service. In a plugin with a dozen listener classes and five services, that is a maintenance burden that compounds over time. The annotation model inverts control: classes declare what they need, and the container figures out the construction order and supplies every dependency.

The annotations also serve as machine-readable metadata for component scanning. The framework discovers beans by reading annotations off loaded classes, not by requiring you to register them imperatively.

## @Component: the base stereotype

`@Component` is a `TYPE`-level annotation with runtime retention. Any class annotated with it is picked up by `ComponentRegistry` during the `SCAN` phase and registered as a bean definition.

```java
@Component
public class AuditLogger {
    // discovered and registered automatically
}
```

You rarely use `@Component` directly. More often you use a meta-stereotype.

## @Service: a meta-stereotype

`@Service` is itself annotated with `@Component`, which makes it a meta-stereotype. The component scanner discovers `@Service`-annotated classes the same way it discovers `@Component`-annotated classes.

`@Service` has additional semantic meaning in the context of the [async service handler](AsyncServicesExplained): methods on a `@Service` class can be intercepted and run asynchronously on a managed executor. That behavior has a specific requirement documented in the async services page.

## Custom stereotypes

Any annotation type annotated with `@Component` is treated as a stereotype.

```java
@Component
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface Repository {
}
```

```java
@Repository
public class UserRepository {
    // discovered and wired like any other component
}
```

This is how you build domain-specific vocabulary without changing the scanner. The framework inspects one level of meta-annotation to find `@Component`, so your custom stereotypes work transparently.

## @Configuration and @Bean: the factory pattern

`@Configuration` marks a class as a source of bean definitions. Factory methods inside it are annotated with `@Bean`. Use this pattern for:

- third-party objects that you cannot annotate directly (like `HikariDataSource`)
- beans whose construction requires conditional or parametric logic
- grouping related bean definitions in one place

```java
@Configuration
public class CacheConfiguration {

    @Bean
    public Cache<UUID, String> playerCache() {
        return CacheBuilder.newBuilder().maximumSize(1000).build();
    }

    @Bean
    @Qualifier("sessionCache")
    public Cache<UUID, Long> sessionCache() {
        return CacheBuilder.newBuilder().expireAfterWrite(30, TimeUnit.MINUTES).build();
    }
}
```

The `@Configuration` class itself is also registered as a bean, so it can receive constructor, field, and setter injection.

## ConfigurationClassProxy: singleton semantics enforced by a proxy

Spigot Boot uses Javassist to generate a subclass of your `@Configuration` class at startup. That proxy intercepts all `@Bean` method calls. When a `@Bean` method is first called, the result is stored in the `BeanInstanceRegistry`. Every subsequent call to that method, whether from the container or from another `@Bean` method in the same class, returns the cached instance.

```java
@Configuration
public class ConnectionConfiguration {

    @Bean
    public ConnectionSource connectionSource() {
        return new JdbcConnectionSource("jdbc:sqlite:data.db");
    }

    @Bean
    public UserDao userDao() throws Exception {
        // connectionSource() looks like a method call, but the proxy
        // intercepts it and returns the already-constructed singleton.
        return DaoManager.createDao(connectionSource(), User.class);
    }
}
```

Without the proxy, `connectionSource()` would create a new `ConnectionSource` every time it is called. The proxy prevents that.

**Important:** the proxy is a Javassist subclass. Your `@Configuration` class must not be `final`.

## Qualifier rules

For `@Bean` methods, the qualifier is determined as follows:

- if the method has `@Qualifier("myName")`, the qualifier is `myName`
- otherwise the qualifier is the method name exactly as written

```java
@Bean
public DataSource primaryDataSource() { ... }
// qualifier: "primaryDataSource"

@Bean
@Qualifier("readOnly")
public DataSource readOnlyDataSource() { ... }
// qualifier: "readOnly"
```

For class-based beans (those discovered via `@Component` or meta-stereotypes), the qualifier is the decapitalized simple class name. `PlayerDataService` becomes `playerDataService`.

Use `@Qualifier` on an injection point to request a specific bean by name when multiple beans of the same type exist.

## @Primary: resolving ambiguity

When the container resolves a type and finds multiple definitions, it requires exactly one to be marked `@Primary`. If none are primary, or more than one is primary, resolution fails at startup.

```java
@Bean
@Primary
public DataSource mainDataSource() { ... }

@Bean
@Qualifier("readOnly")
public DataSource readOnlyDataSource() { ... }
```

A plain `DataSource` injection point will receive `mainDataSource`. An injection point qualified with `@Qualifier("readOnly")` receives the other one.

## @Bean method ordering is not stable

`ConfigurationProcessor` collects `@Bean` methods using `Collectors.toSet()`. Sets have no guaranteed iteration order in Java. This has a concrete consequence: if you write two `@Bean` methods and one has a `@ConditionalOnMissingBean` referencing the other, you cannot predict which one is registered first.

**Warning:** do not write `@ConditionalOnMissingBean` or `@ConditionalOnBean` between sibling `@Bean` methods in the same `@Configuration` class. The condition will fire before or after the sibling depending on the JVM's hash-bucketing, and the result will differ across JVM versions and runs.

Use separate `@Configuration` classes when you need reliable condition ordering, or rely on explicit module ordering to guarantee definition sequence.

## Do not return null from @Bean

If a `@Bean` method returns `null`, the container rejects it at the point of first resolution and throws. There is no null-bean concept. If you want a bean to be conditionally absent, use a `@Conditional` annotation on the method to skip registration entirely rather than returning `null` conditionally.

## How scanning builds the package set

The `SCAN` phase collects package roots from three sources:

- `tech.guilhermekaua.spigotboot.core` (always included for core infrastructure)
- the package of your plugin main class
- the base packages of each active module

Before scanning, the set is minimized: any package that is already a sub-package of another root in the set is removed. `com.example.plugin.listeners` is dropped if `com.example.plugin` is already in the set, because scanning `com.example.plugin` already covers it.

`ClassPathScanner` then scans directories and JAR entries under each root, loading classes with `Class.forName(name, false, classLoader)`. Linkage errors and missing classes are silently skipped. Results are not cached globally, only within the scanner instance for that startup.

For the full picture of what happens during the scan phase, see [Lifecycle Explained](LifecycleExplained).
