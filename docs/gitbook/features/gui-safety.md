# GUI Safety And Behavior

Every BeastKits inventory is a closed interaction surface. Triumph GUI is supplied by BeastLib, and BeastKits layers session and mutation guards around it.

## Interaction rules

Menus disable all item movement and explicitly cancel:

- default inventory clicks;
- top-inventory clicks;
- player-inventory clicks while the menu is active;
- outside clicks;
- shift-click and number-key swaps;
- double-click collection;
- drag events.

Item callbacks cancel InventoryClickEvent and deny its result before invoking claim, purchase, upgrade, navigation, editor, confirm, or cancel logic.

Triumph default/top/player actions may run before a GuiItem action. The same behavior is never wired to both. A per-session physical-click guard catches duplicate callbacks, and the underlying claim/purchase/upgrade/voucher service enforces idempotency again.

## Session lifecycle

Sessions close and dispose on quit, kick, reload, plugin disable, and a definition change that invalidates the open snapshot. Repeating animation handles belong to the plugin lifecycle and stop when the last viewer leaves.

## Rendering states

| State | Default color | Meaning |
| --- | --- | --- |
| AVAILABLE | Emerald/cyan | Normal claim currently passes |
| UNAVAILABLE | Amber | Usually cooldown or temporary denial |
| LOCKED | Rose | Permission or requirement prevents access |
| PURCHASABLE | Gold/emerald | A level can be bought or upgraded |
| OVERUSED | Violet | Usage limit reached |

The exact denial stays in %denial_reason%. A card state never replaces the typed eligibility response.

## Slots and fillers

Native positions use 1..Rows*9. Fillers may overlap only when CollisionPolicy and numeric Priority make the result deterministic. Static action buttons and dynamic kit slots may not collide.

See [Image Placement Guide](../image-placement-guide.md) for the five required state screenshots and menu capture rules.

