# Command Patterns

```java
@CommandHandler
@RootCommand("ban")
public class BanCommand {

    @Command("temp <player> <duration> [reason]")
    @Permission("mod.ban.temp")
    public void tempBan(@Sender Player sender, Player target, String duration, String reason) {
        if (reason == null) reason = "No reason given";
        banService.tempBan(target, duration, reason, sender);
    }
}
```

The pattern `"temp <player> <duration> [reason]"` defines a subcommand with one literal segment (`temp`), two required arguments (`<player>` and `<duration>`), and one optional argument (`[reason]`). The framework parses these patterns at startup, validates them against each other, and uses them to match incoming commands and bind arguments to method parameters.

## Why?

Command routing in Bukkit is traditionally a manual exercise -- split the args array, check `args.length`, compare strings, handle edge cases. Spigot Boot Commands replaces this with a pattern language that is expressive enough to describe real command structures while simple enough to parse at a glance. Patterns carry their own validation rules, so the framework catches routing conflicts at startup rather than leaving them for players to discover.

## Pattern syntax

### Literal segments

Plain text tokens that must be matched exactly (case-insensitive) by the sender's input.

```java
@Command("set balance")
public void setBalance(@Sender Player player, double amount) { ... }
```

This matches `/root set balance 100`. The tokens `set` and `balance` are literals.

### Required arguments

Wrapped in angle brackets: `<name>`. The sender must provide a value. The token name is used for error messages and, by default, matched to the method parameter with the same name.

```java
@Command("give <item> <amount>")
public void give(@Sender Player player, Material item, int amount) { ... }
```

### Optional arguments

Wrapped in square brackets: `[name]`. The sender may omit these. If omitted, the parameter receives `null`, the `@DefaultValue`, or `Optional.empty()` depending on how the parameter is declared.

```java
@Command("tp <target> [world]")
public void teleport(@Sender Player sender, Player target, @DefaultValue("world") String world) { ... }
```

Required arguments cannot appear after optional arguments. The parser rejects patterns like `"[optional] <required>"` at startup.

### Pipe aliases

Pipe-delimited alternatives expand through Cartesian product. This works in both `@RootCommand` and `@Command` patterns.

```java
@CommandHandler
@RootCommand("admin|adm")
public class AdminCommand {

    @Command("coin|coins set|give <player> <amount>")
    public void setCoins(@Sender Player sender, Player target, int amount) { ... }
}
```

This single declaration creates eight routes: `admin coin set`, `admin coin give`, `admin coins set`, `admin coins give`, `adm coin set`, `adm coin give`, `adm coins set`, `adm coins give`. Aliases are fully transparent -- all routes share the same handler method, and the framework treats them identically for matching, completion, and validation.

Validation rules for pipe aliases:

- Trailing and leading empty segments are rejected (`"|set"`, `"set|"`)
- Consecutive pipes are rejected (`"set||give"`)
- Mixed literals and argument placeholders in the same alias position are rejected

## `@DefaultCommand`

Marks a method that executes when the root command is invoked with no subcommand arguments (zero args). It is not a fallback for unrecognized non-empty input. When the sender supplies arguments that match no subcommand pattern, the framework routes to the `@CatchUnknown` handler if one exists, otherwise it sends the `CommandMessages.unknownSubcommand()` response (plus the usage string if configured). The default command is never invoked in that case.

```java
@CommandHandler
@RootCommand("help")
public class HelpCommand {

    @DefaultCommand
    public void showHelp(CommandExecutionContext context) {
        context.sendMessage("Available commands: ...");
    }

    @Command("topic <name>")
    public void showTopic(CommandExecutionContext context, String name) { ... }
}
```

Typing `/help` invokes `showHelp()`. Typing `/help topic commands` invokes `showTopic()`.

A default command can still declare parameters. If it does, those parameters follow the same binding rules as any other command method -- `@Sender`, `CommandExecutionContext`, and DI-injected beans are all valid.

## `@CatchUnknown`

Handles input that matches no declared subcommand. This is distinct from `@DefaultCommand`: a default command handles the absence of a subcommand, while a catch-unknown handler deals with unrecognized input.

```java
@CommandHandler
@RootCommand("shop")
public class ShopCommand {

    @CatchUnknown
    public void unknownCommand(CommandExecutionContext context) {
        context.sendMessage("Unknown shop command. Try /shop help");
    }
}
```

**`@CatchUnknown` is root-scope only.** Placing it inside a nested command group is rejected at startup. If you need to handle unknown input within a group, use `@DefaultCommand` on the group instead.

Without a `@CatchUnknown` handler, unrecognized input triggers the default `CommandMessages.unknownSubcommand()` response, followed by the usage string if one is configured.

