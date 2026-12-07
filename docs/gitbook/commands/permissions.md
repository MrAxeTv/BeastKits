# Permissions

## Player permissions

| Permission | Default | Meaning |
| --- | --- | --- |
| BeastKits.Use | true | Parent for the normal player command experience |
| BeastKits.Command.Kit | true | Open the kit menu and use normal claims |
| BeastKits.Command.Preview | true | Preview visible kits and levels |
| BeastKits.Bypass.Cooldown | op | Ignore configured claim/purchase cooldown checks |
| BeastKits.Bypass.Usages | op | Ignore configured usage limits |
| BeastKits.Bypass.Inventory | op | Permit only explicitly configured administrative inventory bypasses |

Per-kit permissions are dynamic strings selected in each kit file. The defaults use:

- BeastKits.Kit.Trailblazer
- BeastKits.Kit.Apex

A blank Kit.ClaimPermission means the kit does not add a claim permission. Requirements may still add a Permission condition.

Voucher.Permission is also dynamic. The AscensionSeal example uses BeastKits.Voucher.AscensionSeal.

## Administrator permissions

BeastKits.Admin defaults to operator and grants all children:

| Permission | Operation |
| --- | --- |
| BeastKits.Admin.Reload | Atomic reload |
| BeastKits.Admin.Validate | Configuration validation |
| BeastKits.Admin.Create | Create definitions |
| BeastKits.Admin.Delete | Delete definitions |
| BeastKits.Admin.Edit | Inventory editor and definition edits |
| BeastKits.Admin.Give | Administrative claims |
| BeastKits.Admin.Voucher | Voucher list, give, and inspect |
| BeastKits.Admin.Open | Open menus for online players |
| BeastKits.Admin.Reset | Reset progress |
| BeastKits.Admin.SetLevel | Change owned levels |
| BeastKits.Admin.Clone | Clone definitions |
| BeastKits.Admin.Rename | Rename definitions |
| BeastKits.Admin.Convert | Dry-run and commit converters |
| BeastKits.Admin.Diagnostics | Runtime diagnostics |

Grant only the child needed by staff roles. Reload, conversion, deletion, and offline-data changes are powerful operations and should not be bundled into a generic moderator group.

## Permission evaluation

Visibility permission controls whether a kit is listed. ClaimPermission controls normal claim access. A typed Permission requirement participates in the full eligibility reason list. These are separate so a server may show a locked card without granting the claim.

Missing required permissions fail closed. A forced API/admin request must state which gameplay checks it intends to bypass; the root admin permission alone does not make every internal request unsafe.
