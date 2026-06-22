# Sharp Edges and Tips

This page collects the non-obvious behaviors, restrictions, and practical tips that save debugging time. If something surprised you, it is probably documented here.

## `@CatchUnknown` is root-scope only

```java
@CommandHandler
@RootCommand("admin")
public class AdminCommand {

    @CatchUnknown
    public void unknownCommand(CommandExecutionContext context) {
        context.sendMessage("Unknown admin command.");
    }
}
```

Placing `@CatchUnknown` inside a nested command group class is rejected at startup. The annotation only works at the root handler level. If you need to handle the default (no-subcommand) invocation within a command group, use `@DefaultCommand` on a method inside the group class instead. `@DefaultCommand` is method-only (`@Target(ElementType.METHOD)`), so it cannot go on the class. The group class itself carries `@Command`, and the introspector requires that type-level `@Command` path for a nested `@DefaultCommand` to be accepted.

## `SpigotBootCommand.getPermission()` returns null

Bukkit's `Command.getPermission()` is intentionally set to `null` on `SpigotBootCommand`. This is not a bug. Bukkit's top-level permission check applies to the entire command label, but Spigot Boot Commands performs per-route permission checking inside the `CommandDispatcher`. This enables different subcommands under the same root to require different permissions.

If you see Bukkit log a "no permission set" warning, this is expected behavior. The actual permission enforcement happens at the route level.

## Label collision detection

`BukkitCommandRegistrar` detects when another plugin has already registered a command with the same label. It throws an `IllegalStateException` in that case, failing startup loudly rather than silently overwriting another plugin's command.

However, re-registration of your own plugin's commands (during reload, for example) is allowed. The registrar tracks which commands it has previously registered and replaces them.

**Tip:** If you get a label collision error, check whether another plugin or even Bukkit itself has registered a command with the same name. Common collisions include `help`, `version`, `reload`, and `plugins`. Use unique prefixes or aliases to avoid this.

## Registration order

`CommandsContextReadyRegistrar` is a `ContextReadyListener` that runs at order `1000`. This means it fires late in the lifecycle, after all beans are instantiated and other lower-order listeners have run. If you have a `ContextReadyListener` that needs to modify command-related beans (like adding completions or replacements), make sure its order is below `1000`.

## Command map reflection

`BukkitCommandMapAccessor` uses reflection to access Bukkit's internal `CommandMap` and `knownCommands` map. It traverses the class hierarchy to handle version compatibility across different Bukkit/Spigot/Paper builds. This is inherently fragile -- if a future server implementation changes the internal structure, the accessor may need updates.

In practice, this has been stable across many Spigot and Paper versions because the `CommandMap` structure has been consistent. But it is something to be aware of when targeting unusual server implementations.

## Offline player resolver does not scan all players

The `BukkitOfflinePlayerArgumentResolver` deliberately avoids calling `Bukkit.getOfflinePlayers()` during resolution. That method loads every player who has ever joined the server, which can be extremely expensive on large servers. Instead, the resolver uses targeted lookups: online player exact match first, then `Bukkit.getOfflinePlayer(name)` with existence validation.

The `offlinePlayers` named completion (registered by `BukkitCommandCompletionRegistryCustomizer`) does not cache anything. It calls `Bukkit.getOfflinePlayers()` on every invocation and caps the result at 20 entries. The 30-second TTL cache lives elsewhere, in the resolver's own `defaultCompletionProvider()`, which refreshes the offline player names every 30 seconds and applies no entry cap. So the named completion is the capped-but-uncached path, and the resolver provider is the cached-but-uncapped path.

## Tab completion respects visibility

The `onlinePlayers` completion provider and the `Player` resolver's default completions both respect `Player.canSee()`. If a player is hidden from the sender (via `Player.hidePlayer()`), they will not appear in tab completions. This prevents vanished staff from being exposed through tab completion.

## Route validation catches ambiguity at startup

The `CommandRouteValidator` detects ambiguous routes -- routes with overlapping token-count ranges that cannot be distinguished by their literal segments -- during startup, not at runtime. This means a player will never encounter a "the server does not know which command you meant" error. If your routes are ambiguous, the server fails to start with a descriptive error naming the conflicting routes.

**Tip:** Ambiguity usually comes from having two routes with the same number of arguments and no distinguishing literal segments. Adding a literal prefix to one of them resolves the conflict.

```java
// Ambiguous: both accept exactly one argument
@Command("<player>")
public void lookupPlayer(Player target) { ... }

@Command("<item>")
public void lookupItem(Material item) { ... }

// Fixed: literal prefixes distinguish them
@Command("player <player>")
public void lookupPlayer(Player target) { ... }

@Command("item <item>")
public void lookupItem(Material item) { ... }
```

## Argument resolver ordering matters

Custom resolvers are checked before built-in resolvers. Among custom resolvers, lower `getOrder()` values are consulted first. If two resolvers both support the same type, the first one wins silently. There is no warning for overlapping resolver coverage.

**Tip:** If your custom resolver is not being used, check its `getOrder()` value. The built-in Bukkit resolvers use order `1000`, so anything below that takes precedence.

## Do not implement both interceptor interfaces

