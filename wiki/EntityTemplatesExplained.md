# Entity Templates

```java
EntityTemplate<Zombie> orbitingZombie = EntityTemplate.<Zombie>builder(
        CustomEntityId.of("plugin", "orbiting-zombie"),
        CustomEntityBaseType.ZOMBIE
)
        .initialize(entity -> entity.bukkitEntity().setCustomName("Orbit"))
        .controller(context -> new EntityController<Zombie>() {
        })
        .build();
```

An `EntityTemplate` is the reusable blueprint behind a controlled entity spawn. If [Entities Explained](EntitiesExplained) is the overview of the runtime, this page is the practical guide to naming, reusing, and spawning the same entity setup without copying the same builder code everywhere.

## Why?

One-off spawn calls are a great starting point, but repeated setup gets messy fast. If several features need the same logical base type, the same initializer, or the same controller wiring, a template gives that setup one home and keeps each spawn site small.

That matters because a template is immutable. You build it once, keep it as a reusable blueprint, and then either register it for later lookup or pass it directly into a spawn call. The result is simpler plugin code and fewer chances for one spawn path to quietly drift away from the others.

## How?

Start with `EntityTemplate.builder(id, baseType)` or the overload that also accepts the Bukkit class. You choose the logical base type first, optionally give the template a `CustomEntityId`, add the initializer that shapes the Bukkit view, and add a controller factory when the entity needs live behavior after spawn. When you want the spawn flow itself, [Spawning and Controllers Explained](SpawningAndControllersExplained) covers that side in detail.

Use the two practical modes like this:

- Build and register templates during plugin startup when you want a named, reusable blueprint that multiple features can spawn by id later.
- Build a one-off template inline at the call site when the setup is local to one feature and does not need global lookup or reuse.

Registration is only for templates that have an id. `VersionedEntityPlatform.register(template)` rejects templates whose `id()` is `null`, while `platform.spawn(template, location)` can use the same template without prior registration.

## Details

### What `CustomEntityId` means

`CustomEntityId` is the stable name of a registered template, usually a namespace and value pair such as `plugin:orbiting-zombie`. Think of it as the handle your plugin uses to refer to a blueprint later. It is not the Bukkit entity UUID, and it is not the runtime's internal native handle. It is just the logical id for your registered template.

If a template has no id, it is still valid, but it is one-off. You can spawn it directly, but you cannot register it for later lookup by name.

### Logical base type versus exposed Bukkit type

The logical base type is the vanilla family the runtime should build from, such as `CustomEntityBaseType.ZOMBIE`. That tells the runtime what kind of native entity behavior it is anchoring to across versions.

The exposed Bukkit type is the Java class your plugin code works with, such as `Zombie.class`. That is the type used in your initializer, your controller context, and the entity handle you receive after spawn.

Most of the time those choices line up naturally, and the builder can infer the Bukkit type from the base type. When you need to be explicit, use the builder overload that accepts both the base type and the Bukkit class.

### Registered templates versus one-off templates

A registered template is the startup-friendly option. Give it a `CustomEntityId`, build it once, register it once, then let the rest of the plugin refer to that blueprint by id or keep the template instance around for repeated spawns. This is the right fit when the same entity concept shows up in commands, listeners, scheduled tasks, or multiple services.

A one-off template is the local option. Build it inline when the blueprint only exists for one feature or one moment. This keeps the code close to the call site and avoids creating a global registration just for a single use.

The rule of thumb is simple: if the blueprint has a name in your plugin's design, register it at startup. If the blueprint only exists because one method needs one spawn path right now, inline construction is enough.

### Why controller factories are per-spawn

Templates store factories, not shared controller instances. The one per-spawn controller-factory type, `SpawnControllerFactory` (its Javadoc reads "Creates the controller used for a single spawn"), is defined as creating the controller used for a single spawn, which means each spawned entity gets a fresh controller. There is also a deprecated legacy subtype, `EntityControllerFactory`, kept only for migration from the old custom-entity API.

That per-spawn design avoids accidental state sharing between live entities. A controller usually needs spawn-specific context, references to the freshly spawned Bukkit entity, and internal state that should belong to only one runtime entity. Reusing one singleton controller across many entities would blur those boundaries and make entity behavior leak across spawns.

This is also why inline spawn customization can safely override template behavior for one spawn. `SpawnBuilder` starts from the template's blueprint, lets you swap the initializer (`initialize`) or the controller factory (`controller`) for that call (plus attach per-spawn metadata via `data`), and then turns the result back into the effective template for that spawn only.

### Where `CustomEntityDefinition` fits now

`CustomEntityDefinition` still exists as legacy migration context for the older custom-entity API, and the code marks it as deprecated. Use `EntityTemplate` first for new work. If you are carrying older registration code forward, treat `CustomEntityDefinition` as a wrapper that can be converted back to a template, not as the modern starting point.
