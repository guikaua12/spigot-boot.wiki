# Cooldowns

```java
@Command("heal")
@Cooldown(time = "30s")
public void heal(@Sender Player player) {
    player.setHealth(player.getMaxHealth());
    player.sendMessage("You have been healed!");
}
```

The `@Cooldown(time = "30s")` annotation prevents a player from running `/root heal` more than once every 30 seconds. No maps, no timestamps, no manual bookkeeping. The cooldown system handles tracking, enforcement, and messaging automatically.

## Why?

Rate-limiting commands is one of the most common requirements for Minecraft servers, and one of the most tedious to implement correctly. You need a data structure keyed by player and command, expiration logic, thread safety, cleanup on disconnect, and user-facing feedback. Spigot Boot Commands provides all of this as a declarative annotation backed by a pluggable policy system.

## Fixed cooldowns

The default `FixedCommandCooldownPolicy` parses the `time` string from `@Cooldown` using the Spigot Boot `Timestring` utility.

### Time string format

| Format | Duration |
|---|---|
| `30s` | 30 seconds |
| `5m` | 5 minutes |
| `1h30m` | 1 hour 30 minutes |
| `2.5d` | 2.5 days |
| `1h 30m 15s` | 1 hour, 30 minutes, 15 seconds |

The parser accepts any combination of `d` (days), `h` (hours), `m` (minutes), `s` (seconds), and `ms` (milliseconds), with optional spaces between units. Decimal values are supported.

## Custom cooldown policies

For cooldowns that depend on runtime state, implement `CommandCooldownPolicy`.

```java
@Component
public class VipCooldownPolicy implements CommandCooldownPolicy {

    @Override
    public void validate(Cooldown annotation, Context context, CommandInvocationPlan invocation) {
        // Called once at startup. Verify that the annotation is configured correctly.
    }

    @Override
    public Duration resolve(Cooldown annotation, CommandExecutionContext context, CommandInvocationPlan invocation) {
        boolean isVip = context.getSender().hasPermission("server.vip");
        return isVip ? Duration.ofSeconds(5) : Duration.ofSeconds(30);
    }
}
```

Reference the policy in the annotation:

```java
@Command("kit")
@Cooldown(time = "30s", policy = VipCooldownPolicy.class)
public void kit(@Sender Player player) { ... }
```

The `time` field is still available to the policy through the `annotation` parameter. You can ignore it entirely in your custom policy, or use it as a base value to modify. The `VipCooldownPolicy` above ignores it and returns hardcoded durations, but you could also read it and apply a multiplier.

### Skipping cooldowns

Return `Duration.ZERO` or a negative duration from `resolve()` to skip the cooldown for that particular execution. This is useful for exemptions based on permissions, game state, or other runtime conditions.

```java
@Override
public Duration resolve(Cooldown annotation, CommandExecutionContext context, CommandInvocationPlan invocation) {
    if (context.getSender().hasPermission("cooldown.bypass")) {
        return Duration.ZERO;
    }
    return Duration.ofMillis(Timestring.durationLong(annotation.time(), "ms"));
}
```

## Cooldown key structure

Each cooldown is tracked under a key with the format:

```
commands:<method generic string>:<sender identity>
```

The method generic string includes the full declaring class and method signature. The sender identity is a UUID for entities and `className:name` for non-entity senders (like the console).

This means:

- **Different senders do not share cooldowns.** Player A's `/heal` cooldown does not affect Player B.
- **Different methods do not share cooldowns.** `/heal` and `/feed` have independent cooldowns, even if they use the same `@Cooldown` annotation values.
- **Aliases share cooldowns.** If `@RootCommand("heal|hp")` maps to the same method, `/heal` and `/hp` share one cooldown because they route to the same method.

## Scoping

`@Cooldown` can be placed on the method, on a nested command group class, or on the root handler class. The nearest scope wins.

```java
@CommandHandler
@RootCommand("admin")
@Cooldown(time = "10s")
public class AdminCommand {

    @Command("ban <player>")
    @Cooldown(time = "5m")
    public void ban(@Sender Player sender, Player target) { ... }

    @Command("info <player>")
    public void info(@Sender Player sender, Player target) { ... }
}
```

- `/admin ban` has a 5-minute cooldown (method-level override).
- `/admin info` has a 10-second cooldown (inherited from the class).

See [Interceptors Explained](Commands_InterceptorsExplained.md#scoping-rules-for-annotation-interceptors) for the full scoping model -- `@Cooldown` follows the same rules as any annotation interceptor.

## Non-consuming semantics

This is a critical design decision that prevents cooldowns from being "wasted" on failed commands.

The cooldown is only consumed -- meaning the timer actually starts counting -- when the handler method executes successfully and the `after` phase completes without error. Specifically:

- **Binding failures do not consume the cooldown.** If the sender provides an invalid argument and the framework sends an error message, the cooldown is not started. The sender can immediately retry with valid input.
- **Handler exceptions do not consume the cooldown.** If the handler method throws, the cooldown is rolled back. The sender is not punished for a server-side bug.
- **After-phase errors do not consume the cooldown.** If a post-execution interceptor fails, the cooldown is rolled back.

The implementation achieves this by tracking cooldowns in two stages: a "pending" stage set during `before`, and an "applied" stage set during `after`. If execution fails for any reason, the `onError` hook clears the pending cooldown from the underlying `CooldownManager`.

## Cooldown messages

When a sender hits an active cooldown, the framework sends the message returned by `CommandMessages.onCooldown(context, remaining)`. The default implementation shows the remaining time in seconds (or milliseconds if under one second).

To customize:

```java
@Primary
@Component
public class CustomMessages extends DefaultCommandMessages {

    @Override
    public String onCooldown(CommandExecutionContext context, Duration remaining) {
        long seconds = remaining.getSeconds();
        return "Slow down! Try again in " + seconds + "s.";
    }
}
```

See [Messages Explained](Commands_MessagesExplained.md) for the full customization model.

## `@Cooldown` is an annotation interceptor

Under the hood, `@Cooldown` is meta-annotated with `@CommandInterceptedBy(CommandCooldownInterceptor.class)`. The `CommandCooldownInterceptor` runs at `Integer.MIN_VALUE` order, making it the first annotation interceptor to execute. This is intentional -- cooldowns should gate execution before any other annotation interceptor does work.

Because it is a standard annotation interceptor, it follows all the same rules documented in [Interceptors Explained](Commands_InterceptorsExplained.md): forward execution in `before`, reverse in `after` and `onError`, and nearest-scope-wins for scoping.
