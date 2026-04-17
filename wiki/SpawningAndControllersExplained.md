# Spawning and Controllers

```java
platform.spawn(CustomEntityBaseType.ZOMBIE, Zombie.class, location, spawnBuilder -> {
    spawnBuilder.initialize(entity -> {
        Zombie zombie = entity.bukkitEntity();
        zombie.setCustomName("Orbit");
        zombie.setAI(false);
        zombie.setGravity(false);
    });
    spawnBuilder.controller(context -> new OrbitingZombieController(player.getUniqueId()));
});
```

This is the practical spawn path when a plain Bukkit spawn is too small for the job. You shape the visible Bukkit entity up front, then hand the live behavior to a controller that keeps working after the spawn call returns. If the same blueprint keeps repeating, move that setup into [Entity Templates Explained](EntityTemplatesExplained) instead of copying the same builder block everywhere.

## Why?

Static spawns are fine when all you need is "put a mob here." Controlled spawns are better when the entity still has a job a tick later.

An orbiting zombie is the clearest way to see the difference. The zombie is not interesting because it spawned as a zombie. It is interesting because it keeps orbiting the player over time. That ongoing motion lives in the controller, not in the spawn call itself. Without a controller, you would only have the initial Bukkit entity state, not the continued behavior that makes the feature visible.

A death-effect path shows the other half of the value. Some behavior should happen when the entity dies or is removed, not only while it is alive. `RainDeathEffectController` uses lifecycle callbacks to play the effect once from `onDie` or `onRemove`, which is exactly the kind of logic that gets awkward when you treat spawn as a one-time setup and nothing more.

## How?

Think of `platform.spawn` as two responsibilities in one fluent call.

`spawnBuilder.initialize` is for visible Bukkit-side setup. This is where you shape the entity the player would recognize right away, such as custom name, equipment, AI flags, gravity, age, silence, or other immediate Bukkit properties. In an orbiting flow, the initializer makes the zombie adult, silent, gravity-free, AI-free, and visibly named before the live behavior starts.

`spawnBuilder.controller` is for behavior that continues after spawn. This is where you put per-tick movement, reactions to world state, cleanup, and lifecycle callbacks. In an orbiting flow, the controller recalculates the orbit position every tick and removes the entity if the player is gone. In a death-effect flow, the controller owns the effect because that behavior belongs to the entity's lifecycle, not to its initial appearance.

That split keeps the code readable. The initializer answers, "what should this entity look like when it appears?" The controller answers, "what should this entity keep doing while it exists?"

When you also need to decide who sees the entity or how packets are published, treat that as a separate concern. Network publication is not the same thing as entity behavior. Follow the network-specific flow in [Packet and Tracker Control Explained](PacketAndTrackerControlExplained) when that becomes part of the feature.

## Details

### Initializer work is about the Bukkit-facing starting state

The spawn builder starts from a one-off template and lets you replace its initializer for this spawn. In practice, that means the initializer is the right place for the state you want present as soon as the entity is created. Nameplates, equipment, AI, gravity, and similar Bukkit-visible settings fit here because they describe the entity's starting presentation.

Keep that block boring on purpose. If the code does not need to keep running later, it probably belongs in the initializer.

### Controller work is about live behavior over time

The controller factory creates the controller for this spawn, so each spawned entity gets its own live behavior state. That is why an orbiting controller can keep its own angle and player reference without leaking state into other spawns.

This is also why the orbit scenario proves more than a static spawn. The zombie's feature is not the first frame. The feature is the repeated `onTick` work that keeps recalculating position, facing, and cleanup rules while the entity exists.

Lifecycle callbacks belong here too. A death-effect flow is effective because the effect should happen at the moment of death or removal. That logic fits naturally in controller callbacks such as `onDie` and `onRemove`, where the controller can guarantee the effect runs once and only when the entity lifecycle reaches that point.

### Keep controllers small and focused

A good controller should own one live behavior idea. The orbit controller handles orbiting. The death effect controller handles death-time visuals. That is a healthy size.

If one spawn path starts needing several reusable concerns, that is a sign to extract the repeating blueprint into [Entity Templates Explained](EntityTemplatesExplained) and keep each controller focused on one responsibility instead of turning it into a grab bag of unrelated rules.
