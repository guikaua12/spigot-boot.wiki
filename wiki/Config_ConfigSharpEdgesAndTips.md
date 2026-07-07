# Config_ConfigSharpEdgesAndTips

```java
@Config("config.yml")
@Getter
public class MainConfig {
    private int combatTagDuration = 15;   // private field, read through getCombatTagDuration()
}
```

The config system is built to be forgiving at runtime, which means many of its mistakes show up as a wrong value or a log line rather than an exception. This page collects the non obvious rules so you can recognize them before they cost you an afternoon. Each one is real behavior, not a hypothetical.

## Config fields must be private, and you must read them through methods

The injected config is a proxy that intercepts method calls and forwards them to the current instance. A field read does not go through the proxy: it reads the proxy subclass's own copy of the field, which is never populated, so you get the type's default and, after a reload, a stale value. The framework enforces private fields at registration and fails with a clear message if a field is public, protected, or package private. The matching tip is that every value must be reached through a getter; with Lombok that is `@Getter` or `@Data`, by hand it is ordinary accessor methods. If a value never seems to reload, confirm you are calling a method and not touching a field.

A config class also needs a no argument constructor, because the proxy is built by subclassing the class and invoking that constructor. A class with no declared constructors is fine; a class with only an argument taking constructor fails registration.

## Bukkit serializers have version sensitive edges

The Bukkit type serializers are convenient but carry a few sharp corners worth knowing, all covered in full in [Type Serializers Explained](Config_TypeSerializersExplained).

`Sound` is the cross version one. The `SoundSerializer` does not read the value as a plain enum; it delegates to `SoundCompat`, which detects at runtime whether `org.bukkit.Sound` is an enum (MC 1.21.2 and earlier) or a registry backed interface (MC 1.21.3 and later). On enum builds it resolves through `Enum.valueOf` and writes back the enum `name()`; on interface builds it resolves and serializes through `Bukkit.getRegistry(Sound.class)` and the sound's namespaced key. The same config therefore works on every supported server. The catch is the input format: a bare constant name like `ENTITY_PLAYER_LEVELUP` is only accepted on enum era servers, so on a registry backed server supply a namespaced key such as `minecraft:entity.player.levelup`. There is no `Particle` serializer; the only Bukkit types registered are `Material`, `Sound`, `World`, and `Location`. `Material` resolves through `Material.valueOf`, trying the modern name first and then a `LEGACY_` prefixed fallback, so a namespaced string like `minecraft:diamond` matches neither lookup and is rejected with a `SerializationException`; use the plain constant name such as `DIAMOND`.

`World` and `Location` resolve a world by name through Bukkit at bind time, and an unloaded or misspelled world yields a null world rather than an error. A `Location` with a null world is valid but will throw the moment you call `getWorld().getName()`, so guard for it if the world might not be loaded when the config binds.

`Duration` reads a single number and unit, where `m` is minutes and not months. A compound value like `1h30m` is rejected; write `90m`. The round trip is lossy because writing picks the largest fitting unit, so a `Duration` of 90 minutes serializes back to `1h`.

## The framework prefers to keep going rather than fail loudly

Binding accumulates errors instead of stopping at the first one. A field that cannot be converted is recorded as an error and left at its default, and the rest of the object binds normally. For folder configs, an item that fails to bind or validate is logged as a warning and simply left out of the snapshot, so one broken file does not take down the whole folder. The upside is resilience; the cost is that a missing folder item or an unexpected default is something you find in the log, not an exception you catch. Watch your startup log when a config does not look the way you expect.

The same bias applies to a folder config's `enabledField`: if the named field is missing or is not a boolean, filtering is disabled rather than failing, and `enabled()` returns every item.

## Only the class's own fields are bound

The binder walks the declared fields of the config class itself and does not climb into superclasses, so a field inherited from a base class is never bound. Keep every config field on the config class. Fields marked `static` or `transient` are skipped on purpose, which is the clean way to keep a cached or derived field out of binding.

## References are whole value substitutions, not interpolation

A `${config:path}` reference is resolved only when it is the entire value. Embedded in a longer string, like `Welcome to ${main:server_name}`, it is treated as a literal and never resolved. There is no escape syntax. A reference that points at something missing binds the field to null, with a warning, rather than leaving the brace text in place, so a null value plus a log line is the signature of a broken reference. References that form a cycle are refused with a `ConfigException` naming the chain. The full model is in [References Explained](Config_ReferencesExplained).

## Folder config gotchas

Bundled defaults under `resource()` are copied into the target folder only when that folder is empty or missing. Once a single file exists there, the copy is skipped forever, including default files you add in a later release, so do not rely on it to push new defaults to existing servers.

Ordering compares strings, so the default file name ordering puts `item10` before `item2`. Add an integer field and set `orderBy()` to it when you need numeric order.

Files starting with the default exclude prefix `"_"` are skipped, which is handy for templates but surprising if you name a real item with a leading underscore. Set `excludePrefix = ""` to load everything. If both `item.yml` and `item.yaml` exist, they collapse to the same id and one overwrites the other; keep one extension per item.

## Custom serializers must target the exact type

The registry resolves a serializer by exact class. The inheritance aware lookup only matches a supertype's serializer when that serializer opts in, and the built ins do not, so registering a serializer for an interface or base class will not cover its subtypes. Register against the concrete type you actually use in a field. To override a built in Bukkit serializer, register your own for the same type from a `TypeSerializerRegistryCustomizer`; the default order beats the Bukkit serializers, which register early at order `-100`.

## Do not cache what a reload is meant to refresh

Injecting a config class gives you a live proxy, so hold that. If you instead call `ConfigRef.get()` and stash the returned instance, you have frozen a snapshot and a reload will not update it. When you need to keep a handle for later, keep the `ConfigRef` or the injected proxy, not the value pulled out of them. The same applies to a `FolderConfigSnapshot`: call `get()` on the ref each time rather than holding one snapshot across reloads.
