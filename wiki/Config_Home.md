# Spigot Boot Config Wiki

Reading config in a Bukkit plugin usually means a pile of `getConfig().getString(...)` calls scattered across your code, a `reloadConfig()` that leaves stale values behind, and manual parsing for anything richer than a string. The Spigot Boot config system replaces all of that with typed config classes that bind from YAML, inject like any other bean, and stay live across reloads.

These pages cover the `config-spigot` module: the Spigot/Paper implementation that turns the platform agnostic `config` API into something you can use on a real server, with Bukkit type serializers, YAML loading, and hot reload built in. Every example is real and drawn from the source. Start at the top and read down: each page assumes only the ones above it.

## Getting Started

- [Config Classes Explained](Config_ConfigClassesExplained): add the dependency, write your first `@Config` class, inject it, and understand the proxy that keeps an injected config live across reloads.

## Core Concepts

- [Binding and Naming Explained](Config_BindingAndNamingExplained): how YAML keys map to fields, the naming strategies, renaming and hiding fields, defaults, nested objects, lists, and maps.
- [Type Serializers Explained](Config_TypeSerializersExplained): the built in `Material`, `Sound`, `Particle`, `World`, `Location`, and `Duration` serializers, how the registry resolves them, and how to write your own.

## Composition and Scale

- [Folder Configs Explained](Config_FolderConfigsExplained): turn a folder of YAML files into a live collection of objects, one per file, with a runtime editor and change listeners. Ideal for kits, arenas, shops, and anything users add by dropping in a file.
- [References Explained](Config_ReferencesExplained): let one config value point at another with `${config:path}`, with a dependency graph that reloads dependents in the right order and refuses to load a cycle.

## Runtime

- [Reloading Explained](Config_ReloadingExplained): reload configs at runtime, react to changes with `ConfigRef` and listeners, save changes back to disk, and read values by path when a typed class is overkill.

## Sharp Edges

- [Config Sharp Edges and Tips](Config_ConfigSharpEdgesAndTips): the non obvious rules that bite, from the all fields private requirement to the quirks of the Bukkit serializers, gathered in one place.
