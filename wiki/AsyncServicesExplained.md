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

    @Async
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

## Using `@Async`

`@Async` is the annotation that enables async interception. Put it on a method that returns `CompletableFuture`:

```java
@Async
public CompletableFuture<User> findUser(UUID uuid) {
    return CompletableFuture.completedFuture(repository.findById(uuid));
}
```

## Selecting the executor

If `@Async` has no value, the handler resolves the `ExecutorService` bean named `serviceAsyncExecutor`.

```java
@Async
public CompletableFuture<User> findUser(UUID uuid) { ... }
```

You can target a custom executor bean by qualifier name:

```java
@Async("myCustomExecutor")
public CompletableFuture<User> findUser(UUID uuid) { ... }
```

If the named bean does not exist, the invocation fails fast with an error that names the missing executor bean.

## Return type requirement

The method must return exactly `CompletableFuture`. If a method annotated with `@Async` returns `String`,
`void`, or any other type, `AsyncMethodHandler` throws an `IllegalArgumentException` when that method is invoked.

## ServiceAsyncConfig

`ServiceAsyncConfig` is a `@Configuration` class provided by the core module. It contributes one built-in bean:

- `serviceAsyncExecutor()`: the default `ExecutorService` used when `@Async` does not specify a bean name.

If you want different default behavior, override `serviceAsyncExecutor()` with your own bean.

If you want multiple executors, register additional `ExecutorService` beans and reference them by qualifier through
`@Async("beanName")`.

*Note:* `ServiceAsyncConfig` is in the `tech.guilhermekaua.spigotboot.core.service.configuration` package, a
subpackage of the always-scanned `tech.guilhermekaua.spigotboot.core` tree, so it is auto-registered.
You do not need to import or reference it explicitly.

## Executor shutdown on context destroy

`ShutdownExecutorServicesContextPreDestroyProcessor` is a built-in `ContextPreDestroyProcessor` that shuts down
every `ExecutorService` bean registered in the context. The `serviceAsyncExecutor` bean is an `ExecutorService`,
so it is shut down automatically when `SpigotBoot.onDisable(bootPlugin)` is called.

**Warning:** This processor shuts down every `ExecutorService` bean in the context, not just the async default
executor. If you register your own `ExecutorService` beans for other purposes, they will also be shut down during
context destroy. Plan your executor lifecycle accordingly.

## Method-handler proxying requirement

`AsyncMethodHandler` works through the method-handler proxy system. When a bean has at least one `@Async` method and
is instantiated, `MethodHandlerDrivenProxyDecider` determines that it needs to be wrapped in a `ComponentProxy`.
All method invocations on the bean reference go through the proxy, which checks the handler registry and dispatches
to `AsyncMethodHandler` for matching methods.

This has two consequences:

- Final classes cannot be proxied directly. If your async bean is `final`, you must extract an interface and use the
  interface as the injection type, allowing the proxy to implement the interface instead of subclassing the concrete
  class.
- Self-invocation (calling an `@Async` method from within the same object using `this.method()`) bypasses the proxy
  entirely and runs synchronously on the calling thread. The proxy only intercepts calls that come through the bean
  reference held by other beans.

See [Method Handlers Explained](MethodHandlersExplained) for full details on the proxy system.

## Combining `@Async` with other method handlers

`AsyncMethodHandler` participates in the normal method-handler chain. Its `@MethodHandler` order is lower than the
built-in transactional handler, so `@Async` acts as an outer wrapper.

For example, a method annotated with both `@Async` and `@Transactional` behaves like this:

1. The call enters the proxy on the caller thread.
2. `AsyncMethodHandler` schedules the remainder of the chain onto the chosen executor.
3. `TransactionalMethodHandler` starts a transaction on that executor thread.
4. The actual method body runs inside that transaction.

This is important because transactions are thread-local. The transaction is started on the worker thread created by
`@Async`, not on the caller thread.

## Putting it together

A complete minimal async service setup:

```java
@Service
public class PlayerStatsService {

    private final StatsRepository stats;

    public PlayerStatsService(StatsRepository stats) {
        this.stats = stats;
    }

    @Async
    public CompletableFuture<PlayerStats> getStats(UUID playerId) {
        return CompletableFuture.completedFuture(stats.load(playerId));
    }

    @Async("ioExecutor")
    public CompletableFuture<Void> saveStats(UUID playerId, PlayerStats data) {
        stats.save(playerId, data);
        return CompletableFuture.completedFuture(null);
    }
}
```

Both methods are intercepted because they carry `@Async`. Both return `CompletableFuture`. `getStats` uses the
default `serviceAsyncExecutor`, while `saveStats` uses the `ioExecutor` bean.
