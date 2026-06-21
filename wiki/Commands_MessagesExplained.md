# Messages

```java
@Primary
@Component
public class CustomCommandMessages extends DefaultCommandMessages {

    @Override
    public String noPermission(CommandExecutionContext context, String permission) {
        return "&cYou don't have access to this command.";
    }

    @Override
    public String onCooldown(CommandExecutionContext context, Duration remaining) {
        return "&ePlease wait &6" + remaining.getSeconds() + "s &ebefore using this again.";
    }
}
```

Register a `@Primary` bean extending `DefaultCommandMessages`, override the methods you care about, and every error and feedback message in the command system changes to match.

`CommandMessages` covers the fixed framework feedback strings: missing arguments, permission denials, cooldowns, usage hints, and the rest. Per-reason argument-resolver failures (telling "no such player" apart from "ambiguous name", with their own placeholders) are customized through a separate, focused SPI documented in [Resolver Messages](Commands_ResolverMessagesExplained). The `invalidArgumentValue` method below remains the generic fallback for any resolver that does not opt into a keyed message.

## Why?

Every server has its own voice. Some use color codes, some use MiniMessage, some speak Portuguese. The framework does not hardcode any user-facing text -- it routes every message through the `CommandMessages` interface, and you control the implementation.

## How?

The `CommandMessages` interface defines one method for each kind of feedback the framework can produce. `DefaultCommandMessages` provides English defaults for all of them. You override only what you need.

### The `@Primary` pattern

The framework resolves the active `CommandMessages` implementation through `CommandMessagesProvider`. The resolution logic is simple:

1. If no custom `CommandMessages` beans are registered, the built-in `DefaultCommandMessages` is used.
2. If exactly one custom bean is registered, it is used.
3. If multiple custom beans are registered, exactly one must be marked `@Primary`. Otherwise, an `IllegalStateException` is thrown at startup.

We strongly recommend extending `DefaultCommandMessages` rather than implementing `CommandMessages` directly. This way, any new message methods added in future versions will automatically fall back to sensible defaults rather than requiring you to implement them.

## Message reference

| Method | When it fires | Default text |
|---|---|---|
| `missingRequiredArgument(context, parameter)` | A required argument was not provided | `"Missing required argument: <paramName>"` |
| `invalidArgumentValue(context, parameter, input)` | A non-keyed argument resolver failed (the generic fallback -- see [Resolver Messages](Commands_ResolverMessagesExplained)) | `"Invalid value '<input>' for argument: <paramName>"` |
| `noPermission(context, permission)` | Sender lacks the `@Permission` required by the route | `"You do not have permission to use this command."` |
| `senderTypeMismatch(context, expectedType)` | Sender type doesn't match parameter (e.g., console running a `Player`-only command) | `"Only <Type> may use this command."` |
| `unknownSubcommand(context)` | No route matched and no `@CatchUnknown` handler exists | `"Unknown subcommand."` |
| `usage(context, usage)` | Sent after certain error messages to show usage hints | `"Usage: <usage>"` |
| `executionError(context, throwable)` | The handler method threw an unhandled exception | `"An internal error occurred while executing this command."` |
| `onCooldown(context, remaining)` | Sender hit an active cooldown | Remaining time in seconds or milliseconds |

### When messages are sent

Messages are resolved and sent per execution. The `CommandExecutionContext` is available in every message method, so you can incorporate dynamic information:

```java
@Override
public String noPermission(CommandExecutionContext context, String permission) {
    return "Sorry " + context.getSender().getName() + ", you need the '"
            + permission + "' permission for this.";
}
```

### Usage messages

The `usage()` message is sent as a follow-up after `unknownSubcommand()` and `missingRequiredArgument()`, but only when the matched route has a non-empty usage string configured via `@Command(usage = "...")` or `@RootCommand(usage = "...")`. If no usage string is declared, only the primary error message is sent.

### Error messages

The `executionError()` method receives the thrown `Throwable`. The default implementation ignores it and returns a generic message -- the actual exception is logged at `SEVERE` level by the `CommandDispatcher`. You can override this to include debug information in development environments:

```java
@Override
public String executionError(CommandExecutionContext context, Throwable throwable) {
    if (isDevMode()) {
        return "Error: " + throwable.getClass().getSimpleName() + ": " + throwable.getMessage();
    }
    return super.executionError(context, throwable);
}
```

### Cooldown messages

The `onCooldown()` method receives a `Duration` representing the remaining cooldown time. The default implementation formats it as seconds when the remaining time is at least one second, and as milliseconds otherwise. A `null` duration is treated as zero.

## Null and blank message handling

If any message method returns `null` or a blank string, `CommandExecutionContext.sendMessage()` silently ignores it. This means you can suppress specific messages by returning `null`:

```java
@Override
public String usage(CommandExecutionContext context, String usage) {
    return null; // Never show usage hints
}
```
