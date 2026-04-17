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

If you hard-code one server family up front, you lock your plugin to assumptions that may be wrong as soon as the runtime flavor, feature set, or supported entity set changes. The safer approach is to boot once, let the runtime profile describe the current server, and treat `platform.supports(baseType)` as the practical gate before you register or spawn work for that logical base type.

## How?

The process starts with `SpigotEntityBootstrap.boot()`. It resolves a runtime profile from the current server, including the Minecraft version and detected server flavor, then asks the runtime feature probes to build the profile that should be used for selection.

After that, the bootstrap performs adapter discovery. It collects the available entity adapters from the bundled runtime modules, filters out adapters that do not support the resolved version, and then prefers the strongest match for the runtime profile. In plain language, this is profile-aware selection, not just version-string matching. A flavor-specific match wins over a flavor-neutral fallback, and ambiguous matches are rejected instead of being guessed.

Once an adapter is selected, the runtime validates that the profile is supported before it builds `VersionedEntityPlatform`. That platform then exposes the contracts, strategies, and metadata support for the active server, while `platform.supports(baseType)` gives plugin authors a simple yes-or-no check for the logical entity family they want to use.

## Details

### Runtime profile resolution is about the server you actually started

The runtime profile is the library's summary of the live server environment. It starts from the detected server version, then adds server-family information such as Spigot or Paper, plus feature-probe results that help the runtime choose the correct transport and network behavior for that environment.

That is why the docs describe selection as profile-aware. Two servers may share a nearby Minecraft version and still need different treatment because the runtime profile carries more context than a raw string like `1.19.2`.

### Adapter discovery and selection stay inside the bootstrap

Plugin authors do not need to manually choose an adapter class in normal use. `SpigotEntityBootstrap` discovers the available adapters, keeps only the ones that can handle the resolved version, compares how well each one matches the runtime profile, and then selects the strongest valid candidate.

If nothing matches, boot fails early instead of letting you continue with a broken runtime. If multiple adapters claim the same strongest match, boot also fails early, because a guessed winner would hide a packaging or registration problem.

### `platform.supports(baseType)` is the safety gate you should actually use

Cross-version support is easiest to reason about when you ask one practical question before doing work: does this runtime support the logical base type I want here?

That is what `platform.supports(baseType)` answers. It checks the active adapter for the base type, so your plugin can fail fast, skip unsupported registrations, or choose a fallback path before you try to spawn or register an entity template.

Use that check when support may vary by runtime. It is a better guard than assuming that a base type supported on one local server will exist on every supported profile.

### Representative support evidence

The entity matrix includes these representative server ids in `scripts/entity-matrix/servers.json`:

| Server id | Family | Minecraft version | Why it matters |
| --- | --- | --- | --- |
| `spigot-1.8.8` | Spigot | 1.8.8 | Old baseline coverage for early Spigot support. |
| `spigot-1.13.2` | Spigot | 1.13.2 | Mid-era Spigot coverage after major data and API shifts. |
| `spigot-1.16.5` | Spigot | 1.16.5 | Long-lived Spigot target many plugins still care about. |
| `spigot-1.17.1` | Spigot | 1.17.1 | Newer Java-era Spigot profile with different runtime assumptions. |
| `paper-1.19.2` | Paper | 1.19.2 | Paper-family coverage on a widely used modern release. |
| `paper-1.21.11` | Paper | 1.21.11 | Current high-end Paper coverage for newer runtime behavior. |

`servers.json` currently contains additional entries beyond this representative table. The broader matrix verification story, including retained `trace.json` and `assertions.json` output, is covered in [Entity Testing and Matrix Verification](EntityTestingAndMatrixVerificationExplained).

### What cross-version support does, and does not, promise

For a plugin author, cross-version support means the runtime can resolve the current profile, discover a fitting adapter, and hand back one stable `VersionedEntityPlatform` API for supported cases. Your code can keep talking about logical base types, Bukkit entity classes, controllers, and metadata contracts while the runtime handles version-specific details underneath.

It does not promise that every entity family is supported on every runtime profile, that network behavior stays identical across releases, or that one successful local test proves the whole matrix. You still need to check `platform.supports(baseType)` where support can vary, and you should treat support as validated per runtime profile, not as a blanket promise for every server a user might run. That is why this page belongs beside [Attaching and Wrapping](AttachingAndWrappingExplained) and [Entity Testing and Matrix Verification](EntityTestingAndMatrixVerificationExplained) in the entity wiki set.
