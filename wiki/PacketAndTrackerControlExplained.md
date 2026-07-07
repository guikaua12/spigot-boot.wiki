# Packet and Tracker Control

```java
platform.spawn(CustomEntityBaseType.ZOMBIE, Zombie.class, location, spawnBuilder -> {
    spawnBuilder.initialize(entity -> entity.bukkitEntity().setCustomName("Lifecycle Zombie"));
    spawnBuilder.controller(context -> new EntityController<Zombie>() {
        @Override
        public void onRemove() {
            // final cleanup when the entity leaves the world
        }
    });
});
```

There is no public packet, tracker, or viewer-synchronization API in the versions module. The single customization surface for a live entity is its behavior controller, an `EntityController<T>` wired through `spawnBuilder.controller(...)`. This page explains what that controller can and cannot reach, and why the low-level tracker plumbing is deliberately kept internal.

## Why?

It is tempting to assume a custom-entity library hands you per-viewer packet hooks: who starts seeing the entity, who stops, when a resync packet should go out, how removal stays coherent for every observer. The versions module does not expose any of that. There is no `EntityNetworkController`, no `EntityNetworkState`, no `networkController()`, and no `onViewerAdded`/`onViewerRemoved` lifecycle. Those concepts simply do not exist in the API.

What the module does instead is replace the native entity handle with a hooked one and route the server's own native callbacks to a single `EntityController<T>`. The server keeps owning tracking, visibility, and packet publication exactly as it does for any vanilla entity. The only tracker manipulation in the codebase is internal, version-specific NMS reflection that re-registers the replacement handle in the server's native entity tracker so the swap stays transparent. That is plumbing, not a plugin-facing feature, and you do not interact with it directly.

So the honest framing for this page is: you control behavior, the server controls the network. [Spawning and Controllers Explained](SpawningAndControllersExplained) covers behavior ownership in depth. This page narrows in on the lifecycle-shaped hooks of that same controller, the ones closest to "the entity appeared, changed, or went away."

## How?

Think of `EntityController<T>` as the native-hook lifecycle for a live `ControlledEntity`. It is one controller, not two, and it is supplied per spawn through `spawnBuilder.controller(SpawnControllerFactory<T>)`. The factory receives a read-only `SpawnContext<T>` and returns the controller instance.

The hooks closest to lifecycle and presence are:

- `onSpawn(SpawnedEntity<T> entity)` runs after the entity has been spawned and initialized, with access to the live entity.
- `onTick(EntityTickContext<T> context)` runs every native tick, which is where ongoing behavior decisions live.
- `onCollide(EntityCollideContext<T> context)` runs when the entity collides with another entity.
- `onPositionPassenger(EntityPositionPassengerContext<T> context)` runs when the entity positions its passenger.
- `onInventoryChange(EntityInventoryChangeContext<T> context)` runs when an equipment or hand slot changes, with the slot and the previous and new items.
- `onDie(EntityDieContext<T> context)` runs when the entity dies.
- `onRemove(EntityRemoveContext<T> context)` runs when the entity is removed from the world, which is the right moment for final cleanup.

That hook set is what makes entity lifecycle a first-class concern. A plugin author can react when the entity spawns, ticks, collides, changes equipment, dies, and is removed. There is no per-viewer callback because the module never takes ownership of viewer tracking from the server.

The practical rule is simple:

- use the controller for behavior such as movement, combat rules, equipment reactions, or death-time and removal-time effects
- let the server handle packet publication, viewer tracking, and synchronization, exactly as it does for a vanilla entity

That keeps your code out of the network layer entirely. You do not have to mix orbit math or death effects with packet thresholds or resync cadence, because there are no packet thresholds or resync cadence to mix with.

## Details

### The controller is the only customization boundary

`ControlledEntity<T>` exposes a single controller through `controller()`, with `setController(EntityController<T>)` to swap it and `clearController()` to reset to the default pass-through controller. There is no second `networkController()` accessor. When you need to change how a live entity behaves, you replace its one controller; when you need it to behave like an unmodified entity, you clear it.

That single-controller design is deliberate. The entity's behavior is yours to own; the entity's presence on the network stays the server's job. Keeping those apart is what lets the hooked-handle swap stay invisible to clients.

### Lifecycle hooks, not viewer hooks

When the entity dies or is removed, the runtime gives you `onDie` and `onRemove`. These are the closest thing the API has to "the relationship is ending," and they are the right place for destroy-time accounting and final cleanup. They fire for the entity as a whole, not per observing player, because the module does not track observers itself.

If your mental model was "react when player X starts or stops seeing this entity," there is no hook for that here. Reframe the feature around entity lifecycle (`onSpawn`, `onTick`, `onDie`, `onRemove`) and let the server keep doing the per-viewer work it already does for every entity.

### Why tracker handling stays internal

The module swaps the native entity handle for a hooked one and then re-registers that handle in the server's native entity tracker through version-specific reflection. That reflection exists only so the swap is seamless: clients keep tracking the same logical entity, and the server keeps publishing its updates normally. It is not configurable, not overridable, and not exposed. There are no relative, rotation, or velocity sync checks and no absolute resync interval to tune, because the module never re-implements the server's update path.

### Where to go next

If your feature starts with "what should this entity do while it exists, and what should happen when it dies or is removed," you are in the right place: wire an `EntityController` through `spawnBuilder.controller(...)`. If it starts with "what should this entity look like when it appears," shape it in `spawnBuilder.initialize(...)` and see [Spawning and Controllers Explained](SpawningAndControllersExplained). There is no separate network or tracker control layer to add on top.
