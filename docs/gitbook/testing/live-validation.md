# Live Validation

Maven tests prove the isolated contracts, but they do not certify a server distribution, Minecraft version, Java runtime, external provider, or network topology. A compatibility claim may move to `CERTIFIED` only after the applicable live phases below pass with exact artifact identities recorded.

## Status vocabulary

- `NOT_RUN`: no live evidence has been collected.
- `BLOCKED`: a named prerequisite is missing or deliberately withheld.
- `STARTUP_PASS`: clean enable, validation, diagnostics, restart, and shutdown passed.
- `FUNCTIONAL_PASS`: the player-facing functional checklist also passed.
- `STORAGE_PASS`: the configured repository and its failure/recovery cases passed.
- `HOOK_PASS`: the named real integration passed its applicable scenarios.
- `CERTIFIED`: every phase required for the advertised claim passed; this is never inferred from compilation alone.
- `FAILED`: a reproducible live failure exists and its evidence/run id is recorded.

## Platform matrix

The rows are deliberately unclaimed until evidence exists. One run may cover multiple phases, but each result must identify exactly what was exercised.

| Target | Distribution | Required Java | Startup | Functional | Storage/hooks | Certification notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1.8.8 | Spigot `git-Spigot-21fe707-741a1bd` | OpenJDK 17.0.0.1 (tested) | STARTUP_PASS | NOT_RUN | NOT_RUN | Run `spigot-1.8.8-20260805-02` covers console startup, validation, reload rollback, restart, and shutdown only. Player-facing legacy behavior is not certified. |
| 1.12.2 | Spigot | Record exact runtime | NOT_RUN | NOT_RUN | NOT_RUN | Legacy midpoint. |
| 1.16.5 | Spigot or Paper | Record exact runtime | NOT_RUN | NOT_RUN | NOT_RUN | Middle-version compatibility target. |
| 1.18.2 | Paper | Record exact runtime | NOT_RUN | NOT_RUN | NOT_RUN | Java/runtime transition target. |
| 1.20.2 | Spigot and Paper | Record exact runtime | NOT_RUN | NOT_RUN | NOT_RUN | Compile-API baseline; test both distributions when both are advertised. |
| Current | Paper | Record exact runtime | NOT_RUN | NOT_RUN | NOT_RUN | Record the exact Minecraft and Paper build, never only `latest`. |
| Current | Purpur | Record exact runtime | NOT_RUN | NOT_RUN | NOT_RUN | Record the exact Minecraft and Purpur build. |
| Current | MultiPaper, two servers | Record exact runtime | NOT_RUN | NOT_RUN | NOT_RUN | Requires shared authoritative storage plus tested cross-server mutation visibility and concurrency. |
| Current | Folia | Record exact runtime | BLOCKED | NOT_RUN | NOT_RUN | Do not advertise or add `folia-supported` until the complete BeastKits and BeastLib scheduling path passes. |
| 26.2 | Paper `26.2-48-main@87c4d42` (alpha) | OpenJDK 26.0.1 (tested) | STARTUP_PASS | NOT_RUN | NOT_RUN | Run `paper-26.2-clean-20260806-02` covers console startup, command registration, validation, reload rollback, restart, and shutdown only. Player-facing behavior is not certified. |

## Server-instance checklist

Create a clean, isolated instance. Do not reuse a production directory or a test directory containing unrelated plugins.

### Identity and isolation

- Assign a unique run id and UTC timestamp.
- Record OS, distribution, Minecraft/build number, server-jar SHA-256, Java vendor/version, and JVM arguments.
- Record BeastKits version, byte length, and SHA-256.
- Record BeastLib version, byte length, and SHA-256. Confirm the jar contains the scheduler API required by BeastKits.
- List every installed plugin and its version. Start with only BeastLib and BeastKits for platform startup evidence.
- Use a fresh plugin data directory, world, unused port, and non-production credentials.
- Retain `logs/latest.log`, generated BeastKits configuration, validation output, diagnostics output, and crash reports under the run id.

### Startup, validation, and restart

