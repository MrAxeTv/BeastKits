# Providers And Integrations

BeastKits core depends on registries rather than directly embedding every external plugin in kit logic.

## Provider contract

Economy, item, requirement, action, grant-trigger, and converter registrations are:

- namespaced;
- associated with an owning plugin;
- duplicate-safe;
- removable;
- automatically invalidated when the owner disables.

Grant triggers additionally receive start/stop lifecycle callbacks. BeastKits starts them only while READY, binds their emitter to the registered namespaced id, removes a provider whose start fails, and stops active triggers before scheduler ownership is torn down.

Custom authoritative storage is intentionally not an extension registry in API 0.1. The built-in providers carry internal payment, delivery, voucher, and request-id journals that a simple player-snapshot provider cannot reproduce safely.

A definition that requires a missing provider becomes unavailable with a typed reason. Required currency failures never reduce a price to zero.

## Economy providers

Initial provider ids are:

- EXP for player experience points;
- Vault for the active Vault economy;
- BeastTokens for an explicit BeastTokens currency id.

The optional reflection suite additionally probes these public contracts. `Provider: PlayerPoints`, for example, is normalized to the namespaced registry id `playerpoints:default`.

| Configured provider | Registry id | Currencies | Route |
| --- | --- | --- | --- |
| PlayerPoints | `playerpoints:default` | `Points`, `Default` | UUID integer API |
| TokenManager | `tokenmanager:default` | `Tokens`, `Default` | UUID integer API |
| Jobs | `jobs:default` | `Points`, `Default` | loaded Jobs player points |
| VotingPlugin | `votingplugin:default` | `Points`, `Default` | vote points |
| EliteMobs | `elitemobs:default` | `Currency`, `Default` | EliteMobs currency, maximum two decimals |
| CMI | `cmi:default` | `Money`, `Default` | guarded active Vault provider |
| ExcellentEconomy | `excellenteconomy:default` | `Money`, `Default` | guarded active Vault provider |
| UltraEconomy | `ultraeconomy:default` | `Money`, `Default` | guarded active Vault provider |
| RedisEconomy | `rediseconomy:default` | `Money`, `Default` | guarded active Vault provider |
| PEconomy | `peconomy:default` | `Money`, `Default` | guarded active Vault provider |

The Vault aliases register only when that exact plugin owns Vault's active economy service. If CMI is installed while another plugin owns Vault, `cmi:default` stays unavailable instead of charging the other balance. PlayerPoints, TokenManager, and VotingPlugin reject fractional or out-of-range integer amounts before mutation. Jobs and offline-data routes fail closed when their player record is not loaded.

Every transaction request has a process-local single-flight/idempotency guard. The authoritative claim request journal remains responsible for durable claim idempotency across restarts and servers; an external plugin API cannot provide a stronger guarantee than its own transaction contract.

Price configuration is always structured:

~~~yaml
Price:
  Provider: "BeastTokens"
  Currency: "Tokens"
  Amount: "1500"
~~~

## Item providers

Vanilla/exact serialized items are the baseline. Custom-item and head providers are adapters. A provider owns recognition, serialization, display conversion, and delivery reconstruction; the kit domain stores a stable provider id and provider payload.

| Configured provider | Registry id | Verified item lookup |
| --- | --- | --- |
| ItemsAdder | `itemsadder:default` | `CustomStack.getInstance(id).getItemStack()` |
| Oraxen | `oraxen:default` | `OraxenItems.getItemById(id).build()` |
| ItemEdit | `itemedit:default` | server-storage item id |
| MythicMobs | `mythicmobs:default` | modern and legacy item-manager routes |
| HeadDatabase | `headdatabase:default` | HeadDatabase API id |
| HeadDB | `headdb:default` | unsupported until a stable Bukkit ItemStack contract is verified |
| Skulls | `skulls:default` | `Skulls.getAPI().getSkullItem(numericId)` |
| zHead | `zhead:default` | owner-verified `HeadManager` service, then `createItemStack(id)` |

Every verified item route clones the factory result before changing it. Native `Item` appearance values are then applied as explicit overrides through the same capability-safe builder used for vanilla rewards. This includes name/lore, glow, damage, unbreakable, custom model data, flags, supported colors, head owner/texture, banner patterns, and armor trims. An option that the returned item or current server cannot represent fails clearly; it is never silently discarded. The external provider's factory material and identity remain authoritative.

HeadDB has had multiple unrelated products/release lines under the same name. BeastKits does not guess between them: the provider reports `API_MISMATCH` and remains unavailable until a specific installed line exposes a verified Bukkit item-factory contract. Skulls requires a numeric id. zHead additionally verifies that the `HeadManager` service is registered by the zHead plugin itself.

Missing required item providers fail validation. BeastKits does not turn a missing custom item into stone or paper.

## Detection diagnostics

`ExternalHookInstaller` returns an immutable report entry for every requested integration. States distinguish not installed, disabled, incompatible API, inactive Vault ownership, duplicate registration, and successful registration. Paid plugins are never compile-linked or shaded. A plugin disabling removes registrations owned by it, and an invocation already in flight rechecks that the hook remains enabled.

## PlaceholderAPI

When PlaceholderAPI is installed and enabled, BeastKits automatically uses it to resolve external variables in configured text and registers the `beastkits` expansion. No enable/register config switches are required. Placeholder requirements are one typed requirement among many, not the entire requirement system.

## BeastLib

BeastLib is a hard dependency and supplies YAML/formatting/version/item/NBT/update facilities plus relocated Triumph GUI. BeastKits never shades it. Scheduler use still follows the compatibility and Folia verification rules documented in [Lifecycle And Threading](../developers/lifecycle.md).

## Essentials and converters

Essentials may be detected for its converter/economy bridge after that adapter passes tests. Softdepend controls load ordering only; it is not proof that every version is supported.
