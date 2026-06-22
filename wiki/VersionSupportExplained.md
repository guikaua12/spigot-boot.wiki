# Version Support

```java
VersionedEntityPlatform platform = SpigotEntityBootstrap.boot();

if (!platform.supports(CustomEntityBaseType.ZOMBIE)) {
    throw new IllegalStateException("This server runtime does not support zombie-backed entities here.");
}
```

`SpigotEntityBootstrap.boot()` is the runtime selector for the entity system. It gives your plugin one `VersionedEntityPlatform` for the server that is actually running, so your code can stay focused on logical entity types and runtime checks instead of hard-coding one server family.

## Why?

Cross-version support means your plugin code can target the entity runtime once, then let the runtime pick the right version adapter for the active server. That is useful because Spigot 1.8.8, Spigot 1.17.1, and Paper 1.21.11 do not expose the same internals, even when your gameplay idea is the same.

That does not mean behavior is identical across releases, every base type is available everywhere, or every adapter exposes the same capabilities. The promise is a stable plugin-facing entry point plus runtime-validated selection, not universal compatibility without checks. That matters most once you start mixing attach paths from [Attaching and Wrapping](AttachingAndWrappingExplained) with retained proof from [Entity Testing and Matrix Verification](EntityTestingAndMatrixVerificationExplained).

If you hard-code one server family up front, you lock your plugin to assumptions that may be wrong as soon as the runtime version or supported entity set changes. The safer approach is to boot once, let the runtime resolve an adapter for the detected Minecraft version, and treat `platform.supports(baseType)` as the practical gate before you register or spawn work for that logical base type.

## How?

The process starts with `SpigotEntityBootstrap.boot()`. It detects the raw server version string from `Bukkit.getBukkitVersion()`, then parses it into a `MinecraftVersion` (major, minor, and patch only) that is used for adapter selection. There is no server-flavor detection and no feature probing here; selection is driven by the parsed version alone.

After that, the bootstrap performs adapter discovery. It collects the available entity adapters from the bundled runtime modules, keeps only the adapters whose `supports(version)` range covers the parsed version, and then picks the one with the highest `minimumVersion()`. In plain language, this is pure Minecraft-version matching: there is no server-flavor (Spigot vs Paper) concept and no flavor-specific-vs-neutral preference. When two surviving adapters declare the same `minimumVersion()`, selection does not reject the tie; the first adapter encountered among the equals is silently kept.

Once an adapter is selected, the runtime builds a `VersionedEntityPlatform` from the parsed version and the chosen adapter. If no adapter supports the resolved version, boot fails with `EntityAdapterNotFoundException` instead of building a platform. That platform then exposes the contracts, strategies, and metadata support for the active server, while `platform.supports(baseType)` gives plugin authors a simple yes-or-no check for the logical entity family they want to use.

## Details

### Version resolution is about the server you actually started

Resolution starts from the live server. `boot()` reads the raw server version string from `Bukkit.getBukkitVersion()` and parses it into a `MinecraftVersion` with `major`, `minor`, and `patch` components. That parsed version is the only input to adapter selection.

There is no server-family (Spigot vs Paper) detection and no feature probing in this module, so do not expect two servers on the same Minecraft version to be treated differently. Selection is driven purely by the parsed version, and `MinecraftVersion` carries nothing beyond `major.minor.patch`.

### Adapter discovery and selection stay inside the bootstrap

Plugin authors do not need to manually choose an adapter class in normal use. `SpigotEntityBootstrap` discovers the available adapters, keeps only the ones whose `supports(version)` range covers the resolved version, and then selects the one with the highest `minimumVersion()`.

If nothing matches, boot fails early with `EntityAdapterNotFoundException` instead of letting you continue with a broken runtime. Selection does not check for ambiguity: when two surviving adapters declare the same `minimumVersion()`, `selectAdapter` only swaps on a strictly-greater comparison, so the first adapter encountered among the equals is silently kept. There is no duplicate-match exception, so make sure you bundle exactly one version module per supported range.

### `platform.supports(baseType)` is the safety gate you should actually use

Cross-version support is easiest to reason about when you ask one practical question before doing work: does this runtime support the logical base type I want here?

That is what `platform.supports(baseType)` answers. It checks the active adapter for the base type, so your plugin can fail fast, skip unsupported registrations, or choose a fallback path before you try to spawn or register an entity template.

Use that check when support may vary by runtime. It is a better guard than assuming that a base type supported on one local server will exist on every supported version.

### Representative support evidence

There is no server-id matrix file in the source; selection support is proven by the JUnit suite, not by a checked-in list of server ids. The repository bundles two version modules, `1.8.8` and `1.21.11`, and the runtime tests exercise selection across them.

`SpigotEntityBootstrapTest` is the place to look. It boots `1.8.8-R0.1-SNAPSHOT` against adapters declaring `MinecraftVersion.of(1, 8, 8)` and `MinecraftVersion.of(1, 21, 11)` and asserts the legacy adapter is chosen, discovers ServiceLoader-registered adapters, resolves a platform from explicitly registered adapters, and asserts that an unsupported version such as `1.7.10` throws `EntityAdapterNotFoundException`. The broader entity verification story is covered in [Entity Testing and Matrix Verification](EntityTestingAndMatrixVerificationExplained).

### What cross-version support does, and does not, promise

For a plugin author, cross-version support means the runtime can resolve the current Minecraft version, discover a fitting adapter, and hand back one stable `VersionedEntityPlatform` API for supported cases. Your code can keep talking about logical base types, Bukkit entity classes, controllers, and metadata contracts while the runtime handles version-specific details underneath.

It does not promise that every entity family is supported on every version, that network behavior stays identical across releases, or that one successful local test proves the whole matrix. You still need to check `platform.supports(baseType)` where support can vary, and you should treat support as validated per Minecraft version, not as a blanket promise for every server a user might run. That is why this page belongs beside [Attaching and Wrapping](AttachingAndWrappingExplained) and [Entity Testing and Matrix Verification](EntityTestingAndMatrixVerificationExplained) in the entity wiki set.