1. Start from an empty BeastKits data directory and wait for the explicit BeastKits `READY` message.
2. Confirm BeastLib loads first and neither plugin reports linkage, verification, scheduler, YAML, or class-version errors.
3. Run `version`, `plugins`, `/bka validate`, and `/bka diagnostics`; save the complete console output.
4. Confirm generated native files use `ConfigVersion` and one-based GUI positions. Slot `1` is top-left; slot `0` is invalid.
5. Run `/bka reload`, then deliberately test a malformed candidate and confirm the previous runtime stays usable after rollback.
6. Stop normally and confirm menus/tasks/providers close and dirty data flushes without an exception or forced kill.
7. Restart the same instance and repeat validation/diagnostics to catch persistence and migration failures.

`STARTUP_PASS` requires clean first boot, command execution, normal shutdown, and clean restart. A process exit alone is insufficient.

### Player functional phase

- Exercise `/beastkit`, `/beastkit <kit>`, `/beastkitpreview <kit> [level]`, and the applicable `/bka` commands with operator and non-operator accounts.
- Verify main/category/preview menus, paging, reveal animation, back/close, one-based placement, and no item movement from previews.
- Rapid-click and double-click claims, purchases, upgrades, navigation, and vouchers. Confirm one physical interaction cannot commit twice.
- Verify cooldowns, usage limits, permissions, requirements, chance, full inventories, overflow policies, armor replacement, and offhand behavior where supported.
- Verify EXP and every installed real economy adapter, including insufficient funds and provider disable during an operation.
- Verify main-hand/offhand voucher deduplication, signed identity, restart recovery, and explicit reconciliation of ambiguous item/action states.
- Verify automatic grants and automatic PlaceholderAPI registration, loading, unknown-id, numeric, boolean, and per-kit placeholder behavior when PlaceholderAPI is installed.

### Storage and network phase

- Run the shared cases against YAML, SQLite, H2, MySQL, MariaDB, PostgreSQL, and MongoDB before calling a provider production-ready.
- Test startup migration, join/quit, dirty flush, reconnect, shutdown during a write, duplicate request ids, journal recovery, bulk reset, and concurrent claims.
- For network claims, use at least two servers with an authoritative shared backend. Test Redis invalidation, lease contention, disconnect, partition, and recovery. Redis must never become authoritative.
- Never retry an ambiguous payment withdrawal or voucher consume/action automatically. Preserve request ids and unresolved journal evidence.

## Evidence records

Append one subsection per run. Record partial results honestly; later functional work may promote a row without rewriting the earlier evidence.

### spigot-1.8.8-20260805-02

- Result: `STARTUP_PASS`; functional, storage, hook, cross-server, and general compatibility certification remain `NOT_RUN`.
- Date/timezone: 2026-08-05, Europe/Zagreb.
- Isolation: fresh world and plugin data, loopback `127.0.0.1:25578`, offline mode, only BeastLib and BeastKits installed.
- Server: Spigot `git-Spigot-21fe707-741a1bd`, Minecraft 1.8.8, API `1.8.8-R0.1-SNAPSHOT`; 20,957,040-byte jar; SHA-256 `8BDD1B5976B2DF84AF0BE875ADD19EE47E7736E563F5A44FDEAB467704BF09CF`.
- Runtime: OpenJDK 17.0.0.1; `-Xms128M -Xmx768M`; BeastLib's managed runtime libraries were bootstrapped on the first start.
- BeastLib: 1.6.23 shaded Core; 17,572,677 bytes; SHA-256 `BBD869E1D333632E0CFEA84EBF09D181870393F04B613EA1DA1EB1C93566D1E4`.
- BeastKits: 0.1.0-SNAPSHOT; 28,303,774 bytes; SHA-256 `00CBD806BDF8B8E819C13913FECA04E0F96C85F5D08A48FADFFCA8BFC16B2252`.
- First boot reached `READY` with 3 kits, YAML storage, and 20 enabled extension providers. `/bka validate` reported 0 errors and 0 warnings, diagnostics reported `READY`, and a valid `/bka reload` loaded 3 kits, 1 category, and 2 vouchers.
- Every generated managed YAML file had `ConfigVersion: 1`; no configured slot, position, or range used zero.
- Normal shutdown completed. The same instance restarted cleanly and again validated with 0 errors and 0 warnings.
- Rollback evidence: the test copy of `Menus/kits-menu.yml` was temporarily changed to invalid `Menu.Rows: 0`. Reload rejected the candidate, diagnostics still reported the previous runtime as `READY`, the test file was restored to `6`, and reload plus validation then succeeded.
- Expected test-environment warnings were limited to Jansi console initialization and the deliberately isolated offline-mode server. No unexpected BeastKits or BeastLib warning/exception occurred in the passing runs.
- Maintainer evidence for this run includes the first boot and restart/rollback console logs.

