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
| `offlinePlayers` | Offline player names | Prefix match (case-insensitive), max 20 results | Iterates `Bukkit.getOfflinePlayers()` on every Tab press, no cache |
| `worlds` | Loaded world names | None | All worlds from `Bukkit.getWorlds()` |
| `materials` | All `Material` enum values | None | Lowercased names |

### Visibility-aware player completion

The `onlinePlayers` completion respects Bukkit's player visibility. If a sender has vanished players hidden via `Player.hidePlayer()`, those players will not appear in their tab completions. This is handled through `Player.canSee()` checks -- when the sender is a `Player`, only visible players are suggested.

### Offline player completion: two separate providers

There are two distinct offline-player completion sources, and they behave differently. Do not conflate them.

The named `offlinePlayers` provider (registered in `BukkitCommandCompletionRegistryCustomizer`) has no cache. It iterates `Bukkit.getOfflinePlayers()` on every Tab press, does case-insensitive prefix matching against the typed input, and stops once it has collected 20 entries to keep the popup manageable.

The `OfflinePlayer` resolver's default completions are a separate provider, `BukkitOfflinePlayerArgumentResolver.defaultCompletionProvider()`. That one caches all offline-player names with a 30-second TTL (it only re-scans `Bukkit.getOfflinePlayers()` when more than 30 seconds have elapsed since the last refresh), then prefix-filters the cached list. It applies no 20-entry cap. The resolver's own `resolve()` method never scans all offline players, it uses targeted lookups (`Bukkit.getPlayerExact` then `Bukkit.getOfflinePlayer`).

So the 20-result cap belongs to the named `offlinePlayers` provider and the 30-second cache belongs to the resolver default; no single provider has both.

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

`@Completion` can also be placed on the method itself. A method-level `@Completion` holds one or more whitespace-separated completion IDs, and those IDs are mapped positionally onto the command's parsed argument tokens in declaration order: the Nth ID applies to the Nth parsed token. The mapping skips any token whose parameter already carries its own parameter-level `@Completion`, and it only covers tokens while N stays within the number of IDs supplied. It is not a broadcast of one ID to every parsed parameter.

```java
@Command("warp <destination>")
@Completion("warpNames")
public void warp(@Sender Player player, String destination) { ... }
```

With a single ID, only the first parsed token (`destination`) gets the `warpNames` completion. This is the common convenience case: one ID for a method with a single parsed parameter, avoiding the need to annotate the parameter directly.

To complete several tokens, supply several IDs separated by whitespace. The first ID applies to the first parsed token, the second to the second, and so on:

```java
@Command("tp <from> <to>")
@Completion("onlinePlayers onlinePlayers")
public void tp(@Sender CommandSender sender, Player from, Player to) { ... }
```

Any parsed token beyond the number of supplied IDs receives no method-level completion and falls back to the resolver default. So `@Completion("onlinePlayers")` on a two-token method completes only the first token; the second token still relies on its resolver's `defaultCompletionProvider()`.
