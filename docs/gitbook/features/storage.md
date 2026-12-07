# Storage And Player Data

## Player record

The provider-neutral record persists at least:

- UUID and profile id;
- canonical kit id;
- current level;
- claim and buy cooldown instants;
- total and per-level usages;
- purchased levels;
- last-claim time;
- revision/version;
- committed request ids needed for idempotency.

## Cache lifecycle

Each profile moves through LOADING, READY, DIRTY, and FLUSHING. A late load callback cannot overwrite a newer mutation. Claims while loading fail closed with a typed loading/not-ready result and translated message; they never perform a synchronous repository read.

GUI and claim hot paths read READY cache only. They never perform synchronous file, SQL, MongoDB, network, or Redis reads.

`Storage.Cache.MaximumProfiles` defaults to a hard 100,000-entry admission limit including in-flight loads and is restart-only. Online profiles unload on quit/kick only after every dirty generation has flushed. A failed unload flush keeps the dirty profile cached so a periodic flush or later unload can retry without losing data. Failed loads remove their entry immediately so they neither consume capacity nor poison a later retry. Reaching capacity fails a new load closed instead of evicting an active profile.

Placeholder eligibility projections are evicted on quit/kick, remote profile invalidation, successful reload, and disable. Completed projections and active refreshes each have a hard 10,000-entry process-local cap. Expired projections are removed, and an invalidated in-flight quote cannot publish itself later.

## Provider targets

The repository contract is designed for YAML, SQLite, H2, MySQL, MariaDB, PostgreSQL, and MongoDB. Redis is optional cache/invalidation/coordination with expiry, never authoritative storage.

## Runtime library ownership

BeastLib 1.6.31 is the compile-time and runtime owner of the shared storage libraries used by BeastKits. BeastKits declares the BeastLib shaded developer artifact as a hard provided dependency and does not package second copies. BeastLib's runtime loader uses the same versions and namespaces:

- SQLite JDBC 3.46.1.0 in its original `org.sqlite` namespace;
- MySQL Connector/J 9.7.0 and Protobuf 4.31.1;
- MariaDB Connector/J 3.5.10;
- MongoDB/BSON 3.12.14;
- H2 2.2.224;
- PostgreSQL JDBC 42.7.4 and Checker Qual 3.42.0;
- Jedis 5.2.0, Commons Pool 2.12.0, JSON-java 20240303, shared Gson 2.9.0, and shared SLF4J 2.0.17;
- HikariCP and the other existing BeastLib-managed facilities.

Relocation rules are also applied to references inside each applicable primary library. For example, Connector/J bytecode that references Protobuf is rewritten to `me.mraxetv.beastlib.lib.protobuf`, PostgreSQL references relocated Checker Qual, and Jedis references relocated Commons Pool, JSON-java, and Gson. SQLite deliberately remains in `org.sqlite` because Xerial's JNI binary requires the original class names; SLF4J remains in `org.slf4j`. A missing managed driver or client class fails storage startup closed rather than selecting a different provider.

BeastLib's shaded developer artifact contains these relocated classes for compilation. Its separate live-server export filters them out because the BeastLib startup loader supplies the same relocated versions dynamically.

H2 2.2.224 is intentional because it retains Java 8 bytecode compatibility. H2 2.4.240 has a Java 11 class-file floor and cannot be part of a BeastLib/BeastKits runtime that targets Java 8.

BeastKits loads `org.sqlite.JDBC` from BeastLib and no longer packages SQLite. BeastLib first uses an already visible original driver, such as the one bundled by some modern Paper builds, and dynamically loads its managed 3.46.1.0 driver without relocation when SQLite is missing on older Spigot or CraftBukkit servers.

A release must name which providers passed the shared contract suite. A config block or adapter class by itself is not a production-ready claim.

Local YAML, SQLite, and H2 are single-server choices. MySQL/MariaDB/PostgreSQL/MongoDB become network-safe only when their claim mutation and uniqueness semantics pass the cross-server tests.

## Durable history retention

Processed request ids and operation journals are retained indefinitely. BeastKits does not delete them by age or by an entry-count cap: forgetting an older request can allow that id to mutate state again, and deleting `PAYMENT_PENDING`, `PAYMENT_IN_PROGRESS`, `PENDING`, or `DELIVERING` can destroy the only safe recovery evidence. There is no automatic retention setting whose value weakens this guarantee.

Exact retention has a storage cost. YAML player files, SQL request/journal tables, and MongoDB player-kit documents grow with durable operation history. In particular, a very high-volume MongoDB record can eventually approach MongoDB's document-size limit; the datastore then rejects the write and BeastKits fails the operation closed instead of silently discarding history. Networks with high sustained mutation volume should monitor provider size and prefer a tested SQL provider until terminal journal details can be compacted behind permanent request tombstones. Manually deleting request or journal history removes duplicate/recovery protection and must not be treated as ordinary maintenance.

