# Tab Completion

```java
@Command("give <player> <item> [amount]")
public void give(
        @Sender Player sender,
        @Completion("onlinePlayers") Player target,
        Material item,
        @DefaultValue("1") int amount) {
    target.getInventory().addItem(new ItemStack(item, amount));
}
```

When a sender presses Tab after typing `/root give `, they see a list of online player names. After selecting a player and pressing Tab again, they see all `Material` enum constants. No completion registration code, no `onTabComplete` override. The `@Completion("onlinePlayers")` annotation points to a named completion provider, and the `Material` enum gets its completions automatically from the built-in enum resolver.

## Why?

Tab completion is half the usability of a command. Without it, senders have to guess valid inputs, misspell names, and memorize enum values. Spigot Boot Commands integrates completion into the same declarative model as argument resolution, so that adding completions is as simple as adding an annotation or implementing a resolver with a default provider.

## How completion is resolved

For each parameter in a matched route, the framework resolves completions in this order:

1. **Explicit `@Completion` ID** -- if the parameter (or its method) has a `@Completion("id")` annotation, the named provider is looked up in the `CommandCompletionRegistry`.
2. **Resolver default** -- if no explicit completion is specified, the `CommandArgumentResolver` for the parameter type is asked for its `defaultCompletionProvider()`. Many built-in resolvers provide one (booleans, enums, Bukkit types).
3. **Nothing** -- if neither source provides completions, the parameter offers no tab suggestions.

This means `@Completion` is optional for types that already have a resolver with default completions. Enum parameters, boolean parameters, `Player` parameters, and `World` parameters all complete out of the box. You only need `@Completion` when you want to override the default or provide completions for types that don't have a resolver-provided default (like `String` or `int`).

## Built-in named completions

The Bukkit adapter registers four named completion providers through `BukkitCommandCompletionRegistryCustomizer`.

| ID | What it completes | Filtering | Notes |
|---|---|---|---|
| `onlinePlayers` | Online player names | Prefix match (case-insensitive), visibility-aware (`canSee()`) | Hidden players are excluded |
| `offlinePlayers` | Offline player names | Prefix match, max 20 results | 30-second TTL cache to avoid expensive lookups |
| `worlds` | Loaded world names | None | All worlds from `Bukkit.getWorlds()` |
| `materials` | All `Material` enum values | None | Lowercased names |

### Visibility-aware player completion

The `onlinePlayers` completion respects Bukkit's player visibility. If a sender has vanished players hidden via `Player.hidePlayer()`, those players will not appear in their tab completions. This is handled through `Player.canSee()` checks -- when the sender is a `Player`, only visible players are suggested.

### Offline player caching

The `offlinePlayers` completion caches player names with a 30-second TTL to avoid calling `Bukkit.getOfflinePlayers()` on every Tab press. Results are limited to 20 entries to keep the completion popup manageable. This is a deliberate performance trade-off -- the `BukkitOfflinePlayerArgumentResolver` never scans all offline players during resolution itself, it uses targeted lookups.

## Permission-gated completions

Routes that require a permission the sender lacks are entirely excluded from tab completion suggestions. This means senders never see completions for commands they cannot execute.

```java
@Command("ban <player>")
@Permission("mod.ban")
public void ban(@Sender Player sender, Player target) { ... }

@Command("kick <player>")
@Permission("mod.kick")
public void kick(@Sender Player sender, Player target) { ... }
```

A sender without `mod.ban` who presses Tab after `/root ` will see `kick` but not `ban` as a completion. The permission check happens before completion resolution, so no argument completions for gated routes are computed at all.

## Writing a `CommandCompletionProvider`

A completion provider is a functional interface with one method.

```java
CommandCompletionProvider provider = (context, parameter, input) -> {
    return Bukkit.getWorlds().stream()
            .filter(w -> w.getEnvironment() == World.Environment.NORMAL)
            .map(World::getName)
            .collect(Collectors.toList());
};
```

The `context` gives you access to the sender, the DI container, and the raw input. The `parameter` provides metadata about the parameter being completed. The `input` is whatever the sender has typed so far for this argument, which you can use for prefix filtering.

## Registering named completions

Use `CommandCompletionRegistryCustomizer` to register named completion providers that can be referenced by `@Completion("id")`.

```java
@Bean
public CommandCompletionRegistryCustomizer customCompletions() {
    return registry -> {
        registry.register("normalWorlds", (context, parameter, input) ->
            Bukkit.getWorlds().stream()
                .filter(w -> w.getEnvironment() == World.Environment.NORMAL)
                .map(World::getName)
                .collect(Collectors.toList())
        );

        registry.register("gameTypes", (context, parameter, input) ->
            Arrays.asList("survival", "creative", "adventure", "spectator")
        );
    };
}
```

Then reference them in handler methods:

```java
@Command("setworld <world>")
public void setWorld(@Sender Player player, @Completion("normalWorlds") World world) { ... }
```

## Resolver default completions vs. `@Completion`

The `@Completion` annotation always takes precedence over the resolver's `defaultCompletionProvider()`. This lets you use the same argument resolver for type conversion while swapping out the completions.

For example, the `Player` resolver provides online-player completions by default. But if you have a command that should complete from a different source:

```java
@Command("pardon <player>")
public void pardon(@Sender Player sender, @Completion("offlinePlayers") OfflinePlayer target) { ... }
```

Here, `@Completion("offlinePlayers")` overrides the `OfflinePlayer` resolver's default completions with the named `offlinePlayers` provider.

## Completion on methods

`@Completion` can also be placed on the method itself. When placed on a method, it applies to all `PARSED` parameters of that method that do not have their own `@Completion` annotation.

```java
@Command("warp <destination>")
@Completion("warpNames")
public void warp(@Sender Player player, String destination) { ... }
```

This is a convenience for methods with a single parsed parameter, avoiding the need to annotate the parameter directly.
