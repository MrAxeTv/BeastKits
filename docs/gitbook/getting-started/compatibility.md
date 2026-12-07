# Compatibility

BeastKits is designed without NMS or CraftBukkit version-package imports and compiles against Spigot API 1.20.2 while emitting Java 8 bytecode. Legacy and future-server behavior is isolated behind capability adapters.

## Target matrix

The engineering target is Minecraft 1.8.8 through 26.2 across CraftBukkit, Spigot, Paper, Purpur, MultiPaper, and Folia where the required behavior exists. A target is marked supported only after its applicable smoke suite passes.

The minimum maintained smoke set is:

- 1.8.8
- 1.12.2
- 1.16.5
- 1.18.2
- 1.20.2
- current Paper
- current Purpur
- Folia
- 26.2 when a testable build exists

Release notes must distinguish tested support from an untested target. Unknown future versions are treated as unknown capabilities; optional features are disabled safely instead of assuming the newest known behavior.

The status vocabulary, current unclaimed matrix, server-instance checklist, and evidence-record format are maintained in [Live Validation](../testing/live-validation.md). Compilation or an isolated unit test never promotes a platform row by itself.

The recorded Paper 26.2 alpha build has passed the console-only startup phase, including dynamic command replacement and reload rollback. That result does not certify player-facing item, GUI, delivery, hook, or storage behavior on 26.2.

## Legacy adaptation

Adapters cover materials, sounds, particles, titles, the absence of offhand, the absence of custom model data, hex colors, and modern item components. The default configs include LegacySound, LegacyParticle, or LegacyData examples where a fallback is useful.

MiniMessage and RGB input can be downsampled to the nearest safe legacy color. Unsupported interactive text events are stripped when configured.

## Folia

The plugin descriptor intentionally has no folia-supported flag. BeastLib's historical Bukkit scheduler wrapper is not sufficient evidence of Folia safety.

Folia support requires the complete dependency path to route:

- player and entity work to the owning entity scheduler;
- location work to its region scheduler;
- global work to the global scheduler;
- database, file, network, and Redis work away from region threads;
- delayed and repeating work through lifecycle-owned task handles.

Only after those paths and menu/effect behaviors pass Folia tests may folia-supported metadata and a support claim be added.

## Multi-server behavior

YAML, SQLite, and local H2 are single-server providers. Redis alone does not turn them into network storage. Cross-server claims need an authoritative backend with an atomic mutation or tested distributed coordination; local Java locks cannot prevent a claim racing on two servers.
