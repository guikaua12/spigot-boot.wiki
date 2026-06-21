# Resolver Messages

```java
@Component
public class MyResolverMessages implements CommandMessageSource {

    @Override
    public String resolveTemplate(CommandExecutionContext context, CommandMessageKey key) {
        if (key == SpigotCommandMessages.PLAYER_NOT_FOUND) {
            return "&cNo online player called '{input}'.";
        }
        if (key == CoreCommandMessages.NUMBER_INVALID) {
            return "&c'{input}' is not a number, silly.";
        }
        return null; // every other key keeps its English default
    }
}
```

Register that one bean and the two messages change everywhere. When a sender runs `/pay ghost 100` and no player named `ghost` is online, the `Player` resolver raises `CommandMessageException.of(SpigotCommandMessages.PLAYER_NOT_FOUND).with("input", "ghost")`, and the dispatcher renders it through your `resolveTemplate`, filling `{input}` with `ghost`. When they type `/pay Steve lots` and `lots` is not a number, the numeric resolver raises `CoreCommandMessages.NUMBER_INVALID` and your second template is used. Every key you return `null` for keeps the framework's built-in English text. No per-resolver glue, no edits to framework code, one bean.

## Why?

Before this, a failing argument resolver produced exactly one message for every type and every reason. A resolver threw an exception, [`CommandParameterBinder`](Commands_ArgumentResolutionExplained) caught it, wrapped it as a binding failure, and the dispatcher rendered the generic `CommandMessages.invalidArgumentValue` text: `Invalid value 'ghost' for argument: target`. The resolver's own message survived only as the (never-shown) exception cause. You could replace the whole [`CommandMessages`](Commands_MessagesExplained) bean, but that still gave you a single `invalidArgumentValue` string. It could not tell "no such player" from "ambiguous name", and it received none of the resolver's context like the match count.

Keyed resolver messages fix that. A resolver signals a *specific* failure (`player.not-found` versus `player.ambiguous`) carrying named placeholders and a default English template. A downstream overrides any key it wants and leaves the rest alone. The whole thing is opt-in: a resolver that throws an ordinary exception still routes through `invalidArgumentValue` exactly as before, so nothing about custom resolvers you already wrote changes until you choose to migrate them.

## How?

Three small types carry the feature, and they map one-to-one onto the three things the framework needs to know: what failed, what the default text is, and how you override it.

A `CommandMessageKey` is a stable, discoverable identifier for one failure reason. It is an interface so keys are open for extension, but in practice every key is an enum constant:

```java
public interface CommandMessageKey {
    String id();                  // "player.not-found"
    String defaultTemplate();     // "No player named '{input}' is online."
    List<String> placeholders();  // ["input"]
}
```

A `CommandMessageException` is what a resolver throws to raise a keyed failure. It is an immutable bag of a key plus placeholder values, built fluently:

```java
throw CommandMessageException.of(SpigotCommandMessages.PLAYER_AMBIGUOUS)
        .with("input", input)
        .with("count", matches.size());
```

`of(key)` requires a non-null key; `with(name, value)` is chainable, takes any `Object` value (rendered later via `String.valueOf`, so a `null` value becomes the text `null`), and returns the same exception. `getKey()` and `getPlaceholders()` expose what was bound, and `getMessage()` returns the interpolated *default* template so stack traces and logs stay readable even though the player sees the rendered version.

A `CommandMessageSource` is the customization point, the bean you implement:

```java
public interface CommandMessageSource {
    String resolveTemplate(CommandExecutionContext context, CommandMessageKey key);
}
```

Return the template string to use for `key`, or `null` to fall through to `key.defaultTemplate()`. The `context` is handed to you so you can branch on the sender, which leaves room for per-player locale selection without any framework change. The framework itself never inspects it.

When a resolver throws a `CommandMessageException`, the pipeline routes it straight to the renderer instead of wrapping it as a generic binding failure. [`CommandParameterBinder`](Commands_ArgumentResolutionExplained) rethrows it untouched, and `CommandDispatcher` catches it next to its binding-exception handler: it notifies the [interceptor](Commands_InterceptorsExplained) chain's `onError` hook, then sends `messageRenderer.render(context, exception)`. The renderer asks the active `CommandMessageSource` for a template, falls back to the key's default when the source returns `null`, and interpolates the placeholders.

