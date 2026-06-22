# Attaching and Wrapping

```java
Zombie zombie = world.spawn(location, Zombie.class);

ControlledEntity<Zombie> controlledZombie = platform().get(zombie);
controlledZombie.setController(new EntityController<Zombie>() {
    @Override
    public void onTick(@NotNull EntityTickContext<Zombie> context) {
        // hold the zombie near its anchor every tick
    }
});
```

`platform().get(zombie)` is the handoff point where an already-existing Bukkit entity becomes a managed `ControlledEntity`. That matters when your plugin did not create the zombie through the custom entity runtime in the first place, but you still need controller ownership, packet and tracker behavior, and a stable handle you can keep working with afterward.

## Why?

Fresh spawns are the easy case. If your plugin creates the entity through a runtime spawn call, the runtime owns the story from the first moment.

Real plugins are not always that lucky. Sometimes another plugin spawned the entity. Sometimes vanilla gameplay already created it. Sometimes your code only discovers the zombie after it already exists in the world. In those cases, attach support is the difference between "I can only work with entities I spawned myself" and "I can take ownership of the entity I actually have."

That is a major differentiator from APIs that only handle newly spawned entities. This runtime can cross the boundary from plain Bukkit state into managed runtime ownership after the original spawn moment has already passed.

## How?

The simplest path is a wrap flow. It starts from a normal Bukkit zombie, then does this:

- spawn a regular Bukkit `Zombie`
- call `platform().get(zombie)` to attach the runtime to that existing entity
- configure the wrapped Bukkit zombie, then install a controller on the returned `ControlledEntity<Zombie>`

That flow is intentionally simple. It shows that wrap is not a separate entity type or a fake copy. You keep the same Bukkit zombie, but now you also have the managed handle that exposes controller ownership through `controller()`, `setController(EntityController<T>)`, and `clearController()`.

A more advanced attach flow still starts from an already spawned Bukkit zombie, but it goes further by installing a single behavior controller through `setController(EntityController<T>)` (a `ControlledEntity` has exactly one controller channel), then recording proof that a second `platform().get(zombie)` lookup rebound to the same live entity instead of duplicating it.

If the wrap flow answers "can I take control of this zombie now," a more advanced attach flow answers "can I attach to it without breaking identity or tracker state." That is where attach becomes more than convenience and starts proving runtime ownership in a user-visible way. The metadata side of that handoff is covered in [Metadata Synchronization](MetadataSyncExplained), and the next runtime guardrail after attach lives in [Version Support](VersionSupportExplained).

## Details

### Wrap is the practical entry point

Start with wrap when you already have a Bukkit entity instance and want the smallest possible move into the custom entity runtime. The most direct mental model is simple: get the live zombie, call `platform().get(zombie)`, then keep working through `ControlledEntity<Zombie>`.

For plugin authors, that means you do not need to redesign the whole feature around a custom spawn path. If your starting point is an existing Bukkit zombie, wrap lets you attach the runtime where you are.

### Attach existing zombie proves identity and rebound behavior

An attach flow exposes three user-facing signals that tell you the attach path behaved correctly.

`entityIdStable` means the zombie kept the same Bukkit entity id before and after `platform().get(zombie)`. That is the first proof that attach support did not replace the entity with a new spawn.

`duplicateSpawnCount` shows whether calling `platform().get(zombie)` again caused an extra live controlled entity to appear. The correct result is zero because a second lookup should rebound to the same managed zombie, not create a duplicate.

`trackerRebound` shows that the rebound handle is the same attached entity and is still hooked. This is the user-facing signal that packet and tracker ownership stayed coherent when the runtime looked the zombie up again. When that matters to your feature, keep [Packet and Tracker Control Explained](PacketAndTrackerControlExplained) nearby, because tracker rebound is really about observer coherence, not just about getting the same Java object back.

Together, those signals tell a practical story: the entity identity stayed stable, no duplicate controlled spawn appeared, and the tracker-facing runtime binding stayed attached. That is exactly the kind of proof you need when your plugin did not control the original spawn moment but still needs reliable ownership afterward. The attach path returns a plain `ControlledEntity<T>` carrying one `EntityController<T>`, so once those signals hold you are working with the same single-controller handle a fresh spawn would have given you.
