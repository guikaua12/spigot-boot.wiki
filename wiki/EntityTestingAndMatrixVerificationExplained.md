# Entity Testing and Matrix Verification

```bash
mvnw.cmd -pl versions/runtime -am test
```

If you want the fastest retained proof, run the module's JUnit suite. It gives you repeatable evidence for template lookup, spawn flows, attach and identity caching, controller swapping, and per-version adapter selection across the two NMS adapters the module ships (1.8.8 and 1.21.11).

## Why?

Entity work is visual and stateful. A compile success does not tell you whether a template still resolves by id, whether attaching to an existing Bukkit entity keeps the same identity, or whether the right NMS adapter gets selected for a given server version.

That is why the test suite matters. The `versions/` module is verified by ordinary JUnit 5 plus Mockito (and MockBukkit where Bukkit types are involved), the same way the rest of the repository is. CI runs `mvn test -B` (see `.github/workflows/ci.yml`), and a local `mvnw.cmd test` reproduces it. There is no separate server-matrix harness to provision or maintain. The proof you keep is the green suite, which exercises the real `VersionedEntityPlatform`, the bootstrap adapter selection, and both per-version adapters. It fits directly with the version language used in [Version Support](VersionSupportExplained), and it is the best place to confirm that attach and wrap flows still behave the same way across the supported NMS adapters.

## How?

Treat the documented verification coverage as the practical checklist. The `docs/custom-entities-architecture.md` "Verification matrix" lists what the automated tests cover:

- registered template lookup.
- spawn through reusable templates without mandatory registration.
- the one-off, non-registered spawn flow.
- attaching existing entities and identity caching.
- removal state for non-living entities through `Entity.isValid()`.
- controller swapping that preserves state.
- initializer and spawn callback ordering.
- adapter bootstrap and version selection.
- the existing per-version 1.8.8 and 1.21.11 module tests.

For automation, run the suite. A single module plus its upstream dependencies is enough when you are iterating:

```bash
mvnw.cmd -pl versions/runtime -am test
```

That builds the API and runtime modules and runs their tests together. To cover the per-version adapters too, run the whole reactor with `mvnw.cmd test`, or point `-pl` at `versions/1.8.8` or `versions/1.21.11` when you only changed one adapter. The module ships exactly two NMS adapters, `versions/1.8.8` and `versions/1.21.11`; there is no server-id concept and no per-server profile to select.

## Details

Adapter selection is what the bootstrap tests pin down, because that is the part that genuinely varies by runtime. At boot, `SpigotEntityBootstrap.boot()` reads the raw version string from `Bukkit.getBukkitVersion()` (via `RuntimeMinecraftVersionDetector.detectServerVersion()`), parses it into a `MinecraftVersion`, and then calls `SpigotEntityBootstrap.selectAdapter(version, adapters)`. Selection walks the discovered `EntityVersionAdapter`s, keeps only those whose `supports(version)` returns true, and picks the one with the highest `minimumVersion()`. If none support the version it throws `EntityAdapterNotFoundException`. `SpigotEntityBootstrapTest` covers that legacy versions resolve to the legacy adapter, newer versions resolve to the newer adapter, ServiceLoader discovery works, and an unsupported version fails loudly.

The platform behavior is covered by `VersionedEntityPlatformTest`, which constructs a `VersionedEntityPlatform` directly against a recording adapter, registers templates, and asserts lookup by id:

```java
VersionedEntityPlatform platform = new VersionedEntityPlatform(
        MinecraftVersion.of(1, 21, 11),
        new RecordingAdapter()
);
EntityTemplate<Zombie> template = createTemplate(new ArrayList<String>());

platform.register(template);

assertSame(template, platform.template(template.id()));
```

Because the adapter is a test double, these tests run without a real server. They drive the same code paths a live plugin would, capturing the calls the platform makes into the adapter (spawn, attach, removal) so the test can assert ordering and identity. The runtime lifecycle tests (`RuntimeNativeEntityLifecycleTest`) and the native-bridge tests (`GeneratedNativeEntityClassFactoryTest`) sit alongside it under `versions/runtime/src/test/java`.

The per-version adapters carry their own tests so the NMS-specific code is exercised against each baseline. See `SpigotEntityAdapterV1_8_8Test` under `versions/1.8.8` and `EntityFactoryV1_21_11Test` plus `SpigotEntityAdapterV1_21_11Test` under `versions/1.21.11`. The API module adds `EntityTemplateTest`, `CustomEntityBaseTypeTest`, and `CustomEntityDefinitionTest`.

When a run fails, read the failing test name and assertion. The suite is structured so each behavior has its own focused test, which means a red test points at one concern (template lookup, spawn flow, attach identity, removal state, controller swap, callback ordering, or adapter selection) rather than a broad scenario. Reproduce it locally with the same `mvnw.cmd -pl <module> -am test` you would use to iterate, narrowing to the module that owns the broken behavior.

Testing both adapters matters because a single passing baseline only proves one NMS layer. The 1.8.8 and 1.21.11 adapters do not share the same NMS surface, so a change that compiles and passes against one can still break the other. Run the full reactor before you trust a change across the support range, instead of assuming one adapter stands in for the other. The only helper script in the module is `scripts/set-version.sh`, a thin wrapper around Maven `versions:set` for stamping a release version across all modules; it is not a verification runner. Read [Version Support](VersionSupportExplained) for the version-detection side, and keep [Entity Sharp Edges and Tips](EntitySharpEdgesAndTips) close for the practical limits of what one passing run does and does not prove.
