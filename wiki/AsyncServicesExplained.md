# Async Services Explained

Bukkit event handlers run on the main server thread. Blocking that thread with a database query or a network call
causes server lag that players feel immediately. Spigot Boot's async service system gives you a declarative way
to push method calls onto a background thread pool while keeping your code looking synchronous from the call site.

## A service that fetches user data off the main thread

```java
@Service
public class UserService {

    private final UserRepository repository;

    public UserService(UserRepository repository) {
        this.repository = repository;
    }

    @Service
    public CompletableFuture<User> findUser(UUID uuid) {
        return CompletableFuture.completedFuture(repository.findById(uuid));
    }
}
```

A caller on the main thread:

```java
userService.findUser(player.getUniqueId())
    .thenAccept(user -> player.sendMessage("Welcome back, " + user.getName()));
```

The database call runs on the `serviceAsyncExecutor` thread pool. The main thread is not blocked.

**Important:** Both the class and the method must carry `@Service`. The async interception is applied by
`ServiceMethodHandler` only when it sees `@Service` on the class and `@Service` on the specific method being
invoked. Class-level `@Service` alone is not enough.

## Why both annotations are required

This is counter-intuitive and worth stating plainly. `ServiceMethodHandler` is a
`@RegisterMethodHandler` with these matching rules:

- `classAnnotatedWith = Service.class`
- `methodAnnotatedWith = Service.class`

Both conditions must be true. A class annotated `@Service` with no `@Service` on its methods will not be
intercepted. In practice it usually will not even be proxied, because the proxy decider also checks whether the
class has at least one method that matches the handler metadata.

This means an existing service like this will not have its method intercepted:

```java
@Service
public class UserService {

    // Missing @Service on the method. This runs synchronously.
    public CompletableFuture<User> findUser(UUID uuid) {
        return CompletableFuture.completedFuture(repository.findById(uuid));
    }
}
```

Add `@Service` to the method to enable interception:

```java
@Service
public CompletableFuture<User> findUser(UUID uuid) {
    return CompletableFuture.completedFuture(repository.findById(uuid));
}
```

## Return type requirement

The method must return exactly `CompletableFuture`. If a method matches the handler criteria and returns `String`,
`void`, or any other type, `ServiceMethodHandler` throws an `IllegalArgumentException` when that method is invoked.

## ServiceAsyncConfig

`ServiceAsyncConfig` is a `@Configuration` class provided by the core module. It contributes two beans:

- `serviceAsyncExecutor()`: an `ExecutorService` that the handler uses to run intercepted methods.
- `serviceProperties()`: a `ServiceProperties` bean that currently just wraps that executor.

If you want different async behavior, override `serviceAsyncExecutor()` or provide your own `ServiceProperties`
bean pointing at a different `ExecutorService`.

*Note:* `ServiceAsyncConfig` is in the `tech.guilhermekaua.spigotboot.core` package, which is always scanned.
You do not need to import or reference it explicitly.

## Executor shutdown on context destroy

`ShutdownExecutorServicesContextPreDestroyProcessor` is a built-in `ContextPreDestroyProcessor` that shuts down
every `ExecutorService` bean registered in the context. The `serviceAsyncExecutor` bean is an `ExecutorService`,
so it is shut down automatically when `SpigotBoot.onDisable(bootPlugin)` is called.

**Warning:** This processor shuts down every `ExecutorService` bean in the context, not just the service async
executor. If you register your own `ExecutorService` beans for other purposes, they will also be shut down during
context destroy. Plan your executor lifecycle accordingly.

## Method-handler proxying requirement

`ServiceMethodHandler` works through the method-handler proxy system. When a `@Service` class has methods that match
the handler metadata and is instantiated,
`MethodHandlerDrivenProxyDecider` determines that it needs to be wrapped in a `ComponentProxy`. All method
invocations on the bean reference go through the proxy, which checks the handler registry and dispatches
to `ServiceMethodHandler` for matching methods.

This has two consequences:

- Final classes cannot be proxied directly. If your `@Service` class is `final`, you must extract an interface
  and use the interface as the injection type, allowing the proxy to implement the interface instead of
  subclassing the concrete class.
- Self-invocation (calling a `@Service`-annotated method from within the same object using `this.method()`)
  bypasses the proxy entirely and runs synchronously on the calling thread. The proxy only intercepts calls
  that come through the bean reference held by other beans.

See [Method Handlers Explained](MethodHandlersExplained) for full details on the proxy system.

## Putting it together

A complete minimal async service setup:

```java
@Service
public class PlayerStatsService {

    private final StatsRepository stats;

    public PlayerStatsService(StatsRepository stats) {
        this.stats = stats;
    }

    @Service
    public CompletableFuture<PlayerStats> getStats(UUID playerId) {
        return CompletableFuture.completedFuture(stats.load(playerId));
    }

    @Service
    public CompletableFuture<Void> saveStats(UUID playerId, PlayerStats data) {
        stats.save(playerId, data);
        return CompletableFuture.completedFuture(null);
    }
}
```

Both `getStats` and `saveStats` are intercepted because the class carries `@Service` and each method carries
`@Service`. Both return `CompletableFuture`. The method bodies run on the `serviceAsyncExecutor` thread pool, off the
main server thread.
