# Metadata Synchronization

```java
Zombie zombie = entity.bukkitEntity();

EntityNetworkMetadataSnapshot initialSnapshot = platform().networkMetadataContract().initialSnapshot(new BukkitMetadataSource(zombie, false));

zombie.setCustomName("Metadata Dirty Zombie Updated");

EntityNetworkMetadataDelta delta = platform().networkMetadataContract().dirtyDelta(new BukkitMetadataSource(zombie, true));
```

`platform().networkMetadataContract()` is the runtime handoff for viewer-facing metadata state. It gives a new viewer the full state they need at the start, then sends smaller dirty updates after that so the entity keeps looking correct without forcing plugin authors to think in raw version-specific transport details.

## Why?

Metadata synchronization exists because a viewer cannot make sense of an entity from half a story. When a player starts seeing a controlled entity, they need the full initial state, not just the last thing that changed. That includes watcher items such as name and visibility, living attributes, equipment, active effects, head rotation, and other related living metadata that affect what the viewer should see right now.

After that first publish, sending the whole state every time would be wasteful and harder to reason about. Later updates can usually be deltas. If only the custom name changed, the runtime can send the dirty watcher change instead of rebuilding every watcher item, attribute, and effect payload again.

This also connects directly to [Packet and Tracker Control Explained](PacketAndTrackerControlExplained). Viewer lifecycle decides when someone starts or stops tracking an entity. Metadata synchronization is what keeps that viewer's state coherent once the entity is visible.

## How?

Think of the process as a baseline followed by corrections.

`initialSnapshot(new BukkitMetadataSource(zombie, false))` builds the full metadata picture for the current entity state. In a typical metadata update flow, the spawned zombie is already an adult, has a visible custom name, carries a speed effect, and may wear an iron helmet. A new viewer needs all of that up front, plus the current head rotation and any passenger or vehicle relationship the runtime exposes through the same contract.

`dirtyDelta(new BukkitMetadataSource(zombie, true))` is the later update path. When the scheduled change updates only the zombie's custom name, the dirty metadata delta contains just that changed watcher item. The runtime can keep the initial watcher count separate from the later dirty watcher count because those are different jobs: one creates the starting state, the other patches an already-known state.

That split matters for replacement and attach flows too. If the runtime takes ownership of an existing Bukkit entity, or swaps the controlled view of something already in play, a new observer still needs a complete starting picture. That is why [Attaching and Wrapping Explained](AttachingAndWrappingExplained) matters here. Attaching is not only about getting a handle to the entity, it is also about making sure viewers receive a trustworthy baseline before later deltas start arriving.

## Details

### Walking through a metadata update flow

This kind of metadata update flow is useful because it stays small while still covering the categories plugin authors actually care about.

- watcher items: the metadata source can expose the zombie's custom name, whether that name is visible, and whether the zombie is an adult
- living attributes: the initial snapshot includes the zombie's max health attribute when it exists
- equipment: the initial snapshot includes the iron helmet in the head slot
- active effects: the initial snapshot includes the speed potion effect that was added during initialization
- head rotation: the source reports the zombie's current yaw so viewers can see the correct facing direction

Only one of those categories changes later in the scenario. After a short delay, the custom name changes to `Metadata Dirty Zombie Updated`, and the dirty metadata delta reports the changed watcher item instead of repeating the full living metadata set. That is the practical rule: initial full state first, dirty metadata deltas later.

### Full initial state versus later deltas

A full initial state is about correctness for a viewer who knows nothing yet. If that viewer only received the later name change, they would still be missing the earlier custom-name visibility flag, the helmet, the speed effect, living attributes, and the entity's current head rotation. The initial snapshot fills in that whole picture.

Later deltas are about keeping an already-synchronized viewer current. Once the baseline exists, only changed pieces need to move. That keeps plugin logic simpler because you can reason in terms of, "what changed since the viewer's last known good state?" instead of, "how do I rebuild the entire entity every time?"

### Why replacement and attach flows care

Replacement and attach flows are where metadata sync mistakes become obvious. If the runtime replaces the controlled backing state or attaches to an already-existing Bukkit entity, some viewers may be new to that managed lifecycle even if the entity itself is not new to the world. Those viewers still need the full metadata baseline before dirty metadata deltas make sense.

That is why metadata synchronization sits beside [Attaching and Wrapping Explained](AttachingAndWrappingExplained) and [Packet and Tracker Control Explained](PacketAndTrackerControlExplained). The tracker side decides who is currently observing. The metadata contract decides what complete state those observers need first, and what smaller updates can safely follow.

### Why this matters for cross-version consistency

The point of `EntityNetworkMetadataContract` is not to make plugin authors learn each server version's internal metadata layout. The point is to keep your code talking about stable categories, watcher items, living metadata, equipment, active effects, and head rotation, while the runtime assembles the right payload shape for the active adapter.

That is a big part of why the entity docs lean on [Entity Testing and Matrix Verification Explained](EntityTestingAndMatrixVerificationExplained). Metadata sync is easy to get "mostly right" on one server and still drift on another. A full initial snapshot and later dirty metadata deltas only help if they stay consistent across the supported version matrix. The runtime contract gives one user-facing place to reason about that behavior, even though the underlying version work changes under the hood.
