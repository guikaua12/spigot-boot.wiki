# Interceptors

```java
@Component
public class CommandAuditLogger implements CommandInterceptor {

    private final Logger logger;
    
    public CommandAuditLogger(Logger logger) {
        this.logger = logger;
    }

    @Override
    public CommandExecutionDecision before(CommandExecutionContext context, CommandInvocationPlan invocation) {
        logger.info(context.getSender().getName() + " executed: " + context.getInput());
        return CommandExecutionDecision.continueExecution();
    }

    @Override
    public int getOrder() {
        return 0;
    }
}
```

Every command that runs through the framework now gets an audit log entry -- without touching a single handler class. That is the pitch for interceptors: cross-cutting behavior that wraps command execution without modifying the commands themselves.

## Why?

Real servers need logic that applies to many or all commands: audit logging, maintenance mode checks, analytics, rate limiting, anti-abuse detection, warm-up caching. Without interceptors, this logic either ends up duplicated in every handler or crammed into a single monolithic dispatcher. Spigot Boot Commands provides two tiers of interceptors to handle both global and per-command concerns cleanly.

## Global interceptors

A global `CommandInterceptor` runs on every command dispatch. It has three hooks, all with default empty implementations so you only override what you need.

### `before(context, invocation)`

Runs before argument binding and method invocation. Returns a `CommandExecutionDecision`:

- `CommandExecutionDecision.continueExecution()` -- proceed to the next interceptor or to execution.
- `CommandExecutionDecision.stopExecution()` -- abort the command. No further interceptors run. The handler method is never invoked.

```java
@Component
public class MaintenanceModeInterceptor implements CommandInterceptor {

    private final MaintenanceService maintenance;

    @Inject
    public MaintenanceModeInterceptor(MaintenanceService maintenance) {
        this.maintenance = maintenance;
    }

    @Override
    public CommandExecutionDecision before(CommandExecutionContext context, CommandInvocationPlan invocation) {
        if (maintenance.isActive() && !context.getSender().hasPermission("server.bypass.maintenance")) {
            context.sendMessage("Server is in maintenance mode.");
            return CommandExecutionDecision.stopExecution();
        }
        return CommandExecutionDecision.continueExecution();
    }

    @Override
    public int getOrder() {
        return -100;
    }
}
```

### `after(context, invocation, result)`

Runs after the handler method returns successfully. Receives the return value of the handler (or `null` for void methods). This hook is for post-execution logic like metrics, cleanup, or follow-up messages.

### `onError(context, invocation, throwable)`

Runs when the handler method throws an exception. This hook is for error reporting, alerting, or recovery logic. The framework's default error handling (sending the `executionError` message and logging) still runs regardless.

### Ordering

Global interceptors implement `Ordered`. Lower `getOrder()` values execute first in the `before` phase. The framework sorts interceptors by order, then by class name as a tiebreaker.

## Annotation-driven interceptors

Annotation interceptors bind to specific commands through custom annotations. Instead of running on every command, they only apply to methods (or classes) that carry the annotation.

### Declaring a custom interceptor annotation

Three pieces are needed: the annotation, the interceptor bean, and the `@CommandInterceptedBy` binding.

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.METHOD, ElementType.TYPE})
@CommandInterceptedBy(RequireConfirmationInterceptor.class)
public @interface RequireConfirmation {
    String message() default "Are you sure?";
    int timeoutSeconds() default 30;
}
```

```java
@Component
public class RequireConfirmationInterceptor implements CommandAnnotationInterceptor<RequireConfirmation> {

    private final Map<UUID, PendingConfirmation> pending = new ConcurrentHashMap<>();

    @Override
    public void validate(RequireConfirmation annotation, Context context, CommandInvocationPlan invocation) {
        if (annotation.timeoutSeconds() <= 0) {
            throw new IllegalArgumentException("timeoutSeconds must be positive");
        }
    }