## The built-in keys

The framework's own resolvers raise keyed failures, and their keys live in two enums so the full set is one autocomplete away. The platform-agnostic ones in module `commands`:

```java
public enum CoreCommandMessages implements CommandMessageKey {
    BOOLEAN_INVALID ("boolean.invalid", "'{input}' is not a valid true/false value.",        "input"),
    NUMBER_INVALID  ("number.invalid",  "'{input}' is not a valid number.",                  "input"),
    ENUM_INVALID    ("enum.invalid",    "'{input}' is not a valid option. Valid: {options}.", "input", "options"),
    UUID_INVALID    ("uuid.invalid",    "'{input}' is not a valid UUID.",                    "input");
    // ...
}
```

`BOOLEAN_INVALID` fires when a `boolean`/`Boolean` argument is none of `true`/`yes`/`on`/`false`/`no`/`off`. `NUMBER_INVALID` fires for any numeric type whose token fails to parse. `ENUM_INVALID` fires when an enum argument matches no constant; its `{options}` placeholder is the comma-separated list of valid constant names, the same set the resolver offers for [tab completion](Commands_TabCompletionExplained). `UUID_INVALID` fires when `UUID.fromString` rejects the token. The `String` resolver never fails, so it has no key.

The Bukkit resolvers in module `commands-spigot` add their own enum:

```java
public enum SpigotCommandMessages implements CommandMessageKey {
    PLAYER_NOT_FOUND  ("player.not-found",          "No player named '{input}' is online.", "input"),
    PLAYER_AMBIGUOUS  ("player.ambiguous",          "'{input}' matches {count} players.",   "input", "count"),
    WORLD_NOT_FOUND   ("world.not-found",           "World '{input}' does not exist.",      "input"),
    OFFLINE_NOT_FOUND ("offline-player.not-found",  "Never seen a player named '{input}'.", "input");
    // ...
}
```

The `Player` resolver raises `PLAYER_NOT_FOUND` when nothing matches and `PLAYER_AMBIGUOUS` (with `{count}`) when a fuzzy match hits several online players, the `World` resolver raises `WORLD_NOT_FOUND`, and the `OfflinePlayer` resolver raises `OFFLINE_NOT_FOUND`. See [Argument Resolution](Commands_ArgumentResolutionExplained) for how those resolvers find their values in the first place.

Because the keys are plain enum constants with Javadoc, you discover the whole catalog by typing `CoreCommandMessages.` or `SpigotCommandMessages.` in your IDE. There is no key registry to consult and no startup log listing them; the design deliberately rejects that noise.

## Writing the source

The `resolveTemplate` method is dispatched once per failure, so a `switch` over the key you care about is the natural shape. Group by enum, ignore the rest:

```java
@Component
public class PortugueseResolverMessages implements CommandMessageSource {

    @Override
    public String resolveTemplate(CommandExecutionContext context, CommandMessageKey key) {
        if (key instanceof SpigotCommandMessages) {
            switch ((SpigotCommandMessages) key) {
                case PLAYER_NOT_FOUND: return "&cO jogador '{input}' nao esta online.";
                case PLAYER_AMBIGUOUS: return "&e'{input}' corresponde a {count} jogadores.";
                default: break;
            }
        }
        return null; // any unhandled key keeps its default template
    }
}
```

The same bean overrides core keys (`CoreCommandMessages.NUMBER_INVALID`) and Spigot keys side by side. Templates are raw strings; the framework does nothing to them beyond placeholder interpolation, so whatever your platform's `sendMessage` does with `&c` or MiniMessage today is unchanged. Interpolation is literal `{name}` replacement: a placeholder with no bound value is left in the text verbatim, which is documented behavior rather than a bug, so a typo like `{inptu}` ships to the player as `{inptu}`.

