# Platform Adapters

```java
@Configuration
public class SpongeCommandsConfiguration {

    @Bean
    public CommandPlatformSupport commandPlatformSupport() {
        return new SpongeCommandPlatformSupport();
    }

    @Bean
    public CommandParameterRoleResolver commandParameterRoleResolver(CommandPlatformSupport platformSupport) {
        return new CommandParameterRoleResolver(platformSupport);
    }

    @Bean
    public CommandInvocationFactory commandInvocationFactory(CommandParameterRoleResolver roleResolver) {
        return new CommandInvocationFactory(roleResolver);
    }
}
```

That is the skeleton of a new platform adapter. The shared `spigot-boot-commands` engine handles annotations, pattern parsing, argument resolution, interceptors, cooldowns, and messages. The adapter provides the bridge between that engine and the platform's native sender, command registration, and type-specific resolvers.

## Why the split exists

The command engine was intentionally split into a platform-agnostic core and platform-specific adapters for three reasons:

1. **Reuse.** A Sponge, Velocity, or Paper adapter can use the same pattern compiler, interceptor chain, cooldown system, and argument resolution pipeline. Only the sender abstraction and command registration differ.

2. **Testability.** Command behavior can be unit-tested without Bukkit mocks. The shared module has zero Bukkit dependencies, so tests run in a plain JVM with fast execution.

3. **Portable libraries.** Shared command interceptors, cooldown policies, argument resolvers, and message implementations can be published as libraries that work on any platform with a Spigot Boot adapter.

## What the shared module provides

The `spigot-boot-commands` module provides everything platform-independent:

- All 12 annotations (`@CommandHandler`, `@RootCommand`, `@Command`, etc.)
- `CommandPatternParser` -- parses pattern strings into segment lists
- `CommandHandlerIntrospector` -- extracts metadata from annotated classes
- `CommandReplacementRegistry` -- resolves `%key%` tokens
- `CommandTextResolverChain` -- ordered text transformation pipeline
- `CommandArgumentResolverRegistry` -- resolver lookup and ordering
- `CommandCompletionRegistry` -- named completion provider registry
- `CommandInterceptorChain` -- global and annotation interceptor execution
- `CommandCooldownInterceptor` -- `@Cooldown` enforcement
- `CommandMessagesProvider` -- message resolution
- `CommandRouteValidator` -- startup validation
- `CommandInvocationExecutor` -- method invocation with interceptor wrapping
- Built-in argument resolvers for `String`, `boolean`, `int`, `long`, `float`, `double`, `Enum`, and `UUID`

Most of these are configured by `CommandsConfiguration` and auto-discovered through the module marker. The exception is `CommandCooldownInterceptor`: because it depends on a platform-supplied `CooldownManager`, it is declared as a `@Bean` in the platform-specific config (`SpigotCommandsConfiguration`), not in the shared `CommandsConfiguration`. The shared config only provides the cooldown policy (`FixedCommandCooldownPolicy`).

## What the adapter must supply

A platform adapter needs to provide these responsibilities:

### 1. `CommandPlatformSupport`

The bridge between the engine's sender abstraction and the platform's native sender type.

```java
public class SpongeCommandPlatformSupport implements CommandPlatformSupport {

    @Override
    public CommandSenderHandle createSender(Object nativeSender) {
        return new SpongeCommandSender((CommandSource) nativeSender);
    }

    @Override
    public boolean isSenderType(Class<?> type) {
        return CommandSource.class.isAssignableFrom(type);
    }
}
```

`createSender()` wraps the platform's native sender object into a `CommandSenderHandle`. `isSenderType()` tells the framework which parameter types should be treated as senders for auto-detection.

### 2. `CommandSenderHandle` implementation

The `CommandSenderHandle` interface has five methods:

```java
public class SpongeCommandSender implements CommandSenderHandle {
    public String getName() { ... }
    public String getIdentity() { ... }
    public boolean hasPermission(String permission) { ... }
    public void sendMessage(String message) { ... }
    public <T> Optional<T> unwrap(Class<T> type) { ... }
}
```

`getIdentity()` returns a unique string for cooldown keying. For entities, this should be the UUID. For non-entity senders, use a stable identifier like `"ConsoleCommandSource:Console"`.

`unwrap()` enables handler code to access the native sender type when needed, while keeping the default execution flow platform-agnostic.

### 3. `CommandParameterRoleResolver`

Resolves the `CommandParameterRole` for each method parameter. The shared `CommandParameterRoleResolver` class handles this generically given a `CommandPlatformSupport`, so most adapters can use it directly as a bean.

