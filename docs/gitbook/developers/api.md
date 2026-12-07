# Java API

The beastkits-api Maven artifact is the stable integration surface. It exposes immutable domain views, typed requests/results, CompletionStage for offline work, provider registries, and Bukkit events. It does not expose core implementation classes, mutable storage maps, BoostedYAML documents, or BeastLib's relocated internals.

## Lookup

Static convenience lookup:

~~~java
import me.mraxetv.beastkits.api.BeastKits;
import me.mraxetv.beastkits.api.BeastKitsAPI;

if (BeastKitsAPI.isAvailable()) {
    BeastKits kits = BeastKitsAPI.get();
}
~~~

Available methods are:

- BeastKitsAPI.getOptional()
- BeastKitsAPI.getOptional(Plugin caller)
- BeastKitsAPI.get()
- BeastKitsAPI.isAvailable()

Integrations may also load BeastKits.class through Bukkit ServicesManager. A non-null API can exist during LOADING; inspect getLifecycleState() before stateful operations.

Core publishes and removes the facade with BeastKitsBootstrap.publish(Plugin, BeastKits) and unpublish(Plugin, BeastKits). Publication is serialized and repeating the same owner/API pair is idempotent. Disable cleanup always clears the static facade even if Bukkit service unregistration throws. Integrations should never call those lifecycle methods.

## Service access

BeastKits exposes:

| Method | Responsibility |
| --- | --- |
| getApiVersion() | Semantic public API version |
| getImplementationVersion() | Running core plugin version |
| getLifecycleState() | LOADING, READY, RELOADING, SHUTTING_DOWN, or DISABLED |
| getCapabilities() | Tested runtime/platform feature view |
| kits() | Immutable kit registry |
| levels() | Immutable level registry |
| categories() | Immutable category registry |
| vouchers() | Immutable voucher registry |
| definitions() | Definition CRUD/snapshot operations |
| playerData() | Ready-cache and asynchronous offline progress operations |
| eligibility() | Eligibility, quote, and no-mutation simulation |
| claims() | Claim requests and results |
| purchases() | Purchase quotes and requests |
| upgrades() | Upgrade quotes and requests |
| voucherService() | Authenticated, idempotent voucher redemption |
| grants() | Explicit automatic and administrative grants |
| menus() | Main/category/preview opening service |
| reload() | Validation and atomic reload service |
| providers() | Economy, item, requirement, action, grant-trigger, and converter registries |

## Thread contract

Cached registry and capability views may be read synchronously. Offline player data, durable storage, reload, and bulk operations return CompletionStage. Method Javadocs state whether completion occurs on an internal executor; callers must schedule Bukkit work back onto its correct platform domain.

Never join or get a CompletionStage on a server or region thread.

## Providers

Provider ids are namespaced and registrations include the owning Plugin. Duplicate registration is rejected. The registry removes an owner's providers when that plugin disables.

Grant-trigger providers are lifecycle-owned. Registrations made before READY start when startup completes; registrations made while READY start immediately. Owner disable or BeastKits shutdown invokes the provider's idempotent stop stage. A failed start removes the registration. The supplied emitter rewrites the request trigger id to the registration id, so a provider cannot impersonate another trigger. Per-trigger settings are read from `Providers.GrantTriggers.<namespace>.<value>.Settings`.

The 0.1 API deliberately does not expose a custom authoritative-storage registry. A snapshot-only save/load interface cannot preserve BeastKits payment intents, delivery outboxes, global voucher serials, action checkpoints, or permanent request-id tombstones. YAML, SQLite, H2, MySQL, MariaDB, PostgreSQL, and MongoDB remain core storage choices. A third-party storage SPI will be added only with the full durable contract and shared provider tests.

Economy amounts use BigDecimal. A quote contains provider id, currency id, amount, availability, and typed denial information.

## Results and simulation

Eligibility and quote methods do not mutate state. Claim, purchase, upgrade, voucher, and grant calls accept immutable request objects with a request id and return typed results. One UUID belongs to exactly one semantic input set; reusing it with another player/profile, kit/voucher, level, mode, bypass policy, or metadata payload fails closed. Do not infer success from a message string.

`SUCCESS`, committed `PARTIAL_SUCCESS`, and a committed/replayed `DUPLICATE` are not interchangeable display strings. `PARTIAL_SUCCESS` means authoritative state/payment/delivery committed but a later action failed; consumers must warn without retrying the reward.

Never infer commitment from `OperationStatus.DUPLICATE`. A duplicate can replay an uncommitted denial or conflict as well as a committed result. Read `isCommitted()` from the concrete claim, purchase, upgrade, grant, or voucher result. The legacy `OperationStatus.isCommittedSuccess()` helper is deprecated and intentionally returns `false` for every `DUPLICATE` status.

Player-facing operation messages intentionally expose stable failure categories and provider ids, not raw database, Redis, or third-party exception text. Failure events retain the original throwable for trusted server-side diagnostics; integrations must not echo that throwable to players without their own redaction.

Voucher results additionally expose `VoucherRecoveryState` through `getRecoveryState()` and `requiresAdministratorReconciliation()`. `RESERVED` means the item is known untouched but the serial remains held; `CONSUMED_RECOVERABLE` means deterministic grant recovery is pending; `COMPLETED` is terminal; and `RECONCILIATION_REQUIRED` means callers must not retry or replace the item automatically. This explicit state is authoritative—`consumedItems == 0` does not prove an item was untouched when consumption failed without a receipt.

Normal integrations should not construct an unrestricted force request. Select explicit bypass flags and record why they are needed.

## Versioning

The API follows semantic versioning. During `0.y.z`, compatibility is guaranteed within the same `0.y` line; `0.2.0` may intentionally change the development contract. Release versions sort above their prereleases, and numeric prerelease identifiers use numeric ordering. Released binary contracts are checked before publication. A member is deprecated before removal; main-branch convenience changes cannot silently break consumers compiled against a tag.

The API module publishes its normal jar plus attached `-sources.jar` and `-javadoc.jar`. `api/CHANGELOG.md` records public changes. The first published 0.1.0 artifact becomes the japicmp baseline for subsequent 0.1.x releases.