The bean is resolved exactly like [`CommandMessages`](Commands_MessagesExplained): if you register none, a no-op source is used and every key falls back to its default; if you register exactly one, it wins; if you register several, exactly one must be marked `@Primary` or the framework throws an `IllegalStateException`. There is no requirement to extend a base class, because the SPI has a single method and a `null` return already means "use the default".

## Enumerating keys at runtime

When you want every key registered across all resolvers (to generate a starter config, build an admin screen, or validate a translation file), inject the opt-in `CommandMessageCatalog`:

```java
@Component
public class MessageKeyDump {

    public MessageKeyDump(CommandMessageCatalog catalog) {
        for (CommandMessageKey key : catalog.all()) {
            System.out.println(key.id() + " -> " + key.defaultTemplate());
        }
        catalog.find("player.not-found")
                .ifPresent(key -> System.out.println("placeholders: " + key.placeholders()));
    }
}
```

`all()` returns an unmodifiable view of every key declared by the registered resolvers, and `find(id)` looks one up by its string id. The catalog logs nothing on its own; injecting it is the only way it does anything. It aggregates keys by reading `CommandArgumentResolver.messageKeys()` from the [resolver registry](Commands_ArgumentResolutionExplained) rather than from an injected resolver list, because the framework's built-in resolvers are registered inside the registry and are absent from the bean list; building the catalog from the bean list would silently miss every `CoreCommandMessages` key.

## Keyed messages from your own resolvers

Your custom resolvers opt in the same way the built-ins do. Define an enum implementing `CommandMessageKey`, throw `CommandMessageException` from `resolve`, and declare the keys from `messageKeys()` so they appear in the catalog:

```java
public enum WarpMessages implements CommandMessageKey {
    WARP_NOT_FOUND("warp.not-found", "No warp named '{input}'.", "input");

    private final String id, defaultTemplate;
    private final List<String> placeholders;
    WarpMessages(String id, String defaultTemplate, String... placeholders) {
        this.id = id;
        this.defaultTemplate = defaultTemplate;
        this.placeholders = Collections.unmodifiableList(Arrays.asList(placeholders));
    }
    public String id() { return id; }
    public String defaultTemplate() { return defaultTemplate; }
    public List<String> placeholders() { return placeholders; }
}
```

```java
@Component
public class WarpArgumentResolver implements CommandArgumentResolver<Warp> {

    private final WarpService warps;

    public WarpArgumentResolver(WarpService warps) {
        this.warps = warps;
    }

    @Override
    public boolean supports(CommandParameterMetadata parameter) {
        return parameter.getValueType() == Warp.class;
    }

    @Override
    public Warp resolve(CommandExecutionContext context, CommandParameterMetadata parameter, String input) {
        Warp warp = warps.find(input);
        if (warp == null) {
            throw CommandMessageException.of(WarpMessages.WARP_NOT_FOUND).with("input", input);
        }
        return warp;
    }

    @Override
    public Collection<CommandMessageKey> messageKeys() {
        return Collections.singletonList(WarpMessages.WARP_NOT_FOUND);
    }
}
```

`messageKeys()` is optional and defaults to empty; it feeds the catalog only and has no effect on rendering. A resolver that keeps throwing ordinary exceptions stays on the generic `invalidArgumentValue` path, so migrating is entirely your call, key by key.

## Where this sits relative to `CommandMessages`

The two systems are complementary, not redundant. [`CommandMessages`](Commands_MessagesExplained) owns the fixed set of framework feedback strings (no permission, on cooldown, missing argument, sender mismatch, unknown subcommand, usage, execution error) plus the generic `invalidArgumentValue` fallback. `CommandMessageSource` owns the per-reason, placeholder-bearing failures that argument resolvers raise. `invalidArgumentValue` is still the catch-all for any resolver that throws a non-keyed exception. Because the built-in resolvers now opt into keyed messages, their default output changed: a bad integer was `Invalid value 'oops' for argument: amount` and is now `'oops' is not a valid number.`, and an unknown player was `Invalid value 'x' for argument: target` and is now `No player named 'x' is online.`. That behavior change and its edges are covered in [Sharp Edges and Tips](Commands_CommandsSharpEdgesAndTips).
