# Conditions Explained

Conditions let library code and modules provide sensible defaults while staying fully replaceable. A component or `@Bean` method decorated with a condition is only registered if the condition passes at the moment the container evaluates it. The user of a library can override a default simply by providing their own bean of the relevant type.

## A @Configuration with @ConditionalOnMissingBean

```java
@Configuration
public class CacheConfiguration {

    @Bean
    @ConditionalOnMissingBean(CacheProvider.class)
    public CacheProvider defaultCacheProvider() {
        return new InMemoryCacheProvider();
    }
}
```

If no other bean of type `CacheProvider` is registered by the time this method is evaluated, `InMemoryCacheProvider` is registered. If another part of the application already registered a `CacheProvider` (for example, a Redis-backed one), this method is skipped and the existing bean wins.

## @Conditional: the low-level hook

Every built-in condition annotation is built on `@Conditional`. You can use it directly when no built-in annotation covers your case.

```java
public class IsProductionEnvironmentCondition implements Condition {

    @Override
    public boolean matches(ConditionContext context, AnnotatedElement metadata) {
        String env = System.getProperty("server.environment", "dev");
        return "production".equals(env);
    }
}
```

```java
@Component
@Conditional(IsProductionEnvironmentCondition.class)
public class ProductionMetricsReporter implements MetricsReporter { ... }
```

The condition class must have a no-arg constructor. **Warning:** condition classes cannot use injected dependencies. The container instantiates them with `new ConditionClass()` before the normal DI pipeline has run for the element being evaluated. If your condition needs external state, read it from system properties, environment variables, or static context.

`ConditionEvaluator` looks for `@Conditional` in two places on each evaluated element:

- Directly present on the element.
- Present as a meta-annotation on any annotation that is itself on the element.

This means `@ConditionalOnBean` is itself annotated with `@Conditional(OnBeanCondition.class)`, and the evaluator picks that up without you doing anything special. It also means you can build custom condition annotations by meta-annotating with `@Conditional`.

The first failing condition causes the element to be skipped. Subsequent conditions on the same element are not evaluated.

## @ConditionalOnBean

Passes if the specified beans are present in the definition registry at evaluation time.

```java
@Bean
@ConditionalOnBean(value = DataSource.class)
public JdbcTemplate jdbcTemplate(DataSource dataSource) {
    return new JdbcTemplate(dataSource);
}
```

**Field semantics:**

- `value()`: array of types. Multiple entries use AND (all types must be present).
- `name()`: array of qualifier names. Multiple entries use AND (all names must be present).
- Both `value` and `name` provided: the overall condition uses OR (at least one side must pass).

Type matching is assignable: if `DataSource` is in `value`, any registered bean whose type is or extends `DataSource` satisfies it. Proxy types are unwrapped through `ProxyUtils.unwrapProxyType(...)` before the check, so a proxied bean does not fool the condition into thinking the underlying type is absent.

```java
// Passes if there is ANY UserRepository bean registered
@ConditionalOnBean(value = UserRepository.class)

// Passes if there is a bean with the qualifier name "primaryDb"
@ConditionalOnBean(name = "primaryDb")

// Passes if (UserRepository exists) OR (qualifier "primaryDb" exists)
@ConditionalOnBean(value = UserRepository.class, name = "primaryDb")
```

## @ConditionalOnMissingBean

The inverse of `@ConditionalOnBean`. Passes if the specified beans are absent.

```java
@Bean
@ConditionalOnMissingBean(value = {MetricsReporter.class})
public MetricsReporter noOpMetricsReporter() {
    return NoOpMetricsReporter.INSTANCE;
}
```

**Field semantics (inverted):**

- `value()`: multiple entries use AND (all listed types must be absent for the condition to pass).
- `name()`: multiple entries use AND (all listed names must be absent).
- Both `value` and `name` provided: the overall condition uses OR (passes if type side passes OR name side passes).

```java
// Passes only if NEITHER MetricsReporter NOR AuditLogger is present
@ConditionalOnMissingBean(value = {MetricsReporter.class, AuditLogger.class})

// Passes if the qualifier "customCache" is absent
@ConditionalOnMissingBean(name = "customCache")
```

## @ConditionalOnClass

Passes if all listed class names are loadable from the provided classloader.

```java
@Component
@ConditionalOnClass("me.clip.placeholderapi.expansion.PlaceholderExpansion")
public class PlaceholderAPIBridge { ... }
```

The `value()` field takes an array of fully qualified class name strings (not class literals, because referencing the class literal would cause a `NoClassDefFoundError` before the condition ever runs). Class loading uses `ClassUtils.isPresent(className, classLoader)`, which:

