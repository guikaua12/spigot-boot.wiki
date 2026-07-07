# Text Customization

```java
@Bean
public CommandReplacementRegistryCustomizer permissionReplacements() {
    return registry -> {
        registry.register("admin.permission", "myplugin.admin");
        registry.register("mod.permission", "myplugin.moderator");
    };
}
```

```java
@Command("reset <player>")
@Permission("%admin.permission%")
public void reset(@Sender Player sender, Player target) { ... }
```

The `@Permission` value `"%admin.permission%"` is resolved to `"myplugin.admin"` before the command is compiled. This lets you centralize permission strings, command paths, descriptions, and usage text -- changing one registration changes every annotation that references it.

## Why?

Hardcoding strings in annotations works until it does not. When the same permission appears in twelve `@Permission` annotations, renaming it means editing twelve files. When command paths need to be configurable, annotations are immutable at runtime. The text customization system provides three progressively powerful mechanisms to decouple annotation values from their final resolved form: replacements, text resolvers, and the config bridge.

## Replacements (`%key%`)

The simplest mechanism. `CommandReplacementRegistry` maps string keys to values. During compilation, any `%key%` token in command paths, aliases, descriptions, usages, and permissions is replaced with the registered value.

### Static replacements

```java
registry.register("root", "myplugin");
```

```java
@RootCommand("%root%")
```

Resolves to `@RootCommand("myplugin")`.

### Dynamic replacements

```java
registry.register("version", () -> pluginMeta.getVersion());
```

Dynamic values use a `Supplier<String>`. In `DefaultCommandReplacementRegistry` (the runtime implementation), the supplier is stored, not evaluated, when `register()` is called; it is invoked lazily on each `replace()` call, so it re-evaluates per resolution and reflects values that change after registration. This is appropriate for values that are known at startup but not known at registration time, as well as values that change later. (The plain `CommandReplacementRegistry` interface default method would evaluate the supplier eagerly once, but `DefaultCommandReplacementRegistry` overrides that path for lazy evaluation.)

### Cascade resolution

Replacement values can themselves contain `%key%` tokens, which are resolved recursively.

```java
registry.register("base", "myplugin");
registry.register("admin.perm", "%base%.admin");
```

`%admin.perm%` resolves to `myplugin.admin`. The replacement registry resolves nested tokens until no more `%key%` patterns remain.

### Cycle detection

If replacements form a cycle (`%a%` contains `%b%`, `%b%` contains `%a%`), the registry throws an `IllegalStateException` during resolution with a descriptive error message. Cycles are detected per resolution call using a stack-based approach.

### Token format

The token pattern is `%([A-Za-z0-9_.-]+)%`. Keys can contain letters, digits, underscores, dots, and hyphens. Unrecognized tokens (those not registered in the registry) are left as-is in the output.

### Registering via `CommandReplacementRegistryCustomizer`

The recommended way to register replacements is through a `CommandReplacementRegistryCustomizer` bean, typically from a `@Configuration` class. Customizers are sorted by `Ordered` before being applied.

```java
@Bean
public CommandReplacementRegistryCustomizer myReplacements() {
    return registry -> {
        registry.register("prefix", "myplugin");
        registry.register("admin", "%prefix%.admin");
        registry.register("mod", "%prefix%.mod");
    };
}
```

The Bukkit adapter also registers a built-in replacement for the plugin name, so `%plugin%`-style references to the plugin name work out of the box.

## Text resolvers (`CommandTextResolverChain`)

Text resolvers are a more powerful mechanism that runs after replacement. While replacements are simple key-value substitutions, text resolvers receive the full resolution context and can transform values based on the handler class, method, and target type.

### The resolver interface

```java
@FunctionalInterface
public interface CommandTextResolver {
    String resolve(CommandTextResolutionContext context, String value);
}
```

The `CommandTextResolutionContext` provides:

- `getHandlerType()` -- the handler class
- `getMethod()` -- the annotated method (null for root-level targets)
- `getTargetType()` -- what kind of value is being resolved
- `getValue()` -- the current value after replacement

### Target types

| Target type | What it resolves |
|---|---|
| `ROOT_PATH` | `@RootCommand.value()` |
| `ROOT_DESCRIPTION` | `@RootCommand.description()` |
| `ROOT_USAGE` | `@RootCommand.usage()` |
| `COMMAND_PATH` | `@Command.value()` |
| `COMMAND_DESCRIPTION` | `@Command.description()` |
| `COMMAND_USAGE` | `@Command.usage()` |
| `COMMAND_PERMISSION` | `@Permission.value()` |

### Ordering

Text resolvers in the `CommandTextResolverChain` are ordered by `Ordered.getOrder()`. Each resolver receives the output of the previous one, creating a pipeline. Lower order values run first.

### Writing a custom text resolver

```java
@Component
public class PluginPrefixTextResolver implements CommandTextResolver, Ordered {

    private final BootPlugin plugin;

    @Inject
    public PluginPrefixTextResolver(BootPlugin plugin) {
        this.plugin = plugin;
    }

    @Override
    public String resolve(CommandTextResolutionContext context, String value) {
        if (context.getTargetType() == CommandTextResolutionContext.TargetType.COMMAND_PERMISSION) {
            return plugin.getName().toLowerCase() + "." + value;
        }
        return value;
    }

    @Override
    public int getOrder() {
        return 100;
    }
}
```

This resolver automatically prefixes all permission strings with the plugin name. A `@Permission("admin.ban")` becomes `myplugin.admin.ban` without any explicit replacement registration.

## Config bridge (`${configName:path}`)

The optional `spigot-boot-commands-config-spigot` module adds a text resolver that reads values from Spigot Boot config files using `${configName:path.to.value}` syntax.

### Installation

```xml
<dependency>
    <groupId>tech.guilhermekaua.spigot-boot</groupId>
    <artifactId>spigot-boot-commands-config-spigot</artifactId>
    <version>${spigot-boot.version}</version>
</dependency>
```

This module is auto-discovered. No additional configuration is needed.

### Usage

```java
@Command("coin ${main:commands.coinSet} <player>")
public void setCoin(@Sender Player sender, Player target) { ... }
```

At compile time, `${main:commands.coinSet}` is replaced with the value at path `commands.coinSet` in the config file named `main`. The config value must be a scalar (string, number, boolean) -- maps and lists are rejected.

### Without the module

If `spigot-boot-commands-config-spigot` is not on the classpath, `${...}` tokens are treated as literal text. This is by design -- the config bridge is entirely opt-in, and its absence does not cause errors.

### The `ConfigBackedCommandTextResolver`

This resolver uses Spigot Boot's `ConfigManager` and `ConfigReferenceParser` to resolve `${...}` expressions. It supports nested resolution with cycle detection -- a config value can reference another config value, but circular references throw an `IllegalStateException`.

Resolved values are validated: null, virtual nodes, and non-scalar values (maps, lists) are rejected with descriptive error messages that include the annotation location for debugging.

## When to use which mechanism

| Mechanism | Best for | Limitations |
|---|---|---|
| **Replacements** (`%key%`) | Shared constants: permission prefixes, command names, version strings | No context awareness. Resolved once at startup. |
| **Text resolvers** | Context-dependent transformations: auto-prefixing, conditional rewriting | Runs on every text value. Must handle all target types. |
| **Config bridge** (`${...}`) | Server-specific configuration: command labels, descriptions that admins can change | Requires `spigot-boot-commands-config-spigot`. Config must be loaded before commands compile. |

If you just need to avoid repeating a string, use replacements. If you need logic that varies by handler or target type, use a text resolver. If you need server operators to change values without rebuilding the plugin, use the config bridge.