### 4. `CommandInvocationFactory`

Creates `CommandInvocationPlan` objects from handler metadata. The shared `CommandInvocationFactory` handles this given a `CommandParameterRoleResolver`. Most adapters use it directly.

### 5. `CommandRouteFactory`

Produces `CompiledRootCommand` objects from introspected metadata. Needs four dependencies: the pattern parser (`CommandPatternParser`), the replacement registry (`CommandReplacementRegistry`), the text resolver chain (`CommandTextResolverChain`), and the invocation factory (`CommandInvocationFactory`). There is no completion-resolver dependency.

### 6. `CommandRootCompiler`

Orchestrates the full compilation pipeline: handler discovery, introspection, route compilation, validation, and interceptor chain validation.

### 7. `CommandDispatcher`

Dispatches incoming commands and tab completions to compiled routes. The shared `CommandDispatcher` handles routing, binding, and execution generically. Most adapters use it directly.

### 8. Platform command registration

The adapter must register compiled commands with the platform's command system. For Bukkit, this is `BukkitCommandRegistrar` using reflection to access the `CommandMap`. Other platforms will have their own registration APIs.

This is the most platform-specific piece. It must:

- Map `CompiledRootCommand` objects to the platform's command representation
- Handle label collision detection
- Support unregistration for shutdown/reload
- Forward `execute` and `tabComplete` calls to the `CommandDispatcher`

### 9. Platform-specific argument resolvers (optional)

The shared module provides resolvers for primitives, `String`, enums, and `UUID`. Platform-specific types like `Player`, `World`, or custom platform objects need their own resolvers.

### 10. Platform-specific named completions (optional)

Named completion providers for platform-specific concepts (online players, worlds, etc.) should be registered through a `CommandCompletionRegistryCustomizer`.

## The Bukkit adapter as reference

`SpigotCommandsConfiguration` is the real-world reference implementation. It provides all ten responsibilities listed above:

- `BukkitCommandPlatformSupport` and `BukkitCommandSender` for sender abstraction
- `CommandParameterRoleResolver` and `CommandInvocationFactory` for binding
- `CommandRouteFactory` and `CommandRootCompiler` for compilation
- `CommandDispatcher` and `CommandParameterBinder` for execution
- `BukkitCommandRegistrar` and `BukkitCommandMapAccessor` for Bukkit command map integration
- `CommandsContextReadyRegistrar` for lifecycle integration (compiles and registers commands on context ready)
- Three Bukkit argument resolvers: `Player`, `OfflinePlayer`, `World`
- `BukkitCommandCompletionRegistryCustomizer` with four named completions

Study this configuration class to understand how the pieces fit together.

## Portable command logic

Command handlers, interceptors, cooldown policies, and message implementations that only use the shared module's types are automatically portable across platforms.

### Sender abstraction

Use `CommandExecutionContext.getSender()` for platform-agnostic sender access. Use `unwrap()` when you need the native type.

```java
// Portable -- works on any platform
@Command("ping")
public void ping(CommandExecutionContext context) {
    context.sendMessage("Pong, " + context.getSender().getName() + "!");
}

// Platform-specific -- requires Bukkit
@Command("heal")
public void heal(@Sender Player player) {
    player.setHealth(player.getMaxHealth());
}
```

### Portable interceptors

An interceptor that only uses `CommandExecutionContext`, `CommandInvocationPlan`, and `CommandSenderHandle` works on any platform.

```java
@Component
public class CommandLogInterceptor implements CommandInterceptor {

    @Override
    public CommandExecutionDecision before(CommandExecutionContext context, CommandInvocationPlan invocation) {
        // Uses only shared types -- portable
        System.out.println(context.getSender().getIdentity() + " -> " + context.getInput());
        return CommandExecutionDecision.continueExecution();
    }
}
```

### What is shared and what is not

| Shared (any platform) | Platform-specific (Bukkit) |
|---|---|
| All annotations | `Player`, `OfflinePlayer`, `World` resolvers |
| Pattern parsing and routing | `onlinePlayers`, `offlinePlayers` completions |
| Interceptor chain execution | `BukkitCommandRegistrar` |
| Cooldown enforcement and policies | `BukkitCommandMapAccessor` |
| Messages and message customization | `BukkitCommandSender` |
| `String`, primitive, `Enum`, `UUID` resolvers | `SpigotBootCommand` |
| Text replacement and resolution | `CommandsContextReadyRegistrar` lifecycle |
| Route validation | |
