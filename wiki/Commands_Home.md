# Spigot Boot Commands Wiki

Trawling through Javadoc isn't always the most effective way to learn how to use a command framework. These wiki pages cover every feature of the Spigot Boot Commands system with working examples, design rationale, and practical guidance -- from your first `@CommandHandler` to custom platform adapters.

## Getting Started

- **[Commands Explained](Commands_CommandsExplained.md)** -- your first declarative command in under a minute, how commands are discovered and registered, and how the three modules fit together.

## Command Structure

- **[Command Patterns Explained](Commands_CommandPatternsExplained.md)** -- literals, required and optional arguments, pipe aliases, nested groups, greedy parameters, and the validation rules that keep your routes unambiguous.

## Arguments and Binding

- **[Argument Resolution Explained](Commands_ArgumentResolutionExplained.md)** -- how method parameters are matched to input tokens, the four parameter roles, built-in resolvers for primitives and Bukkit types, and writing your own.

## Tab Completion

- **[Tab Completion Explained](Commands_TabCompletionExplained.md)** -- automatic completions from resolvers, named completion IDs, permission-gated suggestions, and visibility-aware player lists.

## Interceptors

- **[Interceptors Explained](Commands_InterceptorsExplained.md)** -- global interceptors for cross-cutting concerns, annotation-driven interceptors for per-command behavior, execution order guarantees, and scoping rules.

## Cooldowns

- **[Cooldowns Explained](Commands_CooldownsExplained.md)** -- fixed and custom cooldown policies, per-sender isolation, non-consuming error semantics, and the scoping model.

## Messages

- **[Messages Explained](Commands_MessagesExplained.md)** -- customizing every error and feedback string the framework sends, from missing arguments to cooldown notices.
- **[Resolver Messages Explained](Commands_ResolverMessagesExplained.md)** -- keyed, per-reason argument-resolver failures with named placeholders, the `CommandMessageSource` override SPI, and the runtime key catalog.

## Text Customization

- **[Text Customization Explained](Commands_TextCustomizationExplained.md)** -- `%key%` replacements for command paths and permissions, ordered text resolver chains, and the optional `${configName:path}` config bridge.

## Advanced Topics

- **[Platform Adapters Explained](Commands_PlatformAdaptersExplained.md)** -- building a new platform adapter on top of the shared engine, writing portable command logic, and what the Bukkit adapter does so yours can do the same.
- **[Commands Sharp Edges and Tips](Commands_CommandsSharpEdgesAndTips.md)** -- practical caveats, common mistakes, and tips that save you from the non-obvious gotchas.
