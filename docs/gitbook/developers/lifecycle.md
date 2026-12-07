# Lifecycle And Threading

## Plugin states

BeastKits exposes LOADING, READY, RELOADING, SHUTTING_DOWN, and DISABLED.

The API may be discoverable during onLoad, but stateful operations return a documented not-ready result until READY. Code must not infer readiness from a non-null singleton.

## Enable order

Startup initializes in dependency order:

1. Completed BeastLib enable state plus platform and scheduler services.
2. Candidate configuration and validation.
3. Definition registries.
4. Storage provider.
5. Player cache.
6. Hook/provider registries.
7. Claim, purchase, upgrade, and voucher services.
8. Commands and listeners.
9. GUI and the automatically detected PlaceholderAPI expansion.
10. Automatic grant triggers.

If a required stage fails, later stages do not register partially. BeastKits does not trust Bukkit's dependency `isEnabled` flag alone on legacy servers: it also probes the BeastLib API facade that is published at the end of BeastLib initialization. If BeastLib aborts while loading its managed runtime libraries, BeastKits stays out of `READY`, disables itself, and exposes no operation commands.

## Atomic reload

Only READY can enter RELOADING. The transition is an atomic gate: a second reload request returns NOT_READY immediately and is never queued or interleaved with the active reload.

Definitions, config.yml, the selected language document, runtime settings, effect profiles, commands, menus, automatic grants, PlaceholderAPI, the periodic flush task, and the update checker are prepared as one candidate. Automatic-grant kit ids resolve against that immutable candidate definition snapshot, not the public registry hidden while the lifecycle is `RELOADING`. Old menus, listeners, and the old flush task remain owned and usable until the candidate commits. If any live apply step fails, BeastKits restores every checkpoint, including the former definition revision and command registrations, before returning FAILED. Success then disposes the retained old participants without duplicating listeners or repeating tasks.

Changes to Storage.Provider, Settings.DefaultProfile, and (while Redis is enabled) Settings.ServerId remain restart-only and reject the candidate before live mutation. Reload is idempotent and shutdown cannot be overwritten back to READY by a late reload completion. If shutdown begins while an accepted reload is preparing or applying, the transaction rolls back, never commits or publishes the candidate definition, and its returned stage still reaches a terminal result.

## Disable

Disable:

1. Enters SHUTTING_DOWN and rejects new mutations.
2. Closes and disposes menus.
3. Stops lifecycle-owned grant-trigger providers and cancels scheduled work.
4. Flushes dirty profiles in batches with a bounded wait.
5. Closes pools and clients.
6. Unregisters commands, providers, listeners, placeholders, and Bukkit services.
7. Clears BeastKitsAPI/BeastKitsBootstrap references.
8. Enters DISABLED.

Calling cleanup twice is safe.

## Thread ownership

Cached definition reads and documented READY-cache status reads may be synchronous. Offline/storage operations return CompletionStage on the Java 8 API.

Player/entity, inventory, GUI, title, sound, particle, firework, and player command work runs on the owning entity/server thread. Location and world effects run on the owning region thread. Global server operations run on the global scheduler. File, SQL, MongoDB, Redis, network, and CPU-heavy parsing run asynchronously.

Long work is never moved off-thread and followed by unsafe Bukkit calls. Continuations explicitly return to the correct scheduler domain.

## Folia gate

Do not add folia-supported metadata until BeastKits and the entire BeastLib dependency path pass scheduler-domain tests. A BukkitScheduler wrapper alone is not a Folia abstraction.
