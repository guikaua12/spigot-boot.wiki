# Entity Sharp Edges and Tips

```java
Zombie entity = world.spawn(location, Zombie.class);

if (!platform().supports(CustomEntityBaseType.ZOMBIE)) {
    throw new IllegalStateException("This runtime does not support zombie-backed entity work here.");
}

ControlledEntity<Zombie> wrapped = platform().get(entity);
wrapped.setController(new WrappedZombieController(entity.getLocation().clone()));
```

This page is the short warning label for entity work: check support first, use `platform().get(entity)` for supported existing entities, and keep your mental model grounded in the custom entity runtime and test evidence rather than one happy-path local server.

## Why?

Entity work is easy to oversimplify because the API tries to keep the plugin-facing side small. The sharp edges show up when a pattern that worked once on one server gets promoted into a bigger abstraction before you have proved it across attach flows, metadata updates, and version differences.

That is why the docs split topics across [EntityTemplatesExplained](EntityTemplatesExplained), [AttachingAndWrappingExplained](AttachingAndWrappingExplained), [VersionSupportExplained](VersionSupportExplained), and [EntityTestingAndMatrixVerificationExplained](EntityTestingAndMatrixVerificationExplained). Those pages explain the normal paths. This page is the practical reminder not to read more certainty into the API than the source and scenarios actually promise.

## How?

Prefer `EntityTemplate` for new work. `CustomEntityDefinition` is explicitly legacy and deprecated, and its constructor path rejects templates without an id because it only exists as migration context for the older API. If you are starting fresh, build an `EntityTemplate` and only touch `CustomEntityDefinition` when you are carrying forward old code.

Choose between registered and one-off templates on purpose. Registered templates need an id because `VersionedEntityPlatform.register(template)` throws when `template.id()` is `null`. One-off templates do not need an id because the template API allows `id()` to stay `null` and still be used directly for a spawn path. If the blueprint is a reusable named concept in your plugin, give it an id and register it. If it only exists for one local call site, a one-off template is enough.

Use `platform().get(entity)` for supported existing entities, not as magic lifecycle erasure. The runtime can attach to an already spawned Bukkit entity and rebound to the same managed handle, as the attach flow shows, but you still need to think about when the entity was created, who owns later changes, and whether your feature depends on observer or tracker behavior after attachment. Start from a small direct attach flow before you hide that lifecycle behind a heavier abstraction layer. For the direct attach and wrap walkthrough, read [Attaching and Wrapping](AttachingAndWrappingExplained).

## Details

Metadata sync matters after spawn. The API lets templates initialize the Bukkit view and lets attached entities be controlled later, but the source makes it clear that names, equipment, attributes, and effects are not a one-time concern. Post-spawn changes need to become visible as dirty metadata deltas, not just as initial state you happened to set once, which is why the automated JUnit suite covers controller swapping that preserves state along with initializer and spawn callback ordering. The detailed metadata path lives in [Metadata Synchronization](MetadataSyncExplained).

Automated verification matters more than one local server. There is no JSON-driven server or scenario registry to run; the real evidence is the JUnit suite invoked with `mvn test`, which the architecture notes describe under a prose "Verification matrix" heading. That coverage spans registered template lookup, reusable-template spawns without mandatory registration, the one-off non-registered spawn flow, attaching existing entities and identity caching, and the per-version `1.8.8` and `1.21.11` adapter module tests. A successful local run proves one profile, while the automated suite is what tells you whether the same assumption survives across the support range. Read [Entity Testing and Matrix Verification](EntityTestingAndMatrixVerificationExplained) for the retained evidence flow.

The best starting point is still a small direct integration in your own plugin. Prove one spawn path, one attach path, one metadata update path, and one `mvn test` run before you decide whether your plugin really needs a broader abstraction on top of `EntityTemplate`, attachment, and runtime selection.