## Nested command groups

Annotating a nested class with `@Command("prefix")` creates a command group. All methods inside the nested class are prefixed with that group's pattern.

```java
@CommandHandler
@RootCommand("guild")
public class GuildCommand {

    @DefaultCommand
    public void guildInfo(@Sender Player player) { ... }

    @Command("member")
    public static class MemberCommands {

        @Command("add <player>")
        @Permission("guild.member.add")
        public void addMember(@Sender Player sender, Player target) { ... }

        @Command("remove <player>")
        @Permission("guild.member.remove")
        public void removeMember(@Sender Player sender, Player target) { ... }

        @DefaultCommand
        public void listMembers(@Sender Player player) { ... }
    }
}
```

`/guild member add Steve` routes to `addMember()`. `/guild member` routes to `listMembers()`. `/guild` routes to `guildInfo()`.

### Static vs. non-static nested classes

Both work. We recommend static nested classes when the nested group does not need access to the enclosing handler's instance fields.

Non-static inner classes are supported through `NestedCommandHandlerInstantiator`, which handles the implicit enclosing-instance parameter and still supports constructor injection for the nested class's own dependencies.

```java
@Command("settings")
public class SettingsGroup {

    private final ConfigService configService;
    
    public SettingsGroup(ConfigService configService) {
        this.configService = configService;
    }

    @Command("set <key> <value>")
    public void setSetting(@Sender Player player, String key, String value) {
        configService.set(player, key, value);
    }
}
```

### Multi-level nesting

Nesting can go arbitrarily deep. A nested class inside a nested class adds another prefix level.

### Restrictions in nested groups

- `@CatchUnknown` is not allowed inside nested groups. It is root-scope only.
- `@DefaultCommand` is allowed and handles the case where the group prefix matches but no subcommand within the group does.

## Greedy arguments

The last parameter of type `String` in a command pattern consumes all remaining input tokens, joined with spaces. This is useful for messages, reasons, or any free-form text input.

```java
@Command("announce <message>")
public void announce(@Sender Player sender, String message) {
    Bukkit.broadcastMessage("[" + sender.getName() + "] " + message);
}
```

If the sender types `/root announce Hello everyone, welcome back!`, the `message` parameter receives `"Hello everyone, welcome back!"` as a single string.

Greedy binding activates automatically when the last parsed parameter is a `String`. Only one greedy parameter is allowed per pattern, and it must be the last argument.

## Validation rules

The framework validates all compiled routes at startup and throws immediately if any rule is violated. This means broken command structures are caught during plugin initialization, not when a player tries to use them.

### Required after optional

Patterns where a required argument follows an optional argument are rejected. `"[opt] <req>"` is invalid because it creates an ambiguous binding -- the framework cannot tell whether a single input token should fill the optional or the required parameter.

### Duplicate routes

Two routes with identical literal and argument structure are rejected. The framework compares normalized pattern signatures.

### Ambiguous routes

Two routes are flagged as ambiguous only when their token-count ranges overlap and `CommandRouteValidator.areAmbiguous` cannot pick a winner. That happens when each route is more specific than the other (each carries a distinguishing literal at a different position), or when neither route is more specific. A route that has a literal where the other has an argument at the same position wins, so the pair is left alone.

For example, `"set <value>"` and `"<action> <target>"` are not flagged: `"set <value>"` has a literal at position 0 while `"<action> <target>"` has an argument there, so the left route is strictly more specific and the plugin loads. On input like `/root set foo`, routing is deterministic, since `CommandDispatcher` ranks the route with more literal matches first (the `set` literal matches one token).

A pair that the validator does reject is the cross-overload `"inspect <name> exact"` and `"inspect exact <name>"`: each is more specific than the other at a different position (the `exact` literal sits at position 2 in one route and position 1 in the other), so neither wins. `CommandRouteValidator` detects these conflicts at startup and throws with a descriptive error message naming the conflicting routes.

### Label collisions

`BukkitCommandRegistrar` detects when another plugin has already registered a command with the same label. It throws an `IllegalStateException` in that case. However, re-registration of your own plugin's commands (for example during a reload) is allowed -- the registrar replaces previously registered commands from the same plugin.

## Pattern segment reference

| Segment | Syntax | Required? | Consumes | Example |
|---|---|---|---|---|
| Literal | plain text | Yes | Exactly one token | `set`, `balance`, `coin` |
| Required argument | `<name>` | Yes | One token (or remaining if greedy) | `<player>`, `<amount>` |
| Optional argument | `[name]` | No | One token or nothing | `[reason]`, `[world]` |
| Pipe alias | `a\|b` | N/A | Expands to multiple routes | `coin\|coins`, `ban\|block` |