A single bean must not implement both `CommandInterceptor` (global) and `CommandAnnotationInterceptor<A>` (annotation-driven). The framework rejects this at startup. The two roles have fundamentally different dispatch semantics, and combining them would create ambiguity about which hooks receive annotation context and which do not.

If you need both global and per-annotation behavior, create two separate beans.

## Nested static classes are preferred for command groups

When a nested command group does not need access to the enclosing handler's instance fields, declare it `static`. Static nested classes are simpler to instantiate and do not carry a hidden reference to the enclosing instance.

Non-static inner classes are fully supported -- the framework's `NestedCommandHandlerInstantiator` handles the implicit enclosing-instance parameter. But the extra complexity is only worthwhile when you actually need to reference the outer class's state.

```java
// Preferred: static nested class
@Command("settings")
public static class SettingsGroup {
    @Command("set <key> <value>")
    public void set(@Sender Player player, String key, String value) { ... }
}

// Also works: non-static inner class with DI
@Command("settings")
public class SettingsGroup {
    private final ConfigService configService;

    @Inject
    public SettingsGroup(ConfigService configService) {
        this.configService = configService;
    }
}
```

## Greedy arguments must be the last parameter

Only the last `PARSED` parameter of type `String` can be greedy (consuming all remaining input). If a `String` parameter is not last, it consumes exactly one token. This is decided by `CommandParameterRoleResolver.isGreedy()`, which returns true only when the argument segment is the last segment and the parameter value type is `String`, and the resulting flag is applied during matching by the dispatcher (the pattern parser plays no part). There is no annotation to explicitly opt into greedy behavior. It is determined by position and type.

## `@DefaultValue` goes through the resolver

The default value string is not used directly as the parameter value. It is passed through the same `CommandArgumentResolver` as regular input. This means `@DefaultValue("10")` on an `int` parameter works, but `@DefaultValue("ten")` would fail with an `invalidArgumentValue` error at execution time, not at startup.

## Permission checking happens before argument binding

When a route has a `@Permission`, the permission is checked before any argument resolution. This means the sender gets a clean "no permission" message rather than a confusing "missing argument" or "invalid value" message for a command they cannot use anyway. It also means tab completions for gated routes are excluded entirely, as documented in [Tab Completion Explained](Commands_TabCompletionExplained#permission-gated-completions).

## Interceptor `after` failures do not stop other interceptors

If an interceptor's `after()` hook throws an exception, the remaining `after()` hooks still run in reverse order. The primary exception is thrown after all hooks have executed, with secondary exceptions added as suppressed exceptions. This ensures that cleanup logic in other interceptors is never blocked by one interceptor's failure.

## Cooldowns are non-consuming on failure

As documented in [Cooldowns Explained](Commands_CooldownsExplained#non-consuming-semantics), binding failures, handler exceptions, and after-phase errors do not consume the cooldown. The sender can retry immediately. This is a deliberate design choice -- punishing senders for server-side errors or input validation failures would be poor UX.

## Built-in resolver failure messages changed

The built-in argument resolvers now raise keyed messages instead of routing through the generic `invalidArgumentValue`, so their default output is different. A bad integer that used to read `Invalid value 'oops' for argument: amount` now reads `'oops' is not a valid number.`, and an unknown player that used to read `Invalid value 'x' for argument: target` now reads `No player named 'x' is online.`. If you had tests or downstream `CommandMessages.invalidArgumentValue` overrides asserting the old text for these types, move them onto the keyed path described in [Resolver Messages](Commands_ResolverMessagesExplained). Custom resolvers that throw ordinary exceptions are unaffected and still use `invalidArgumentValue`.

## Unbound message placeholders are left verbatim

A `CommandMessageSource` template or a key's default template is interpolated by literal `{name}` replacement. A `{placeholder}` with no value bound on the `CommandMessageException` is left in the output exactly as written. This means a typo like `{inptu}` ships to the player as the literal text `{inptu}` rather than failing or being stripped. Check the key's documented `placeholders()` when writing a template.

## The message catalog reads the registry, not the bean list

`CommandMessageCatalog` aggregates keys from `CommandArgumentResolverRegistry.all()`, not from an injected `List<CommandArgumentResolver<?>>`. This is deliberate: the framework's built-in resolvers are registered inside the registry and never appear as beans, so a catalog built from the bean list would silently omit every `CoreCommandMessages` key. If a key you declared is missing from the catalog, confirm its resolver actually returns it from `messageKeys()` and is registered (via `@Component` or a `CommandArgumentResolverRegistryCustomizer`).

## Multiple `CommandMessageSource` beans need a `@Primary`

Like `CommandMessages`, the active `CommandMessageSource` is resolved by identity from the container. Zero beans yields a no-op source (every key uses its default), one bean wins, and several beans require exactly one marked `@Primary` or the framework throws an `IllegalStateException` at resolution time. There is no merging of multiple sources; pick one bean and branch inside its `resolveTemplate`.

## Not every resolver failure is keyable

A keyed `CommandMessageException` is for bad *user input*. Genuine programming errors must stay ordinary exceptions so they are not dressed up as user-facing messages. The numeric resolver, for example, throws a keyed `NUMBER_INVALID` when a token fails to parse but a plain `IllegalArgumentException` for its internal "unsupported numeric type" branch, which can only happen if a parameter type slips through `supports()`. Keep that distinction in your own resolvers.
