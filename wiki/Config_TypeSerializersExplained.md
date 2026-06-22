# Config_TypeSerializersExplained

```java
@Config("arena.yml")
@Getter
public class ArenaConfig {
    private Material spawnBlock = Material.BEACON;
    private Location spawn;
    private Sound startSound = Sound.ENTITY_ENDER_DRAGON_GROWL;
    private Duration roundLength = Duration.ofMinutes(5);
}
```

```yaml
spawn_block: BEACON
spawn: world,100.5,64.0,-200.5
start_sound: ENTITY_ENDER_DRAGON_GROWL
round_length: 5m
```

A type serializer is what lets a field be a `Material`, a `Location`, or a `Duration` instead of a string you parse yourself. The `config-spigot` module ships serializers for the common Bukkit types and a few Java types, and you can register your own for anything else. This page covers what comes built in, the exact YAML shape each one expects, and how to add a serializer for your own types.

## Why?

Without serializers, every non scalar value is a string you decode by hand at every read site, and you write the same brittle `Material.valueOf(s.toUpperCase())` in ten places. We moved that conversion into one place per type, registered once and applied automatically wherever a field of that type appears. Your config field is the real Bukkit type, and the framework owns the conversion to and from YAML.

The serializer layer is also the seam where you extend the system. A type the framework does not know becomes a one class addition rather than a special case threaded through your config code.

## How?

### What comes built in

The platform agnostic defaults cover the scalars you would expect: `String`, `boolean`, `int`, `long`, `double`, `float`, `short`, `byte`, `char` (both the primitive and boxed forms), and `java.util.UUID`. A `UUID` reads and writes as its standard hyphenated string. Numbers parse from the YAML value and report a clear error if the text is not a number; a boolean reads `true`, `yes`, `1`, or `on` as true and any other text as false, so a present but malformed boolean value degrades to false rather than throwing.

The core config module also registers a `Duration` serializer in its defaults, alongside the scalars above. On top of those, the Spigot module registers serializers for four Bukkit types: `Material`, `Sound`, `World`, and `Location`. The exact formats matter, so here they are precisely.

`Material` reads from its enum name, the same constant you would pass to `Material.valueOf`:

```yaml
spawn_block: DIAMOND_BLOCK
```

`Sound` reads from its enum name on enum era servers. The text is upper cased and dots, spaces, and colons become underscores before lookup, and a leading `MINECRAFT_` namespace prefix is stripped, so a key like `block.note_block.harp` resolves to the constant `BLOCK_NOTE_BLOCK_HARP`. On servers where `Sound` is a registry backed interface rather than an enum (MC 1.21.3 and later), supply a namespaced key such as `minecraft:entity.player.levelup` instead. An unknown sound is an error.

`World` reads from a world name and resolves it through Bukkit at bind time:

```yaml
lobby_world: world_nether
```

The name is matched exactly, with no trimming or case folding. If no world by that name is loaded when the config binds, the field is set to null rather than failing, so guard for a null world if the world might not be loaded yet.

`Location` accepts two shapes. The compact form is a comma separated string, `world,x,y,z` with optional `,yaw,pitch`:

```yaml
spawn: world,100.5,64.0,-200.5
arena_corner: world,0,70,0,90,0
```

The expanded form is a map:

```yaml
spawn:
  world: world
  x: 100.5
  y: 64.0
  z: -200.5
  yaw: 90.0
  pitch: 0.0
```

Either shape binds to a `Location`. As with `World`, an unresolved world name yields a location with a null world rather than an error. When the framework writes a `Location` back out it always uses the map form, and it omits `yaw` and `pitch` when both are zero.

`Duration` (the `java.time.Duration` type, registered by the core config module rather than the Spigot module) reads a number followed by a unit:

```yaml
round_length: 5m
grace_period: 30s
ban_length: 7d
```

The units are `ms` for milliseconds, `s` for seconds, `m` for minutes, `h` for hours, `d` for days, and `w` for weeks. A bare number with no unit is read as seconds. Note that `m` means minutes, not months, and that a value is a single number and unit: `1h30m` is not accepted, so express it as `90m`.

### Writing your own serializer

A serializer implements `TypeSerializer<T>` with two methods, one to read a node into your type and one to write your type into a node:

```java
public class WorldPositionSerializer implements TypeSerializer<WorldPosition> {
    @Override
    public WorldPosition deserialize(ConfigNode node, Class<WorldPosition> type) {
        String world = node.node("world").get(String.class);
        int x = node.node("x").get(Integer.class, 0);
        int z = node.node("z").get(Integer.class, 0);
        return new WorldPosition(world, x, z);
    }

    @Override
    public void serialize(WorldPosition value, MutableConfigNode node) {
        node.node("world").set(value.getWorld());
        node.node("x").set(value.getX());
        node.node("z").set(value.getZ());
    }
}
```

Read child values through `node.node("key").get(Type.class)` or the defaulting `get(Type.class, fallback)`. Throw `SerializationException` for input you cannot accept; it is an unchecked exception, and the binder turns it into a binding error for the field rather than crashing the load.

### Registering a serializer

Serializers are added through a `TypeSerializerRegistryCustomizer` bean. Declare one from a `@Configuration` class and register your serializer against its exact type:

```java
@Configuration
public class SerializerConfig {
    @Bean
    public TypeSerializerRegistryCustomizer worldPositionSerializer() {
        return registry -> registry.register(WorldPosition.class, new WorldPositionSerializer());
    }
}
```

Every customizer bean is collected and applied to the registry before any config binds. Customizers run in order: lower `getOrder()` values apply first. The built in Bukkit serializers register at order `-100`, so a customizer left at the default order of `0` runs afterward and can override a built in by registering its own serializer for the same type. That is the supported way to replace, say, the `Material` serializer with one of your own.

## Details

### Resolution is by exact type

The registry stores serializers keyed by exact `Class`. When binding a field, it looks up the field's type directly. There is an inheritance aware lookup as well, but it only matches a supertype's serializer when that serializer explicitly opts in by overriding `canHandle`, and almost none do. The practical rule is simple: register a serializer for the exact type you use in a field. Registering a serializer for an interface or base class will not transparently cover its subtypes.

### The Bukkit serializers track an enum era API

`Sound` is handled through `SoundCompat`, which uses `valueOf` and `name()` on enum era servers and falls back to namespaced registry lookup where `Sound` became a registry backed interface rather than an enum (MC 1.21.3 and later), so the same config works across versions. `Material` uses a legacy aware lookup through `TypeUtil.getMaterialFromLegacy`, which tries `Material.valueOf(name)` first and then `Material.valueOf("LEGACY_" + name)`. It never goes through a namespaced lookup, so a namespaced string like `minecraft:diamond` is not recognized; use the plain constant name such as `DIAMOND`. These are revisited in [Config Sharp Edges and Tips](Config_ConfigSharpEdgesAndTips#bukkit-serializers-have-version-sensitive-edges).
