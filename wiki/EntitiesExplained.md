# Entities

```java
VersionedEntityPlatform platform = SpigotEntityBootstrap.boot();

platform.spawn(CustomEntityBaseType.ZOMBIE, Zombie.class, player.getLocation(), spawnBuilder -> {
    spawnBuilder.initialize(entity -> entity.bukkitEntity().setCustomName("One-off zombie"));
});
```

That already gets you more than a vanilla Bukkit spawn. You are entering the entity runtime, which means the spawned entity can participate in controller-driven behavior, packet and tracker synchronization, metadata updates, viewer lifecycle ownership, and later attachment flows when you need them.

## Why?

Plain Bukkit spawning is enough when you just want an entity to exist in the world and let the server handle the rest. This runtime exists for the cases where that is not enough, when you need the entity to behave like a managed object instead of a fire-and-forget spawn.

The value is not just spawn and despawn. The runtime gives you control over packet and tracker behavior, metadata synchronization, and the boundary between the Bukkit entity you touch in plugin code and the version-specific networking work happening underneath. That is why [Packet and Tracker Control Explained](PacketAndTrackerControlExplained) matters so early in the story. Once you care about who should see an entity, how updates are pushed, or when metadata must stay in sync, plain spawning stops being the full solution.

This is also why the runtime can wrap existing Bukkit entities through attach flows, not only create new ones. If your real starting point is "I already have a Bukkit entity, now I need managed behavior," jump ahead to [Attaching and Wrapping Explained](AttachingAndWrappingExplained).

## How?

Think about the feature in two layers.

The public API lives in `versions/api`. That is where you deal with types like `EntityTemplate`, `ControlledEntity`, `SpawnedEntity`, controllers, and the builder-style configuration surface plugin authors actually write against.

The runtime entry lives in `versions/runtime`, and the main thing you touch there is `VersionedEntityPlatform`. You get it from `SpigotEntityBootstrap.boot()`, and from there you either register reusable templates, spawn one-off controlled entities, look up wrapped entities, or work with the runtime contracts chosen for the current server version.

For quick work, a one-off spawn call is usually enough. That keeps the initializer and controller setup beside the immediate spawn site, which is a good fit when the behavior is local to one feature. When that spawn pattern starts repeating, move the shared setup into [Entity Templates Explained](EntityTemplatesExplained) and keep only per-spawn differences inline.

That split is the practical rule:

- use a one-off spawn when the setup is local to one feature or one moment
- use a reusable template when the same entity blueprint needs to be registered, named, and spawned repeatedly

If you want the step-by-step builder flow and controller setup in isolation, read [Spawning and Controllers Explained](SpawningAndControllersExplained).

## Details

### This runtime is more than spawning

`VersionedEntityPlatform` exposes simple spawn overloads, but the runtime around those overloads is the real feature. It selects the correct version adapter, keeps strategy and metadata contracts for the active server, and gives you a stable API even though the underlying entity internals differ between Minecraft versions.

That matters because custom entity work tends to fall apart at the version boundary first. The runtime absorbs that pressure so plugin code can keep talking in terms of logical base types, Bukkit entity classes, controllers, and metadata instead of raw NMS details.

### Reusable templates versus one-off spawns

An `EntityTemplate` is the reusable blueprint. It carries the logical base type, the Bukkit type you expose to plugin code, the initializer, and the factories that create controller instances for each spawn. Templates may be registered with an id for later lookup, or kept one-off with no id at all.

One-off spawns are the opposite end of the spectrum. They are ideal when you need one controlled entity right now and do not want to create a named blueprint yet. That is the simplest entry point, and it is usually where you should start. Move to [Entity Templates Explained](EntityTemplatesExplained) once the same initializer, metadata expectations, or controller wiring keeps showing up in multiple places.

### Why packet and tracker control matters

If all you need is a normal mob with a custom name, this feature is probably overkill. Spawn it with Bukkit and move on.

If you need different viewers to receive controlled visibility, if you need metadata changes to stay coherent with the runtime's network metadata contract, or if you want a separate controller surface for tracker and network synchronization behavior, this is exactly the right tool. That is where packet and tracker control stops being an advanced extra and becomes the main reason to use the system at all.

### When to use it, and when not to

Use this runtime when the entity is part of gameplay logic that must stay under your control after the initial spawn. Good fits include scripted mobs, viewer-aware effects, entities with custom metadata behavior, and cases where you may later attach to an already-existing Bukkit entity instead of always creating a new one.

Skip it when a standard Bukkit entity with ordinary server behavior is enough, when no custom metadata or network behavior is required, or when you do not need a controller to own the live entity lifecycle.

That "live entity lifecycle" point is the core mental model. A `ControlledEntity` is not just an entity handle, it represents a live hooked entity whose ongoing behavior can be delegated through controllers. Start with one-off spawns, grow into templates when repetition appears, and keep [Packet and Tracker Control Explained](PacketAndTrackerControlExplained) and [Attaching and Wrapping Explained](AttachingAndWrappingExplained) nearby when your needs move beyond the basic spawn path.
