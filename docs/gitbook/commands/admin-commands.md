# Admin Commands

Main label: /BeastKitsAdmin  
Alias: /bka  
Root permission: BeastKits.Admin

Bukkit command labels are case-insensitive. Documentation keeps the product capitalization for readability.
The `BeastKitsAdmin` primary label is fixed. Its aliases, permission, and enablement remain configurable under config.yml → Commands.Admin.

## Validation and lifecycle

| Command | Permission | Purpose |
| --- | --- | --- |
| /bka help [page] | BeastKits.Admin | Show available administrator commands |
| /bka validate [all\|file] | BeastKits.Admin.Validate | Parse and cross-check configuration without swapping runtime state |
| /bka reload | BeastKits.Admin.Reload | Build a complete candidate, validate it, and atomically swap only on success |
| /bka diagnostics | BeastKits.Admin.Diagnostics | Show lifecycle, providers, cache occupancy/states, and storage health |

A failed reload leaves the old immutable configuration active. Validation reports include file, path, submitted value, severity, message, and a suggested correction.

## Kit definitions

| Command | Permission | Purpose |
| --- | --- | --- |
| /bka create <kit> | BeastKits.Admin.Create | Create a new, disabled-safe kit template |
| /bka edit <kit> [level] | BeastKits.Admin.Edit | Review a thread-safe exact snapshot of your inventory before saving |
| /bka capture <kit> [level] | BeastKits.Admin.Edit | Immediately capture inventory, armor, and off-hand exact items |
| /bka delete <kit> confirm | BeastKits.Admin.Delete | Back up and delete a definition |
| /bka clone <kit> <new-id> | BeastKits.Admin.Clone | Copy a definition without reusing its id |
| /bka rename <kit> <new-id> | BeastKits.Admin.Rename | Rename and update validated native references |

Ids use letters, numbers, underscores, and hyphens. Comparison is case-insensitive, so Trailblazer and trailblazer cannot coexist.

The editor clones the administrator's inventory before opening; it never moves the real stacks. Inventory positions 1 through 36 remain one-based preferred delivery positions, while armor and off-hand retain their typed equipment destinations. Click a captured item to include or exclude it. Closing without saving changes nothing. Saving uses the exact-item provider, validates the target level, creates an API backup, and swaps the definition only when the complete candidate remains valid.

## Grants and player progress

| Command | Permission | Purpose |
| --- | --- | --- |
| /bka give <player> <kit> [level] [NORMAL\|ADMIN\|FORCED] | BeastKits.Admin.Give | Run an explicit claim mode |
| /bka open <player> [main\|category:id\|preview:kit:level] | BeastKits.Admin.Open | Open the main, category, or preview menu |
| /bka reset <player\|uuid> <kit\|all> <cooldown\|usages\|purchases\|all> [profile] | BeastKits.Admin.Reset | Reset selected persisted progress |
| /bka setlevel <player\|uuid> <kit> <level\|0> [profile] | BeastKits.Admin.SetLevel | Set owned level; level 0 clears ownership |

Normal grant mode uses normal eligibility. Force mode can bypass configured gameplay checks, but it does not bypass player-data readiness, idempotency, thread ownership, item validity, or persistence safety. Every bypass is represented in the request metadata. A committed grant whose post-delivery action fails is reported with `Admin.GivenPartial` and its request id; it is never presented as a safe-to-repeat failed grant.

Offline mutations accept a known player name or an explicit UUID. Storage reads and compare-and-set writes remain asynchronous, use the same per-player/profile/kit local mutation gate and distributed lease assertions as gameplay operations, invalidate stale cache entries, and publish cross-server invalidation. Resetting every record enumerates the authoritative profile and removes each literal kit id through that guarded path; a real kit id named `all` is never interpreted as a repository sentinel.

## Durable recovery

| Command | Permission | Purpose |
| --- | --- | --- |
| /bka recovery inspect <player\|uuid> <request-id> | BeastKits.Admin.Recovery | Inspect an ordinary operation or voucher journal without mutating it |
| /bka recovery payment <player\|uuid> <request-id> <charged\|not-charged> | BeastKits.Admin.Recovery | Apply the conclusion verified against the external economy ledger |
| /bka recovery voucher <player\|uuid> <request-id> <item-consumed\|item-present\|action-executed\|action-not-executed> | BeastKits.Admin.Recovery | Resolve exactly one ambiguous voucher side-effect checkpoint |

These commands deliberately require a human fact that BeastKits cannot prove across an external side-effect boundary. Always run `inspect` first and verify the provider ledger, physical voucher, or action outcome. A stale request state, mismatched player, changed definition fingerprint, lost distributed lease, or incompatible decision is rejected without mutation. Payment `charged` never calls withdraw again; voucher `item-consumed` never consumes again; voucher `action-executed` never replays the action.

## Vouchers

| Command | Permission | Purpose |
| --- | --- | --- |
| /bka voucher list | BeastKits.Admin.Voucher | List enabled voucher definitions |
| /bka voucher give <player> <voucher> [amount] | BeastKits.Admin.Voucher | Give signed voucher items |
| /bka voucher inspect | BeastKits.Admin.Voucher | Inspect the held voucher identity without redeeming it |

Display text is not voucher identity. Only an item carrying a valid BeastLib NBT identity payload—and signature when configured—can redeem.

## Converters

| Command | Permission | Purpose |
| --- | --- | --- |
| /bka convert <source> dry-run [SKIP\|RENAME\|REPLACE] | BeastKits.Admin.Convert | Inspect input and build a temporary conversion plan |
| /bka convert <source> commit [plan-id] | BeastKits.Admin.Convert | Back up and commit the latest fresh sender-owned plan |

Clean-room adapters are included for Essentials, AdvancedKits, and PlayerKits2. Commit accepts the latest sender-owned plan, and an optional plan id must match exactly. See [Converters](../features/converters.md).
