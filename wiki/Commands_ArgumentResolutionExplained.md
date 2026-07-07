# Argument Resolution

```java
@Command("transfer <target> <amount> [memo]")
public void transfer(
        @Sender Player sender,
        Player target,
        int amount,
        @DefaultValue("No memo") String memo,
        EconomyService economyService) {
    economyService.transfer(sender, target, amount, memo);
    sender.sendMessage("Sent " + amount + " to " + target.getName() + ": " + memo);
}
```

Five parameters, four different resolution strategies. `sender` is injected as the command sender. `target` and `amount` are parsed from input tokens using argument resolvers. `memo` falls back to `"No memo"` when omitted. `economyService` is resolved from the DI container. The framework figures all of this out from the parameter types, annotations, and the command pattern -- you just declare what you need.

## Why?

Manually parsing `String[] args` into typed values is the most tedious part of writing Bukkit commands. Every handler ends up with the same boilerplate: null checks, `parseInt` with try-catch, `Bukkit.getPlayer` with not-found handling, index bounds checking. Spigot Boot Commands eliminates all of it by resolving parameters declaratively, the same way the core container resolves constructor dependencies.

## The four parameter roles

Every method parameter is assigned exactly one `CommandParameterRole` during compilation. The role determines how the parameter's value is obtained at runtime.

### `PARSED`

The parameter is bound to an input token from the command pattern. The raw string input is passed through a `CommandArgumentResolver` to produce the typed value.

```java
@Command("give <amount>")
public void give(@Sender Player player, int amount) { ... }
```

`amount` is `PARSED` -- it comes from the sender's input and is resolved by the built-in `int` resolver.

### `SENDER`

The parameter receives the command sender, unwrapped to the declared type. Assigned automatically when a parameter is annotated with `@Sender`, or when the parameter type is recognized as a sender-compatible type by the `CommandPlatformSupport`.

```java
@Command("ping")
public void ping(@Sender Player player) { ... }
```

If the actual sender is not assignable to the declared type (for example, a console sender for a `Player` parameter), the framework sends the `CommandMessages.senderTypeMismatch()` response and aborts execution.

### `CONTEXT`

The parameter receives the `CommandExecutionContext` for the current invocation. Assigned automatically when the parameter type is `CommandExecutionContext`.

```java
@Command("info")
public void info(CommandExecutionContext context) {
    context.sendMessage("Label: " + context.getCommandLabel());
    context.sendMessage("Input: " + context.getInput());
}
```

The context provides access to the sender, the raw input, parsed arguments, the command label, usage string, and the DI container.

### `INJECTED`

Any parameter whose type is not a sender type, not `CommandExecutionContext`, and not matched to a pattern token is resolved from the DI container, exactly like constructor injection in regular beans.

```java
@Command("stats")
public void stats(@Sender Player player, StatsService statsService) {
    player.sendMessage(statsService.format(player));
}
```

`StatsService` is resolved as a bean. This is a natural extension of Spigot Boot's DI model -- your command methods can depend on any registered bean without storing it as a field.

## `@Sender`

Explicitly marks a parameter as the command sender. While sender-type auto-detection works for common Bukkit types like `Player` and `CommandSender`, using `@Sender` makes the intent unambiguous and is the recommended practice.

```java
@DefaultCommand
public void run(@Sender CommandSender sender) { ... }
```

If the actual sender cannot be unwrapped to the declared type, the framework sends the configured `senderTypeMismatch` message. For `Player`-typed parameters, this means console executions are cleanly rejected.

## `@Name`

Overrides the parameter name used for pattern matching and error messages. By default, the framework uses the Java parameter name (which requires compiling with `-parameters` or using a bytecode-reading strategy). `@Name` removes this compiler dependency.

```java
@Command("set <player-name>")
public void setName(@Sender Player sender, @Name("player-name") Player target) { ... }
```

We recommend using `@Name` whenever the pattern token name contains hyphens or differs from the Java parameter name.

## `@DefaultValue`

Provides a fallback string for optional parameters. When the sender omits the argument, the default value string is passed through the same argument resolver as if the sender had typed it.

```java
@Command("warp [destination]")
public void warp(@Sender Player player, @DefaultValue("spawn") String destination) { ... }
```

Typing `/root warp` resolves `destination` to `"spawn"`. Typing `/root warp nether` resolves it to `"nether"`.

The default value is a raw string. It goes through the argument resolver, so `@DefaultValue("10")` on an `int` parameter works as expected.

## `Optional<T>` wrapper

Parameters declared as `Optional<T>` receive `Optional.empty()` when the argument is not provided, and `Optional.of(value)` when it is.