    @Override
    public CommandExecutionDecision before(
            RequireConfirmation annotation,
            CommandExecutionContext context,
            CommandInvocationPlan invocation) {
        Optional<Player> player = context.getSender().unwrap(Player.class);
        if (!player.isPresent()) return CommandExecutionDecision.continueExecution();

        UUID uuid = player.get().getUniqueId();
        PendingConfirmation confirmation = pending.remove(uuid);
        if (confirmation != null && !confirmation.isExpired()) {
            return CommandExecutionDecision.continueExecution();
        }

        pending.put(uuid, new PendingConfirmation(annotation.timeoutSeconds()));
        context.sendMessage(annotation.message() + " Run the command again to confirm.");
        return CommandExecutionDecision.stopExecution();
    }
}
```

Now apply the annotation to any command method:

```java
@Command("delete <player>")
@RequireConfirmation(message = "This will delete all player data!", timeoutSeconds = 10)
public void deletePlayerData(@Sender Player sender, OfflinePlayer target) { ... }
```

### The `validate()` hook

`validate()` runs once at startup during command compilation, not at runtime. Use it to catch configuration errors early. If `@RequireConfirmation(timeoutSeconds = -1)` is used, the server fails to start rather than silently misbehaving.

### `before()`, `after()`, `onError()`

These work identically to the global interceptor hooks, except they receive the annotation instance as the first parameter. This lets the interceptor read annotation values to customize behavior per-command.

## Execution order

Understanding the execution order is critical when combining multiple interceptors.

### `before` phase -- forward order

Global and annotation interceptors are merged into a single list and sorted together, purely by `getOrder()` value, then bean class name, then annotation type name as tiebreakers. There is no global-before-annotation grouping: a global interceptor with a higher order runs after an annotation interceptor with a lower order, and an annotation interceptor with a lower order runs before the globals.

If any interceptor returns `stopExecution()`, execution halts immediately. No further `before` hooks run, no argument binding happens, and the handler method is never invoked.

### `after` phase -- reverse order

After successful execution, `after` hooks run in the **reverse** of the `before` order. The last interceptor whose `before` succeeded runs its `after` first.

If an `after` hook throws, the exception is captured but the remaining `after` hooks still run. This prevents one interceptor's cleanup failure from blocking another's. If multiple `after` hooks fail, the secondary failures are added as suppressed exceptions.

### `onError` phase -- reverse on engaged only

When the handler method throws, `onError` runs in reverse on the **engaged** interceptors only -- those whose `before` returned `continueExecution()`. If an interceptor's `before` was never called (because a prior interceptor stopped execution), its `onError` is never called either.

Here is the flow visualized:

```
Interceptor A (before) → Interceptor B (before) → Interceptor C (before)
                                                         ↓
                                                    Handler executes
                                                         ↓
Interceptor A (after) ← Interceptor B (after) ← Interceptor C (after)
```

On error:

```
Interceptor A (before) → Interceptor B (before) → Handler throws
                                                         ↓
Interceptor A (onError) ← Interceptor B (onError)
```

Interceptor C was never engaged, so its `onError` is not called.

## Scoping rules for annotation interceptors

Annotation interceptors follow a "nearest scope wins" rule when the same annotation appears at multiple levels of the handler hierarchy.

```java
@CommandHandler
@RootCommand("admin")
@Cooldown(time = "30s")
public class AdminCommand {

    @Command("info")
    public void info(@Sender Player player) { ... }

    @Command("reset")
    @Cooldown(time = "5m")
    public void reset(@Sender Player player) { ... }

    @Command("settings")
    @Cooldown(time = "10s")
    public static class SettingsGroup {

        @Command("set <key> <value>")
        public void set(@Sender Player player, String key, String value) { ... }

        @Command("clear")
        @Cooldown(time = "1s")
        public void clear(@Sender Player player) { ... }
    }
}
```

- `/admin info` uses the 30s cooldown from the root class.
- `/admin reset` uses the 5m cooldown from the method -- nearest scope wins.
- `/admin settings set` uses the 10s cooldown from the nested class.
- `/admin settings clear` uses the 1s cooldown from the method, overriding the nested class's 10s.

The resolution order is: method annotation > enclosing nested class annotation > root handler class annotation.

## Restrictions

**A bean must not implement both `CommandInterceptor` and `CommandAnnotationInterceptor`.** The framework rejects this at startup with a clear error. The two roles have fundamentally different dispatch semantics -- global interceptors receive no annotation context, and annotation interceptors require an annotation binding. Combining them on one bean would create ambiguity about which hooks to invoke and when.

If you need both global and annotation-driven behavior, implement them as two separate beans.
