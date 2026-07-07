# Entity Data and State

```java
SpawnedEntity<Zombie> spawned = platform().spawn(template, location, spawn -> {
    spawn.data("origin", "spawner-42");
    spawn.data("tier", 3);
});

// immutable spawn-time data, read back later
CustomEntityDataView data = spawned.data();
int tier = data.getRequired("tier", Integer.class);

// mutable per-instance live state
spawned.state().put("aggro", true);
```

The entity module has no viewer-facing metadata synchronization layer. There is no snapshot, no dirty delta, and no per-version network metadata contract in the public API. What it does give you is two small, well-separated data holders: immutable spawn data captured when the entity is created, and a mutable state bag carried by the live controlled entity. Those are the only metadata concepts plugin authors interact with, and both are version-independent.

## Why?

A custom entity usually needs to remember things about itself. Where it came from, what tier it is, whether it is currently angry. The naive answer is to reach into version-specific internals and stash values there, which is exactly what this module is built to avoid. Instead it splits the problem into the part that is fixed at creation and the part that changes while the entity is alive.

Spawn data is the fixed part. When you call one of the `spawn(...)` overloads you can attach arbitrary key/value pairs through the [Spawning and Controllers Explained](SpawningAndControllersExplained) builder. That data is frozen into an immutable `CustomEntityDataView` and travels with the spawn options, so a controller preparing the entity, or any later reader, sees the same values the caller supplied. It never changes after the spawn request is built.

Live state is the changing part. Every `ControlledEntity` exposes a mutable `CustomEntityState` bag through `state()`. This is where you keep values that evolve over the entity's lifetime, independent of the immutable spawn data that created it.

## How?

Think of it as two holders with different mutability and different lifetimes.

`spawn.data("tier", 3)` on the `SpawnBuilder` records a value that becomes part of the immutable `SpawnOptions`. You read it back through `CustomEntityDataView`, which is exposed by `SpawnContext.data()` while a controller is being prepared and by `SpawnedEntity.data()` after the entity exists. The view is typed: `get(key, Class)` returns the value or `null`, `getRequired(key, Class)` throws when the key is missing, and a type mismatch throws `IllegalArgumentException` rather than handing back something of the wrong type. `contains(key)` and `asMap()` round out the read surface. Because the view is immutable, two readers can never disagree about what was spawned.

`entity.state().put("aggro", true)` writes to the mutable `CustomEntityState` bag. It mirrors the same typed accessors (`get`, `get(key, Class)`, `contains`, `asMap`) and adds `put` and `remove`. This is per-instance and changes as the entity runs. The state bag is reachable from any `ControlledEntity`, whether you got it from a `spawn(...)` call or by attaching to an existing entity with `get(entity)`.

The split matters for attach flows too. If the runtime takes ownership of an existing Bukkit entity through `platform().get(entity)`, you get a `ControlledEntity` with its own `state()` bag. That entity was not created through your `spawn(...)` call, so it carries no spawn data of its own, but it still has a live state bag you can use. That is why [Attaching and Wrapping Explained](AttachingAndWrappingExplained) matters here: attaching gives you the same `state()` surface as spawning, just without the immutable spawn-data view that only a real spawn produces.

## Details

### Spawn data: immutable and typed

`CustomEntityDataView` is the immutable holder. You never construct it directly in normal use; you populate it through `SpawnBuilder.data(key, value)` and read it through the view.

- write at spawn time: `spawn.data("origin", "spawner-42")` and `spawn.data("tier", 3)` inside the `spawn(...)` customizer
- read it back typed: `data.getRequired("tier", Integer.class)` returns `3`, or throws if the key is absent
- read it back nullable: `data.get("origin", String.class)` returns the value or `null`
- a wrong expected type throws `IllegalArgumentException`, so a mistyped read fails loudly instead of corrupting downstream logic
- inspect it raw: `data.contains("tier")` and `data.asMap()` give an unmodifiable map view

Because the view is frozen when the spawn options are built, it is the right place for facts that define the entity, not for values that change while it lives.

### Live state: mutable and per-instance

`CustomEntityState`, returned by `ControlledEntity.state()`, is the mutable counterpart.

- store: `state().put("aggro", true)`
- read typed: `state().get("aggro", Boolean.class)`
- remove: `state().remove("aggro")` returns the previous value
- snapshot: `state().asMap()` returns a copy of the current values

This is where lifetime-changing values belong. The custom name shown to viewers, an aggro flag, a cooldown timer: anything that is true now but may not be true later.

### Spawn data versus live state

The practical rule is about who set the value and when. Spawn data answers "what was this entity created as?" and never changes. Live state answers "what is true about this entity right now?" and changes freely. Keeping the two apart means a controller can trust the spawn data as a stable baseline while still mutating the state bag every tick.

A spawned entity gives you both, because `SpawnedEntity` extends `ControlledEntity`: `data()` for the frozen creation picture and `state()` for the evolving one. An attached entity gives you only `state()`, because there was no spawn request to capture immutable data from.

### Why this is version-independent

Neither holder knows anything about a specific server version. `CustomEntityDataView` and `CustomEntityState` are plain typed maps in `versions/api`, and the active per-version adapter never touches them. That is the whole point: your code reasons about stable string keys and Java types, while the [Version Support Explained](VersionSupportExplained) adapter layer handles the actual native entity behind the scenes.

That separation is also why the entity docs lean on [Entity Testing and Matrix Verification Explained](EntityTestingAndMatrixVerificationExplained). The data and state model is shared code, verified by the module's JUnit suite (run with `mvn test`), so it behaves identically on every supported version. The version-specific work changes under the hood, but the data you store and read does not.
