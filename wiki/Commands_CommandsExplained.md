# Commands

```java
@CommandHandler
@RootCommand("greet")
public class GreetCommand {

    @DefaultCommand
    public void defaultGreet(CommandExecutionContext context) {
        context.sendMessage("Hello, " + context.getSender().getName() + "!");
    }

    @Command("personal <target>")
    public void greetPlayer(@Sender Player sender, Player target) {
        target.sendMessage(sender.getName() + " says hello!");
    }
}
```

That is a complete, working command. No `plugin.yml` entries needed. No `CommandExecutor` to register. No argument parsing boilerplate. The framework discovers the class through component scanning, compiles the route patterns, validates them at startup, and registers them into Bukkit's command map automatically.

## Why?

If you have ever written a Bukkit command the traditional way, you know the drill: declare the command in `plugin.yml`, create a class implementing `CommandExecutor`, manually split the args array, parse types by hand, check permissions inline, handle tab completion separately, and wire it all up in `onEnable()`. For anything beyond a trivial command, the boilerplate eclipses the actual logic.

Spigot Boot Commands replaces all of that with a declarative model. You annotate a class with `@CommandHandler` and `@RootCommand`, annotate methods with `@Command` patterns, declare your parameters with their real types, and the framework handles discovery, argument resolution, tab completion, permission checking, interceptors, cooldowns, and error messages.

The design is heavily inspired by Spring MVC's `@RequestMapping` model, adapted for the command-line semantics of Minecraft.

## How?

### Installation

Add the Bukkit adapter module to your Maven project. It transitively pulls in the shared engine.

```xml
<dependency>
    <groupId>tech.guilhermekaua.spigotboot</groupId>
    <artifactId>spigot-boot-commands-spigot</artifactId>
    <version>${spigot-boot.version}</version>
</dependency>
```

Both command modules are auto-discovered through the Spigot Boot module system. There is nothing to configure in code or `plugin.yml` to activate them.

### Creating a handler

A command handler is any class annotated with `@CommandHandler` and `@RootCommand`. `@CommandHandler` is a meta-stereotype -- it includes `@Component`, so the class is automatically picked up by component scanning and participates in dependency injection like any other bean.

```java
@CommandHandler
@RootCommand(value = "economy", aliases = {"eco", "bal"}, description = "Manage player balances")
public class EconomyCommand {

    private final EconomyService economyService;

    public EconomyCommand(EconomyService economyService) {
        this.economyService = economyService;
    }

    @DefaultCommand
    public void showBalance(@Sender Player player) {
        double balance = economyService.getBalance(player);
        player.sendMessage("Balance: $" + balance);
    }

    @Command("pay <target> <amount>")
    @Permission("economy.pay")
    public void pay(@Sender Player sender, Player target, double amount) {
        economyService.transfer(sender, target, amount);
        sender.sendMessage("Sent $" + amount + " to " + target.getName());
    }
}
```

Constructor injection, field injection, and setter injection all work exactly as they do in the rest of Spigot Boot. The handler is a regular bean.

### How commands are discovered and registered

During context startup, the `CommandsContextReadyRegistrar` (a `ContextReadyListener` running at order `1000`) triggers the compilation pipeline:

1. **Scanning** -- all beans annotated with `@CommandHandler` are collected.
2. **Introspection** -- `CommandHandlerIntrospector` extracts metadata from annotations, methods, parameters, and nested classes.
3. **Replacement** -- `%key%` tokens in paths, descriptions, usages, and permissions are resolved through the `CommandReplacementRegistry`.
4. **Text resolution** -- the `CommandTextResolverChain` runs after replacement, allowing resolvers like the config bridge to transform `${...}` tokens.
5. **Pattern parsing** -- `CommandPatternParser` converts pattern strings into typed segment lists (literals, required arguments, optional arguments).
6. **Alias expansion** -- pipe-delimited aliases are expanded via Cartesian product.
7. **Invocation planning** -- each method parameter is assigned a role (`PARSED`, `SENDER`, `CONTEXT`, or `INJECTED`) and bound to an argument resolver.
8. **Route assembly** -- `CommandRouteFactory` produces `CompiledRootCommand` objects with their subcommand routes, default route, and unknown route.
9. **Validation** -- `CommandRouteValidator` checks for label collisions, duplicate routes, and ambiguous routes that could never be distinguished at runtime.
10. **Interceptor validation** -- the interceptor chain is validated, and annotation interceptors run their `validate()` hooks.
11. **Registration** -- `BukkitCommandRegistrar` injects the compiled commands into Bukkit's `CommandMap` via reflection, with a shutdown hook to clean them up on disable.

All of this happens once at startup. At runtime, command dispatch is a straightforward pattern match followed by parameter binding and method invocation.

## The three-module architecture

The command system is split across three Maven modules, each with a distinct responsibility.

### `spigot-boot-commands` -- the shared engine

Everything that does not depend on Bukkit lives here: annotations, pattern parsing, argument resolution, interceptor chain execution, cooldowns, messages, completions, and text replacement. This module defines the `CommandSenderHandle` and `CommandPlatformSupport` abstractions that platform adapters implement.

You depend on this module directly when writing portable command logic, custom interceptors, argument resolvers, or cooldown policies that should work on any platform.

### `spigot-boot-commands-spigot` -- the Bukkit adapter

This module adapts the shared engine to Bukkit/Spigot. It provides `BukkitCommandSender`, `BukkitCommandPlatformSupport`, Bukkit-specific argument resolvers (`Player`, `OfflinePlayer`, `World`), named completions (`onlinePlayers`, `offlinePlayers`, `worlds`, `materials`), and the `BukkitCommandRegistrar` that injects commands into Bukkit's command map.

This is the module most Spigot plugin developers should depend on. It transitively includes the shared engine.

### `spigot-boot-commands-config-spigot` -- the config bridge (optional)

An optional module that lets command annotation values reference Spigot Boot config files using `${configName:path.to.value}` syntax. Without this module, `${...}` in annotation strings is treated as literal text. See [Text Customization Explained](Commands_TextCustomizationExplained.md#config-bridge) for details.

## Annotation reference

| Annotation | Target | Purpose |
|---|---|---|
| `@CommandHandler` | TYPE | Meta-stereotype (`@Component`). Marks a class as a command handler bean. |
| `@RootCommand` | TYPE | Declares the root command label, aliases, description, and usage. |
| `@Command` | METHOD, TYPE | On a method: subcommand pattern. On a nested class: command group prefix. |
| `@DefaultCommand` | METHOD | Handles invocation when no subcommand matches. |
| `@CatchUnknown` | METHOD | Handles unrecognized subcommands. Root scope only. |
| `@Sender` | PARAMETER | Injects the native command sender, with type checking. |
| `@Name` | PARAMETER | Overrides the lookup name for a parameter. |
| `@DefaultValue` | PARAMETER | Provides a fallback value for optional arguments. |
| `@Completion` | PARAMETER, METHOD | Specifies a named completion provider ID. |
| `@Permission` | METHOD | Declares a required permission. Also gates tab completion. |
| `@Cooldown` | TYPE, METHOD | Applies cooldown logic with configurable duration and policy. |
| `@CommandInterceptedBy` | ANNOTATION_TYPE | Meta-annotation binding a custom annotation to an interceptor bean. |