- caches results per classloader using a `WeakHashMap`
- uses `classLoader.loadClass(name)` so the class is loaded but not initialized (no static initializers run)
- returns `false` only for `ClassNotFoundException`; it does not catch `LinkageError`/`NoClassDefFoundError`, so any linkage error thrown while loading the class propagates out of the method instead of producing `false`

All listed names must be loadable for the condition to pass.

## Meta-annotation support

You can build your own condition annotations, but the safe route is to meta-annotate them directly with `@Conditional` and back them with a custom `Condition` implementation.

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Conditional(RequiresHikariCondition.class)
public @interface RequiresHikari {}
```

```java
@Component
@RequiresHikari
public class HikariHealthCheck { ... }
```

`HikariHealthCheck` is only registered when `RequiresHikariCondition` matches, and the condition is declared on the custom annotation rather than the component class itself.

*Note:* The built-in annotations `@ConditionalOnBean`, `@ConditionalOnMissingBean`, and `@ConditionalOnClass` are not declared with `ElementType.ANNOTATION_TYPE`, so you cannot reuse them directly as meta-annotations on your own annotations.

## The order-dependency sharp edge

**Important:** Conditions check the registry state at the exact moment they are evaluated. They do not see the final, complete set of definitions. They see only what has been registered so far.

This matters in two ways.

**Across scanned packages:** Component scanning order is not guaranteed between packages. If component A's condition depends on component B being registered, and A is scanned before B, the condition fails even though B would eventually be present. Do not use `@ConditionalOnBean` between components that might be discovered in any order.

**Between sibling `@Bean` methods in the same class:** `ConfigurationProcessor.collectBeanMethods(...)` uses `Collectors.toSet()` to collect `@Bean` methods. Sets have no defined iteration order. This means the order in which sibling `@Bean` methods are registered is unstable across JVM invocations.

**Warning:** Do not use `@ConditionalOnBean` or `@ConditionalOnMissingBean` between two `@Bean` methods inside the same `@Configuration` class. The result depends on which method the JVM happens to return first from the reflection API, which can change across restarts, JVM versions, or even hotspot recompilation.

```java
@Configuration
public class ProblematicConfiguration {

    @Bean
    public Encoder encoder() {
        return new DefaultEncoder();
    }

    // UNRELIABLE: encoder() may or may not be registered yet when this condition runs
    @Bean
    @ConditionalOnMissingBean(Encoder.class)
    public Encoder fallbackEncoder() {
        return new FallbackEncoder();
    }
}
```

Moving the definitions out of the same class avoids the sibling-method problem, but you should still avoid relying on scan order for default-versus-override behavior. Prefer `@Primary`, `@Qualifier`, or one explicit override hook when you need deterministic results.

## ConditionContext.getBeanInstanceRegistry() and null

During scan and definition phases (SCAN, MODULES, DEFINITIONS_READY), `ConditionContext.getBeanInstanceRegistry()` is often `null`. Conditions that call this method and do not null-check will throw at evaluation time.

Write conditions that check definitions rather than instances:

```java
@Override
public boolean matches(ConditionContext context, AnnotatedElement metadata) {
    BeanDefinitionRegistry definitions = context.getBeanDefinitionRegistry();
    return !definitions.getDefinitions(MyPort.class).isEmpty();
}
```

Checking the definition registry is also the semantically correct approach: a bean being defined means it will be instantiated, which is what you want to know.

## LogLevel and ConditionDebugReport

Every built-in condition annotation includes a `logLevel()` field and a `message()` field. When a condition fails, the container logs the reason at the specified level.

`LogLevel` maps to JUL (java.util.logging) levels:

- `SILENT` maps to `OFF`
- `DEBUG` maps to `FINE`
- `INFO` maps to `INFO`
- `WARNING` maps to `WARNING`

```java
@ConditionalOnClass(
    value = "com.redis.client.RedisClient",
    message = "RedisClient not found; Redis integration disabled",
    logLevel = LogLevel.INFO
)
```

`ConditionDebugReport` collects summaries of matched and skipped evaluations and can print a formatted report for diagnostic purposes. **Important:** the global/static state lives on `ConditionEvaluator.debugReport`, not on `ConditionDebugReport` instances themselves. If you attach a report in a multi-plugin environment, all plugins' condition results will flow into that shared slot.

To enable and print the report:

```java
ConditionDebugReport report = new ConditionDebugReport();
ConditionEvaluator.setDebugReport(report);

SpigotBoot.initialize(bootPlugin);

report.print(logger);
```

Use this only for development and troubleshooting. The static global nature makes it unsuitable for production environments with multiple plugins.
