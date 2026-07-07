# Method Handlers Explained

Method handlers are the library's lightweight AOP mechanism. They let you intercept method calls on beans and add cross-cutting behavior such as timing, logging, transaction demarcation, or retry logic without modifying the bean's code and without writing wrapping decorators by hand. The container creates a proxy around any bean that has a matching handler registered, and routes calls through one or more matching handlers at invocation time.

## A handler that times every method on @Service beans

```java
@RegisterMethodHandler
public class TimingHandler {

    private final Logger logger;

    public TimingHandler(Logger logger) {
        this.logger = logger;
    }

    @MethodHandler(classAnnotatedWith = Service.class)
    public Object time(MethodHandlerContext context) throws Throwable {
        long start = System.nanoTime();
        try {
            return context.invokeNext();
        } finally {
            long elapsed = System.nanoTime() - start;
            logger.fine(context.thisMethod().getName()
                + " took " + (elapsed / 1_000_000) + "ms");
        }
    }
}
```

Mark the class with `@RegisterMethodHandler`. Declare the handler method with `@MethodHandler` and the matching criteria. Accept exactly one `MethodHandlerContext` parameter. To continue through the handler chain, call `context.invokeNext()`. Return that result, or replace it if your handler needs to.

`context.proceed()` still exposes the raw underlying target method, but calling `context.proceed().invoke(...)` directly bypasses any remaining matching handlers. The normal composition-friendly pattern is `context.invokeNext()`.

Every public method on every bean whose class is annotated `@Service` will now pass through `time(...)` at runtime.

## @RegisterMethodHandler: the class stereotype

`@RegisterMethodHandler` is a meta-stereotype, meta-annotated with `@Component`. This means:

- The class is discovered by component scanning like any other component.
- It participates in the full DI pipeline, so constructor injection, field injection, and setter injection all work normally.
- It can have conditions applied to it.

There is nothing special to configure. Annotate your class, implement a handler method, and the container handles the rest during the SCAN phase.

## @MethodHandler: matching criteria

```java
@MethodHandler(
    targetClass = MySpecificBean.class,
    classAnnotatedWith = Service.class,
    methodAnnotatedWith = Transactional.class,
    order = -100
)
```

The three matching fields can be combined. When multiple fields are specified, all of them must match a given method for the handler to be applied (AND semantics, not OR).

- `targetClass`: matches methods on this class and on any subclass or interface implementation of it. Matching is instanceof-based (`targetClass.isInstance(self)` at invocation time, `targetClass.isAssignableFrom(beanClass)` in the proxy decider), so declaring a base class or interface as `targetClass` intercepts all of its subtypes, not only the exact class. The framework's own proxy of the bean is unwrapped to the original class before this comparison, so the proxy is treated as the bean class.
- `classAnnotatedWith`: matches methods on any class that carries this annotation.
- `methodAnnotatedWith`: matches only methods that carry this annotation.
- `order`: controls handler precedence when multiple handlers match the same invocation. Lower values run first.

A handler with no fields set matches every method on every bean. That is almost certainly not what you want: be specific.

For the common case of "all methods on classes annotated X", use `classAnnotatedWith` alone. For "all methods annotated Y regardless of class", use `methodAnnotatedWith` alone. For "methods annotated Y on classes annotated X", combine them.

## MethodHandlerContext

Your handler method receives one `MethodHandlerContext` and nothing else. It provides:

- `self()`: the actual target bean instance.
- `thisMethod()`: the `java.lang.reflect.Method` being invoked from the proxy side.
- `proceed()`: the underlying `Method` to invoke on the target.
- `args()`: the argument array passed to the method.
- `invokeNext()`: continue to the next matching handler, or invoke the raw target method if none remain.

You can modify `args()` before invoking the next step. The usual pattern is `context.invokeNext()`.

```java
@MethodHandler(methodAnnotatedWith = Cacheable.class)
public Object cached(MethodHandlerContext context) throws Throwable {
    String key = buildKey(context.thisMethod(), context.args());
    Object cached = cacheManager.get(key);
    if (cached != null) {
        return cached;
    }
    Object result = context.invokeNext();
    cacheManager.put(key, result);
    return result;
}
```

Both `context.thisMethod()` and `context.proceed()` are `@Deprecated`. They still return the reflected `Method` if you genuinely need to inspect the target method metadata, but they do not continue the handler chain. Handlers should call `context.invokeNext()` to continue execution and compose with other handlers.

## How proxying works

The container assembles the proxy mechanism during startup in three stages.

**Stage 1: SCAN.** `MethodHandlerProcessor` discovers every `@RegisterMethodHandler` class and registers their `@MethodHandler` methods into `MethodHandlerRegistry`.

**Stage 2: INSTANTIATE.** `MethodHandlerDrivenProxyDecider` is consulted for each bean being instantiated. It checks whether any handler in the registry could apply to that bean's class. If yes, the bean is marked for proxying.

**Stage 3: Post-processing.** After a bean is instantiated, `MethodHandlerProxyBeanPostProcessor` wraps it in a `ComponentProxy` if the proxy decider said it should be proxied.

`ComponentProxy` operates in two modes:

- Normal subclass proxy: created fresh, used when the container instantiates the bean itself.
- Delegating proxy: wraps an already-created instance, used for `@Bean` results where the instance was created by your factory method.