## SQL behavior

SQL tables use a composite unique or primary key across player UUID, profile, and kit id. Reward mutations execute direct asynchronous optimistic CAS statements with request-id journals; they are not acknowledged into a process-memory reward queue. Explicit offline API snapshot writes use `saveBatch`, while shutdown has a bounded dirty-cache flush and closes the pool.

MySQL and MariaDB share connection and pool values under `Storage.MySQL`; PostgreSQL uses `Storage.PostgreSQL`. SQLite and H2 expose their table prefixes in their own blocks. ConfigVersion 1 installations are backed up and migrate the former `Storage.SQL` block to `Storage.MySQL` without replacing its credentials. The former shared table prefix is copied to SQLite and H2, and former shared pool values are copied to PostgreSQL, so provider behavior remains stable. Never post config.yml with real credentials in support channels.

## Crash-safe paid mutations

Free and explicitly price-bypassed operations use the ordinary single CAS and create a `PENDING` delivery journal. A genuinely paid claim, purchase, or upgrade uses a two-CAS payment-intent protocol:

1. The repository advances only the record revision while copying every gameplay field unchanged, and creates `PAYMENT_PENDING` in the same atomic write. It does not mark the request processed yet.
2. BeastKits atomically claims `PAYMENT_PENDING` as `PAYMENT_IN_PROGRESS`, then asks the economy provider to withdraw using the operation request id.
3. Only after a successful withdrawal does the repository atomically replace the neutral record with the entitlement/cooldown/usage state, record the processed request id, and move the journal to `PENDING`.
4. Delivery/actions then use the existing `PENDING -> DELIVERING -> COMPLETED` journal path.

Consequently, a stop before withdrawal leaves `PAYMENT_PENDING` plus a logically unchanged player record. Recovery moves this state to `COMPENSATED` without charging: the missing atomic transition into `PAYMENT_IN_PROGRESS` proves the economy boundary was never entered. A stop while an external withdrawal may be running leaves `PAYMENT_IN_PROGRESS` plus the neutral record; recovery reports it as ambiguous and never guesses by retrying or automatically refunding. An operator first inspects the request and checks the external provider ledger, then uses `/bka recovery payment` with `charged` or `not-charged`. Charged proof reconstructs only the fingerprint-matching journaled mutation, commits it without another economy call, and leaves delivery `PENDING`; any changed context fails closed.

While either payment-intent state is unresolved, the repository rejects another mutation of that same player/profile/kit record. This prevents later gameplay from obscuring the revision and evidence needed for safe reconciliation.

If a known failed withdrawal returns normally, BeastKits moves the intent to `COMPENSATED`; no entitlement rollback is needed because none was exposed. If withdrawal succeeds but the final record revision conflicts, BeastKits requests the provider's idempotent refund. A successful refund compensates the intent; a failed or unverifiable refund retains `PAYMENT_IN_PROGRESS` for manual recovery. An ambiguous datastore response is read back: only a matching `PENDING` journal proves the paid mutation committed.

Memory and YAML protect each preparation/commit critical section with their record lock, JDBC performs record/request/journal changes in one transaction, and MongoDB updates the record and embedded journal in one document operation. The shared storage contract verifies invisible pre-charge state, state-gated commit, active-intent exclusion, charge-failure neutrality, and processed-request idempotency.

## Durable voucher ledger

Every authenticated voucher use reserves its signed serial in the authoritative repository before item consumption. The serial namespace is global: copying the same signed item to another player, profile, server, or even another voucher id cannot create another reservation. BeastKits stores a case-sensitive SHA-256 serial fingerprint rather than the raw signed serial.

Voucher MaximumRedemptions is a lifetime, repository-wide limit. Reservation, transaction creation, and limit changes share one critical section in memory/YAML and one transaction in SQL. MongoDB uses separate unique-serial/journal and conditional-counter operations; a partial failure conservatively over-counts and fails closed rather than allowing the configured maximum to be exceeded.

Each journal binds player, profile, request id, hashed serial, request fingerprint, grant-definition fingerprint, hand, metadata context, grant count/index, post-action index, consumed count, state, and timestamps. The raw authenticated serial is never persisted. The state machine is:

