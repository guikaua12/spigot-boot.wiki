# Entity Testing and Matrix Verification

```powershell
pwsh -NoProfile -File .\scripts\run-entity-matrix.ps1 -Server paper-1.19.2 -Scenario orbit
```

If you want the fastest retained proof, start with the matrix runner. It gives you repeatable evidence for the same runtime behavior on server ids such as `spigot-1.8.8`, `spigot-1.17.1`, `paper-1.19.2`, and `paper-1.21.11`.

## Why?

Entity work is visual and stateful. A compile success does not tell you whether a zombie actually circles the player smoothly, whether metadata changes become dirty when they should, or whether attaching to an existing Bukkit entity keeps the same entity id.

That is why matrix verification matters. `scripts/run-entity-matrix.ps1` starts one configured server, auto-runs one target, and then verifies the artifact files written under `target/entity-matrix/<server>/<scenario>/`. That is the quickest repeatable proof that the same behavior still holds across more than one runtime profile. It fits directly with the server-id language used in [Version Support](VersionSupportExplained), and it is the best place to confirm that attach and wrap flows still behave the same way across old Spigot and newer Paper servers.

## How?

Treat the stable matrix targets as the practical checklist:

- `orbit`: proves movement synchronization and confirms that one controlled entity keeps updating instead of standing still as a static spawn.
- `deathfx-cow`: proves lifecycle behavior at the moment of death and removal rather than only at spawn time.
- `metadata-dirty-zombie`: proves the runtime can capture an initial metadata baseline plus a later dirty metadata delta.
- `viewer-cycle-zombie`: proves the viewer add/remove lifecycle ends in a balanced destroy path.
- `attach-existing-zombie`: proves attachment to an existing Bukkit entity without duplicating it or losing identity.

For automation, call the matrix runner with one server id and one scenario id. A short command is enough:

```powershell
pwsh -NoProfile -File .\scripts\run-entity-matrix.ps1 -Server spigot-1.16.5 -Scenario attach-existing-zombie
```

The runner provisions the target server if needed, ensures the required runtime artifact is present in that server's `plugins` directory, starts the server with entity-matrix auto-run properties and environment variables, waits for the scenario outputs, then validates the required assertion keys from `scripts/entity-matrix/scenarios.json`. Move between representative ids such as `spigot-1.8.8`, `spigot-1.13.2`, `spigot-1.16.5`, `spigot-1.17.1`, `paper-1.19.2`, and `paper-1.21.11` when you want proof across old Spigot baselines, mid-era releases, and newer Paper runtimes.

## Details

Each successful or failed run writes into `target/entity-matrix/<server>/<scenario>/`. That path is important because it keeps evidence grouped by both the server id and the scenario id, which makes it easy to compare the same proof surface across runtimes without mixing files together.

`trace.json` is the event timeline. It includes the scenario id, the server id, and the ordered event list that the recorder wrote while the run executed. Read this file when you want to understand what happened first, what happened last, and where a failure probably started. An attach flow can leave an `attach-complete` event, and metadata work can leave events such as `metadata-initialized` or `metadata-delta`.

`assertions.json` is the pass or fail summary for the scenario-specific checks. The keys come from `EntityScenarioDescriptor` and `scripts/entity-matrix/scenarios.json`, so each stable scenario has a fixed shape. `orbit` expects keys such as `spawnCount`, `duplicateRegistrationErrors`, and `movementSyncObserved`. `attach-existing-zombie` expects `attachCount`, `duplicateSpawnCount`, `entityIdStable`, and `trackerRebound`. The runner also insists on `pass`, and it throws if a required key is missing or if `pass` is false.

When a run fails, start with `assertions.json`. If `pass` is false, the scenario did not satisfy its contract. If a key is missing, the scenario probably did not write the expected result shape at all. After that, open `trace.json` to see the last recorded step before the failure. The runner can also write a failure payload when the scenario crashes early, which shows up as an `autorun-failure` event with the exception type and message. That gives you a quick split between "the server booted and the scenario assertion failed" and "the scenario never completed cleanly enough to produce normal output."

Validating multiple server ids matters because a single successful local check only proves one runtime profile. `spigot-1.8.8` and `paper-1.21.11` do not exercise the same server family, Java level, or version-era assumptions. If `viewer-cycle-zombie` passes on one modern Paper server but fails on an older Spigot baseline, that is still a real compatibility problem. The matrix verification exists so you can run the same stable scenario ids across those profiles and keep evidence for each one, instead of trusting one server to stand in for the whole support range. Read [Version Support](VersionSupportExplained) for the runtime-profile side, and keep [Entity Sharp Edges and Tips](EntitySharpEdgesAndTips) close for the practical limits of what one passing run does and does not prove.
