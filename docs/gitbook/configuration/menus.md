# Menus

BeastKits uses the Triumph GUI copy supplied by BeastLib. It does not shade another Triumph dependency.

## Position rules

Every native position is one-based:

- Slot 1 is top-left.
- Slot 9 is top-right.
- A 5-row menu accepts 1..45.
- A 6-row menu accepts 1..54.
- Slot 0 is always invalid.

Static button slots and kit/item placement slots cannot collide unless the file explicitly declares a deterministic layer priority. /bka validate rejects out-of-range positions and ambiguous collisions.

## Main menu

Menus/kits-menu.yml defines:

- Rows and Title
- shared Filler id
- KitPlacement.Mode and Slots
- explicit Kits, filters, and sorting
- open/close effects
- StaticItems and their typed Click actions
- StateItems for Available, Unavailable, Locked, Purchasable, and Overused

`KitPlacement.Mode` currently accepts `ORDERED`. `Kits` is an optional main-menu whitelist. Filters and sorting are live runtime policies:

- `HideDisabled` removes disabled definitions.
- `HideWithoutVisibilityPermission` checks each kit's `Kit.Visibility.Permission` on the player/entity thread.
- a non-empty `IncludeTags` list keeps kits matching at least one listed tag.
- `ExcludeTags` removes kits matching any listed tag.
- `Sort.By` accepts `SortOrder`, `DisplayName`, `Id`, `CurrentLevel`, and `Status`, in comparator priority order.
- `Sort.Direction` accepts `ASCENDING` or `DESCENDING`.

Intrinsic `Kit.Visibility.Hidden` and `ShowWhenLocked` rules always apply. Category lists inherit the same filter and sort policy; only the main menu applies the explicit `Kits` whitelist.

State is presentation, not the full eligibility result. For example, LOCKED can represent a permission or requirement denial. The card receives %denial_reason% while API callers receive typed denial reasons.

The bundled left/right behavior is:

- left-click claims, purchases, upgrades, or explains denial according to state;
- right-click previews;
- navigation buttons change pages or menus.

Static navigation targets are validated before publication. `OPEN_CATEGORY` requires an existing enabled `Category`, `OPEN_MENU` requires the main `Menu`, and `OPEN_PREVIEW` requires a configured `Kit`; its optional `Preview` and `Level` must resolve. Unknown click types and missing message text are errors. Example:

~~~yaml
Click:
  Type: "OPEN_PREVIEW"
  Kit: "Trailblazer"
  Preview: "Default" # optional: otherwise Kit.PreviewMenu is used
  Level: 2           # optional
~~~

## Categories

Menus/Categories/<CategoryId>.yml combines category metadata and its menu. Progression.yml uses a 45-slot menu and inherits card presentation from kits-menu through StateStyle.SourceMenu.

`Category.KitIds` is an optional explicit kit list. When absent, BeastKits derives membership from every kit's `Kit.Categories` (or legacy `Kit.Category`). `Category.MenuId` is the API-facing menu identifier and defaults to the category id. API create/update round-trips both fields and preserves the embedded `Category.Menu` layout.

Category navigation is validated as a graph. A category with no reachable back or close action is reported.

## Preview menus

Menus/Previews/<PreviewId>.yml controls reward placement, item paging, level paging, reveal animation, and the primary action. The primary action has independent Claim, Purchase, Upgrade, Locked, and Maximum states.

Both `/beastkitpreview` and a card's `PREVIEW` action use that kit's configured `Kit.PreviewMenu`; the global default is only a compatibility fallback for API-created legacy snapshots.

Preview rewards are display copies. All inventory interactions, including shift-click, hotbar keys, double-click, outside clicks, and drag, are cancelled. Closing the preview never grants an item.

RevealAnimation runs through the shared lifecycle scheduler. It updates active viewers only, obeys the global tick budget, and never starts one thread per viewer.

## Fillers

Menus/menu-fillers.yml stores reusable layers. The defaults use HIGHEST_PRIORITY collision handling:

- a priority 0 empty-slot base;
- a priority 10 animated frame;
- optional priority 20 corner highlights.

Layers update only slots whose rendered item changed. Static and kit items remain interactive while filler slots remain inert.

## Placeholders

Titles, names, and lore support local menu, player, and kit placeholders plus PlaceholderAPI when installed. See [Placeholders](../features/placeholders.md).
