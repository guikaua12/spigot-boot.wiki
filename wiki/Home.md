# Spigot Boot Custom Entities Wiki

Reading raw API types is not the fastest way to understand why the custom entity runtime exists. These pages show what the entity system is for, what control it gives you over spawning, tracking, and synchronization, and how to prove the behavior on real Spigot and Paper server versions instead of trusting one local happy path.

- **Getting Started**
  - **[Entities](EntitiesExplained)**, the quickest way to see why this runtime exists at all, when plain Bukkit spawning stops being enough, and where packet, metadata, and attach control start paying off.
- **Core Runtime**
  - **[Entity Templates](EntityTemplatesExplained)**, turn repeated spawn setup into a named reusable blueprint so your plugin can keep one authoritative entity definition instead of copying builder code everywhere.
  - **[Spawning and Controllers](SpawningAndControllersExplained)**, get from a first controlled spawn to live per-tick behavior fast, with a clear split between what an entity looks like now and what it keeps doing later.
- **Behavior Control**
  - **[Packet and Tracker Control](PacketAndTrackerControlExplained)**, learn how viewer lifecycle, spawn and destroy balance, and sync publication become something you own instead of something you hope the server guessed right.
- **Synchronization**
  - **[Metadata Synchronization](MetadataSyncExplained)**, see how full metadata baselines and later dirty deltas keep names, equipment, effects, and living state coherent for every viewer.
- **Lifecycle Variants**
  - **[Attaching and Wrapping](AttachingAndWrappingExplained)**, start from an entity that already exists in the world and still take runtime ownership without losing identity or tracker coherence.
- **Version Support**
  - **[Version Support](VersionSupportExplained)**, understand how runtime-profile-aware adapter selection, support checks, and real server coverage keep entity features grounded across old Spigot and modern Paper releases.
- **Verification**
  - **[Entity Testing and Matrix Verification](EntityTestingAndMatrixVerificationExplained)**, move from ad-hoc local checks to retained `trace.json` and `assertions.json` evidence that proves each target on the versions you care about.
- **Advanced Topics**
  - **[Entity Sharp Edges and Tips](EntitySharpEdgesAndTips)**, read the practical caveats early so you can avoid legacy traps, unsupported assumptions, and one-server conclusions before they turn into bugs.
