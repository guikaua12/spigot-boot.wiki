# Packet and Tracker Control

```java
platform.spawn(CustomEntityBaseType.ZOMBIE, Zombie.class, location, spawnBuilder -> {
    spawnBuilder.initialize(entity -> entity.bukkitEntity().setCustomName("Viewer Cycle Zombie"));
    spawnBuilder.networkController(context -> new EntityNetworkController<Zombie>() {
        @Override
        public void onViewerAdded(@NotNull ControlledEntity<Zombie> entity, @NotNull Player viewer, @NotNull EntityNetworkState state) {
            viewer.sendMessage("You started tracking " + entity.bukkitEntity().getName());
        }
    });
});
```

`spawnBuilder.networkController` is the handoff point for packet publication and tracker decisions. It matters when your feature is about viewer lifecycle, packet publication, and observer coherence, not only about making an entity appear once.

## Why?

This feature exists for the moments when plain spawning stops being enough. If you only need a mob to exist, Bukkit spawn logic is simpler. If you need to decide who starts seeing that entity, who stops seeing it, when resync packets should be published, and how removal stays coherent for every observer, packet and tracker control becomes the real feature.

That is why this page is about more than spawn and despawn. The runtime gives you a separate `EntityNetworkController` so the main entity controller can stay focused on behavior, while network publication logic lives in the place that already knows about viewers and synchronization state. [Spawning and Controllers Explained](SpawningAndControllersExplained) covers behavior ownership. This page covers the visibility and publication side.

A viewer-cycle flow is the clearest practical anchor. It wires a network controller, records when a viewer is added, records when a viewer is removed, and then lets unbind account for the tracked viewers that still need coherent destroy handling. That is viewer lifecycle ownership in practice: not just "spawn a zombie," but "keep every observer's view of that zombie correct while tracking changes over time."

## How?

Think of `EntityNetworkController` as the network-facing lifecycle for a live `ControlledEntity`, separate from the main behavior controller.

- `onBind` runs when the network controller is attached to the live entity and network state.
- `onUnbind` runs when the controller is detached, which is the right moment for destroy accounting and final cleanup tied to tracked viewers.
- `onTick` runs every tick for network-side decisions that depend on the current `EntityNetworkState`.
- `onViewerAdded` runs when a player starts tracking the entity.
- `onViewerRemoved` runs when a player stops tracking the entity.

That hook set is what makes viewer lifecycle a first-class concern instead of an afterthought. A plugin author can react when someone starts observing the entity, when they stop, and when the whole network binding is torn down. In a viewer-cycle flow, `onViewerAdded`, `onViewerRemoved`, and `onUnbind` matter because the problem is specifically about who is observing the entity and whether spawn and destroy behavior stay balanced.

The practical split is simple:

- use the main entity controller for behavior such as movement, combat rules, or death-time effects
- use the network controller for packet publication, viewer lifecycle, and synchronization decisions

That separation keeps network publication logic out of the main entity controller. You do not have to mix orbit math, death effects, or other gameplay behavior with rules about viewers, resync cadence, and packet thresholds.

## Details

### Viewer lifecycle is the real ownership boundary

When a player starts tracking a controlled entity, the runtime treats that as a lifecycle change, not just a side effect. `onViewerAdded` is where you know a viewer has entered the observer set. `onViewerRemoved` is where you know they have left it. `onUnbind` is where the relationship ends for the controller itself.

That matters for coherence. If one player starts seeing the entity later than another, or stops seeing it earlier, the runtime still needs a consistent story for spawn, updates, and destroy behavior. A viewer-cycle flow exists to prove that this cycle stays balanced. Recording viewer adds, viewer removals, spawn counts, and destroy counts keeps the focus on observer coherence rather than just the initial appearance.

### What the sync modes mean

The built-in sync checks are user-facing heuristics for deciding which kind of update packet makes sense next.

`absolute sync` is the full correction. Use it as the reset path when the live position has drifted too far from the last published position, or when enough time has passed that the runtime wants a fresh baseline again. It is the safe fallback that says, "here is the entity's exact current state again."

`relative sync` is the cheaper incremental move. It is for small enough position changes where sending the delta is enough. That keeps ordinary movement updates lighter while still keeping viewers current.

`rotation sync` is the orientation update. It is for yaw, pitch, and head yaw changes that matter to the viewer even when position has not changed enough to justify a movement resync.

`velocity sync` is the motion update. It is for velocity changes that are meaningful enough that observers should receive a new motion state instead of relying on the old one.

### Why thresholds exist

Thresholds exist so the runtime does not publish a packet every time a value wiggles by an amount players would not realistically notice. `EntityNetworkController` exposes checks for relative position, rotation, and velocity, plus an absolute resync interval. Together they answer a practical question: has this entity changed enough that observers need a new packet now?

That is why the defaults use thresholds instead of treating every tiny delta as urgent. Small movement noise should not become packet spam. Bigger moves, larger angle changes, meaningful velocity changes, or a long enough gap since the last full correction should trigger the appropriate publication path. The result is user-facing coherence: viewers keep seeing the right thing, without forcing plugin authors to manually micromanage every network update.

### Why the split belongs here

`ControlledEntity` exposes both a main controller and a `networkController()`, and that split is deliberate. The main controller owns entity behavior. The network controller owns tracker and synchronization behavior. Keeping those concerns apart makes code easier to reason about and lets you change visibility or publication rules without rewriting the entity's core gameplay behavior.

If your feature starts with "who should see this entity, when should they start or stop seeing it, and how should updates stay coherent for each viewer," start here. If it starts with "what should this entity do every tick," start with [Spawning and Controllers Explained](SpawningAndControllersExplained) and add packet and tracker control only when the viewer lifecycle becomes part of the feature.