At invocation time, `ComponentProxy.invoke(...)` builds a `MethodHandlerContext`, calls `MethodHandlerRegistry.getHandlersFor(context)` to find matching handlers, sorts them by `@MethodHandler(order)`, and executes them as a chain. Each handler can either:

- call `context.invokeNext()` to delegate to the next matching handler
- return without delegating to short-circuit the chain
- invoke `context.proceed()` directly if it intentionally wants to bypass the rest of the chain and call the raw target method

## Self-return fix

If a proxied bean's method returns `this` (the bean's own instance), the proxy intercepts the return value and substitutes itself instead. This prevents raw object leakage: callers always hold a reference to the proxy, not to the underlying target, so subsequent calls on the returned reference still pass through the proxy.

`toString()` is special-cased in `ComponentProxy.invoke(...)`: it returns early, bypassing the handler dispatch loop, but it does not delegate to the target's `toString()`. Instead it synthesizes a default identity string of the form `<targetSimpleName>@<hexHashCode>` (`invocationTarget.getClass().getSimpleName() + "@" + Integer.toHexString(invocationTarget.hashCode())`), so any custom `toString()` defined on the underlying target is ignored.

## MethodHandlerRegistry is static global state

**Warning:** `MethodHandlerRegistry` is a static field, not instance state. It is shared across every plugin context in the same JVM.

At the start of every SCAN phase, the container calls `MethodHandlerRegistry.clear()`. This resets the registry to an empty state. If you have two plugins in the same server that both use this library, initializing the second plugin's context during its `onEnable` will clear the handler registrations that the first plugin's proxies still consult at invocation time.

After the clear, the second plugin's SCAN phase re-registers only its own handlers. The first plugin's beans are already proxied and will attempt handler dispatch against an empty or incorrect registry from that point forward.

This is a known architectural limitation. In a single-plugin environment it is irrelevant. In a multi-plugin setup using the same shaded library, the behavior is unpredictable and depends on initialization order.

The conditions subsystem has a parallel concern, though it is structured differently: `ConditionEvaluator` holds a `private static ConditionDebugReport debugReport;` field, so the static-global state lives on `ConditionEvaluator` itself, not on `ConditionDebugReport` (which stores its evaluations in an ordinary instance field). Unlike `ConditionEvaluator`, `MethodHandlerRegistry` holds its static state directly on itself. See [Conditions Explained](ConditionsExplained) for the parallel concern.

## Handler chain and ordering

Multiple handlers can match and wrap the same method invocation. The registry sorts them by `@MethodHandler(order)`, with lower values running first.

That means outer wrappers should use lower order values than inner wrappers. A real built-in example is:

- `@Async`: outer wrapper
- `@Transactional`: inside `@Async`
- repository dispatch handlers: innermost custom handlers

If two handlers use the same `order`, their relative position falls back to registration order. Registration is still scan-driven, so ties are not a good choice for overlapping handlers. If handler precedence matters, give them distinct order values.

The chain only composes if handlers call `context.invokeNext()`. A handler that returns immediately, or that manually invokes `context.proceed().invoke(...)`, bypasses the rest of the chain by design.

## Final class limitation

The proxy must subclass the bean's class to intercept calls. Final classes cannot be subclassed. If a bean is final and the bean definition type is not an interface that the final class implements, the container throws an exception rather than silently skipping proxying.

To proxy a final class, ensure the bean definition's requested type is an interface that the final class implements:

```java
@Configuration
public class FinalServiceConfig {

    // Bean is registered under the MyPort interface, not FinalServiceImpl.
    // The proxy is created against the interface and delegates to the final instance.
    @Bean
    public MyPort myService() {
        return new FinalServiceImpl();
    }
}
```

When the definition type is an interface assignable from the instance type, `ComponentProxy` uses the delegating proxy mode and does not attempt to subclass the final class.

## Self-invocation bypasses the proxy

The proxy intercepts calls that arrive through the proxy reference. If a method inside the target bean calls another method on `this`, that call goes directly to the target, not through the proxy. No handler fires for internal calls.

```java
@Service
public class OrderService {

    public void createOrder(Order order) {
        validateOrder(order); // direct call on this; no handler fires for validateOrder
        saveOrder(order);
    }

    @Async
    public CompletableFuture<Void> validateOrder(Order order) {
        // handler will NOT fire when called from createOrder above
        return CompletableFuture.completedFuture(null);
    }
}
```

This is standard behavior for subclass-based proxies. Design your handler boundaries around entry points that are always called from outside the bean, not internal helper methods.

## The built-in AsyncMethodHandler

`AsyncMethodHandler` in `core/.../service/` is the built-in real example. It intercepts methods and submits them to an executor for async execution.

Its `@MethodHandler` criteria:

```java
@MethodHandler(
    methodAnnotatedWith = Async.class,
    order = -200
)
```

Only the method annotation must match.

The handler expects the intercepted method to return `CompletableFuture`. It resolves an `ExecutorService` bean
directly from the context:

- `@Async` with no value uses the bean named `serviceAsyncExecutor`
- `@Async("beanName")` uses the named `ExecutorService` bean

The handler invokes `context.invokeNext()` on that executor and flattens the returned `CompletableFuture` before completing the outer one.

`ShutdownExecutorServicesContextPreDestroyProcessor` will shut down the `serviceAsyncExecutor` on context destroy because it shuts down every `ExecutorService` bean, not only the service async one.