Earlier diagnostic attempts with the installed Java 8u44 and Java 11.0.0.2 runtimes could not complete BeastLib's first-start HTTPS library bootstrap. They exposed a legacy-Bukkit dependency-state edge case: Bukkit still reported BeastLib as enabled after its `onEnable` failed. BeastKits now probes BeastLib's completed managed-service publication and fails closed instead of reaching `READY`. This is recorded as diagnostic evidence, not as a successful runtime row or a claim that Java 17 is a universal minimum.

### paper-26.2-legacy-data-20260805-01

- Result: diagnostic configuration failure; this was not a platform result because the instance did not meet the isolation checklist.
- Server: Paper 26.2 build 48 alpha (`87c4d42`), Java 26.0.1. The instance contained many unrelated plugins and an existing historical BeastKits data directory, so it did not meet the isolation checklist.
- Startup rejected 33 files under `Kits/` for missing native integer `ConfigVersion`. Inspection showed 31 zero-byte legacy files and two item-only legacy files; none contained the required native `Kit` object. Root-level `kits-menu.yml`, `preview-menu.yml`, and `messages.yml` identified the historical BeastKits layout.
- Adding `ConfigVersion: 1` was rejected as a remedy because those files would still be incomplete native definitions and their original evidence would be changed.
- The managed configuration loader previously reached its resource update before recognizing the incompatible layout. A preflight now detects the legacy root markers before any resource installation or auto-update, refuses to modify the directory, and explains that automatic legacy conversion is unavailable.
- Isolated verification `paper-26.2-legacy-preflight-20260806-01` copied the three root markers into a fresh loopback instance. The corrected build emitted one actionable exception, installed no native BeastKits resources, left all three marker files byte-for-byte unchanged, and shut down normally.

### paper-26.2-clean-20260806-02

- Result: `STARTUP_PASS`; functional, storage, hook, cross-server, and general compatibility certification remain `NOT_RUN`.
- Date/timezone: 2026-08-06, Europe/Zagreb.
- Isolation: fresh world and plugin data, loopback `127.0.0.1:25581`, offline mode, only BeastLib and BeastKits installed.
- Server: Paper `26.2-48-main@87c4d42`, Minecraft 26.2, API `26.2.build.48-alpha`; 61,728,255-byte jar; SHA-256 `B8B4396605F6D37E7184C7B4D75E303CCD51A59D1287ECC3B0F07E29908C4D04`.
- Runtime: OpenJDK 26.0.1; `-Xms128M -Xmx768M`.
- BeastLib: 1.6.23 shaded Core; 17,572,677 bytes; SHA-256 `BBD869E1D333632E0CFEA84EBF09D181870393F04B613EA1DA1EB1C93566D1E4`.
- BeastKits: 0.1.0-SNAPSHOT; 28,305,749 bytes; SHA-256 `AF3C2DE7CA108C21092B7A16338931D6113EFCA0E0C155CE75CD80190269C850`.
- The first clean-data attempt exposed Paper's command-map entry iterator rejecting `Iterator.remove()`. BeastKits now snapshots its owned keys and removes them through conditional key-based map operations. A focused unsupported-iterator regression test covers that path.
- The corrected first boot reached `READY` with 3 kits, YAML storage, and 20 enabled providers. Validation reported 0 errors and 0 warnings, diagnostics reported `READY`, and a valid reload loaded 3 kits, 1 category, and 2 vouchers.
- Normal shutdown completed. The same instance restarted cleanly and again reported `READY`, 0 validation issues, YAML storage, and 20 enabled providers.
- Rollback evidence: `Menus/kits-menu.yml` was temporarily changed from `Menu.Rows: 6` to `0` using the isolated test copy. Reload rejected the candidate, diagnostics confirmed the previous runtime remained `READY`, the file was restored to `6`, and reload plus validation succeeded before normal shutdown.
- Expected environment/compatibility warnings were Paper's offline-mode notice, legacy-material/api-version notice for a Java-8/1.8-compatible plugin descriptor, Paper's bundled profiler/version notices, and BeastLib's existing stdout nag. No unexpected BeastKits exception occurred in the passing build.
- Maintainer evidence for this run includes the first boot and restart/rollback console logs.