- `RESERVED`: item mutation has not begun; a new verified interaction with that physical item may continue it.
- `CONSUME_IN_PROGRESS`: item mutation may have happened; restart converts this to `AMBIGUOUS` and never guesses.
- `CONSUMED` / `GRANTING`: item consumption is known and deterministic child claims may resume.
- `ACTIONS_PENDING`: every child claim committed and the next indexed post-action is safe to start.
- `ACTIONS_IN_PROGRESS`: that post-action may have executed; a restart changes it to `AMBIGUOUS` and never replays it automatically.
- `COMPLETED`: every child claim and post-action reached a durable terminal checkpoint.
- `COMPENSATED`: an untouched item and limit slot were safely compensated.
- `AMBIGUOUS`: automation is disabled until manual reconciliation.

YAML stores reservations, counts, and `Transactions` under `Storage.YAML.Directory/_voucher-redemptions.yml` (`Data/Players/_voucher-redemptions.yml` by default) and replaces it atomically. It is still a single-server provider; filesystem atomic replacement is not distributed coordination. SQL creates voucher-redemption, voucher-counter, and voucher-transaction tables. MongoDB stores the journal with the unique serial document. A compensated Mongo serial remains a conservative anti-replay tombstone because deleting it across a non-transactional counter boundary could permit unsafe reuse. Shared MySQL, MariaDB, or PostgreSQL is the intended choice for a multi-server network after its live provider contract has passed.

Player join/startup recovery scans voucher journals together with ordinary delivery journals. `CONSUMED`, `GRANTING`, and `ACTIONS_PENDING` records resume only when the current voucher definition has the exact stored fingerprint. Each action is claimed before execution and checkpointed afterward, so completed earlier actions are never replayed. A missing or changed definition is marked `AMBIGUOUS`; BeastKits never applies a different grant/action plan to an already consumed voucher.

`/bka recovery voucher` is the explicit ambiguity boundary. `item-present` releases the serial and lifetime slot only before any confirmed consumption/grant; `item-consumed` advances to `CONSUMED` without mutating the inventory again. `action-executed` skips the one claimed action, while `action-not-executed` makes that exact action recoverable. Every decision checks the current state, stored definition fingerprint, keyed local gate, and distributed lease immediately before its compare-and-set transition.

## Flush behavior

Reward claims, purchases, upgrades, and voucher reservations write directly to the authoritative repository before external delivery. `Storage.Flush.Interval` applies only to snapshots dirtied through the offline player-data API. It does not defer or acknowledge reward mutations in memory.

Provider-native bulk APIs use asynchronous repository batches. A one-player multi-kit admin reset is intentionally serialized per literal kit id through the shared keyed mutation gate and distributed lease; it never acquires a manager-wide lock or writes a stale cached profile over newer state.

## Redis and MultiPaper

Redis may broadcast invalidations, cache safe snapshots, or coordinate a tested distributed lock. It does not replace the durable database. Cross-server claims need an atomic authoritative mutation or proven coordination; a local keyed lock protects only one process.

For an online player, a remote invalidation first removes the stale profile and eligibility projection, then schedules an authoritative asynchronous profile reload. Durable records published while that reload is in flight are revision-merged into the load result. Offline profiles remain unloaded until join.

Every authoritative gameplay mutation—including neutral payment preparation and paid entitlement commit—publishes a best-effort Redis invalidation after updating the local cache. The durable commit remains authoritative if notification transport fails; a later CAS revision conflict still fails stale work closed.

The invalidation subscriber reconnects indefinitely with exponential delays from 250ms through a hard 30s maximum and exposes `STOPPED`, `CONNECTING`, `CONNECTED`, `BACKING_OFF`, and `CLOSED` health. API and diagnostic capability reports advertise Redis/cross-server coordination only while the initial Redis handshake has succeeded and this subscriber is currently `CONNECTED`; reconnect and backoff states fail the advertised capability closed. `Storage.Redis.LeaseTimeout` defaults to 30 seconds, rejects values below one second, and active leases renew every one-third of their TTL. A renewal error or token mismatch marks local lease health lost and stops renewal.

Immediately before an ordinary player-record CAS, paid neutral preparation CAS, paid entitlement commit CAS, request-owned compensation CAS, or voucher serial reservation, the Redis adapter token-compares and renews the lease in one script. It also revalidates ownership before moving an intent into `PAYMENT_IN_PROGRESS`. A false result, missing local lease, or Redis error fails that datastore mutation closed. This is a precondition check, not a fencing token: Redis verification and the separate database mutation cannot be one atomic transaction, so authoritative revisions, unique constraints, request ids, and journal state transitions remain mandatory. Live Redis outage/partition testing is still required before a release can claim proven network safety.

## Contract tests

Every provider must pass duplicate prevention, atomic mutation, paid-intent neutrality/commit, revision conflict, batch save, reload, shutdown, migration, voucher serial uniqueness, lifetime-limit concurrency, transaction CAS, restart progress, compensation, and failure/retry tests before release documentation marks it ready.