```java
@Command("tp <target> [world]")
public void teleport(@Sender Player sender, Player target, Optional<World> world) {
    World destination = world.orElse(sender.getWorld());
    target.teleport(destination.getSpawnLocation());
}
```

`Optional<T>` and `@DefaultValue` are mutually exclusive approaches to handling optional arguments. Use `Optional<T>` when you want to distinguish between "not provided" and "provided" in code. Use `@DefaultValue` when you want a sensible fallback without branching.

## Built-in argument resolvers

### Platform-agnostic resolvers

These ship with the shared `spigot-boot-commands` module and work on any platform.

| Type | Parsing | Default completion |
|---|---|---|
| `String` | Returns raw input. Supports greedy binding. | None |
| `boolean` / `Boolean` | Case-insensitive: `true`, `yes`, `on` are true; `false`, `no`, `off` are false. Anything else (including `1` and `0`) is rejected. | `["true", "false"]` |
| `int` / `Integer` | `Integer.parseInt()` | None |
| `long` / `Long` | `Long.parseLong()` | None |
| `float` / `Float` | `Float.parseFloat()` | None |
| `double` / `Double` | `Double.parseDouble()` | None |
| Any `Enum` subclass | Case-insensitive match over `getEnumConstants()` comparing `value.name().equalsIgnoreCase(input)` | All constant names, lowercased |
| `UUID` | `UUID.fromString()` | None |

### Bukkit-specific resolvers

These ship with `spigot-boot-commands-spigot` and resolve Bukkit types. All have order `1000`.

| Type | Resolution strategy | Default completion |
|---|---|---|
| `Player` | Exact name match, then fuzzy match via `Bukkit.matchPlayer()`. Rejects ambiguous fuzzy matches. | Online player names, filtered by `canSee()` visibility |
| `OfflinePlayer` | Online exact match first, then `Bukkit.getOfflinePlayer(name)` with existence validation. | Offline player names from a 30s TTL cache, prefix-filtered (no result cap) |
| `World` | `Bukkit.getWorld(name)` | All loaded world names |

The `Player` resolver's fuzzy matching means a sender can type a partial name. If the partial matches exactly one online player, it resolves. If it matches multiple, the resolver rejects with an error rather than guessing.

## Writing a custom argument resolver

Implement `CommandArgumentResolver<T>` with three methods.

```java
@Component
public class DurationArgumentResolver implements CommandArgumentResolver<Duration> {

    @Override
    public boolean supports(CommandParameterMetadata parameter) {
        return parameter.getValueType() == Duration.class;
    }

    @Override
    public Duration resolve(CommandExecutionContext context, CommandParameterMetadata parameter, String input) {
        long millis = Timestring.durationLong(input, "ms");
        return Duration.ofMillis(millis);
    }

    @Override
    public CommandCompletionProvider defaultCompletionProvider() {
        return (context, parameter, input) -> Arrays.asList("10s", "1m", "5m", "1h");
    }
}
```

`supports()` determines which parameter types this resolver handles. `resolve()` parses the raw input string into the target type -- throw any exception to trigger the generic `invalidArgumentValue` message. `defaultCompletionProvider()` is optional and provides tab completions when no explicit `@Completion` is specified on the parameter.

The resolver is a regular `@Component` bean, so it participates in DI and is auto-discovered during scanning.

For a tailored, per-reason failure message instead of the generic fallback -- one a downstream can override with placeholders like `{input}` -- throw a `CommandMessageException` carrying a `CommandMessageKey` and declare those keys from the optional `messageKeys()` method. The built-in resolvers above all do this. See [Resolver Messages](Commands_ResolverMessagesExplained) for the full mechanism.

## `CommandArgumentResolverRegistryCustomizer`

For registering multiple resolvers programmatically rather than through component scanning, provide a `CommandArgumentResolverRegistryCustomizer` bean.

```java
@Bean
public CommandArgumentResolverRegistryCustomizer customResolvers() {
    return registry -> {
        registry.register(new DurationArgumentResolver());
        registry.register(new LocationArgumentResolver());
    };
}
```

## Resolution order

Resolvers are consulted in order determined by the `Ordered` interface. Lower `getOrder()` values run first. When multiple resolvers could handle the same type, the first one whose `supports()` returns `true` wins.

Custom resolvers registered through component scanning or the customizer are checked before the built-in resolvers. This means you can override built-in behavior for any type by registering a resolver with a lower order value.

The `DefaultCommandArgumentResolverRegistry` sorts resolvers by order automatically when resolution is first requested. You do not need to register them in any particular order.
