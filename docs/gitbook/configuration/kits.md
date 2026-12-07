# Kit Files

Each Kits/<KitId>.yml defines one immutable kit snapshot. The Kit.Id should match the file's logical id and must be unique case-insensitively.

## Kit metadata

~~~yaml
ConfigVersion: 1
Kit:
  Id: "Trailblazer"
  Enabled: true
  DisplayName: "<gradient:#38BDF8:#8B5CF6><bold>RIFT TRAILBLAZER</bold></gradient>"
  Description:
    - "&7An evolving adventure kit."
  Categories:
    - "Progression"
  PreviewMenu: "Default"
  SortOrder: 20
  Tags:
    - "upgradeable"
  ClaimPermission: "BeastKits.Kit.Trailblazer"
  StartingLevel: 0
~~~

StartingLevel 0 means the first configured level must be purchased. A positive starting level is owned for a new player profile. `Categories` may contain any number of validated category ids; the older singular `Category` key remains readable and is written as the first-category compatibility alias by API CRUD. `PreviewMenu` selects the preview definition opened for this kit, and reload validation rejects a missing or disabled preview. `SortOrder` is the primary bundled menu order.

Hidden visibility and claim permission are separate. Visibility controls cards only; it never grants permission to claim:

~~~yaml
Kit:
  Visibility:
    Hidden: false
    Permission: ""
    ShowWhenLocked: true
~~~

`Hidden: true` always removes the kit from managed kit lists. A visibility permission is applied when the menu's `HideWithoutVisibilityPermission` filter is enabled. `ShowWhenLocked: false` removes a card whose evaluated display state is `LOCKED`; it does not weaken eligibility checks.

## Levels

Levels are numeric dynamic keys. They need not stop at three, but they must form an unambiguous progression when RequiresPreviousLevel is used.

~~~yaml
Levels:
  "2":
    DisplayName: "<#A78BFA>Voidrunner</#A78BFA>"
    Claim:
      Enabled: true
      Cooldown:
        Enabled: true
        Duration: "18h"
        ResetOnUpgrade: true
      UsageLimit:
        Enabled: false
        Maximum: 1
        Scope: "LEVEL"
        ResetOnUpgrade: true
      Price:
        Enabled: false
        Provider: "BeastTokens"
        Currency: "Tokens"
        Amount: "0"
      InventoryPolicy: "REJECT"
      GiveItems: true
    Purchase:
      Enabled: true
      RequiresPreviousLevel: true
      Price:
        Provider: "BeastTokens"
        Currency: "Tokens"
        Amount: "1500"
~~~

Money uses decimal text parsed into BigDecimal. Do not use floating-point expressions or compact values such as VAULT;1500.

InventoryPolicy values are:

- REJECT: simulate first and deny without mutation when rewards do not fit.
- DROP_OVERFLOW: deliver what fits and drop deterministic overflow at the player.
- configured provider-specific policies introduced by an installed extension.

## Items and delivery

Each reward has an id, provider, delivery target, and typed item:

~~~yaml
Items:
  - Id: "voidrunner_boots"
    Provider: "Vanilla"
    Delivery:
      Type: "BOOTS"
    Item:
      Material: "DIAMOND_BOOTS"
      Amount: 1
      Name: "<#C4B5FD>Voidstep Boots</#C4B5FD>"
      Lore:
        - "&7The horizon feels one stride closer."
      Enchantments:
        PROTECTION_FALL: 3
      Glow: true
      ItemFlags:
        - "HIDE_ATTRIBUTES"
~~~

Delivery types include INVENTORY, HELMET, CHESTPLATE, LEGGINGS, BOOTS, and OFF_HAND when the platform supports it. `PreferredSlot` is a one-based player-storage preference in `1..36`, not a GUI position; `0` and values above `36` fail validation. Existing equipment is never overwritten: it moves to available inventory space and deterministic overflow follows the level's `InventoryPolicy`.

The in-game editor stores exact items through the item provider and keeps intended equipment slots. Unsupported custom item data causes a validation error rather than silently becoming a different vanilla item.

## Native item appearance options

Vanilla items and items returned by supported hook providers share the same post-lookup appearance options. The hook provider creates and clones its original item first; configured `Item` values then override its metadata. Provider identity and the factory material are preserved, while `Amount`, name, lore, glow, damage, unbreakable state, custom model data, flags, colors, owner/texture, patterns, and trims can be overridden when the resolved Bukkit item supports them.

All modern-only features are capability-probed. If the current server lacks a configured API, or the selected material has the wrong metadata type, validation/item resolution fails with the exact option instead of silently dropping it. `Unbreakable: false` remains a legacy-safe no-op on servers that predate the unbreakable API.

### Player heads

`Texture` (or compatibility alias `SkullTexture`) accepts a Mojang texture-value Base64 string, a `textures.minecraft.net` URL, or a texture hash. `Owner` selects a player name when no custom texture is configured.

~~~yaml
Item:
  Material: "PLAYER_HEAD"
  Amount: 1
  Texture: "https://textures.minecraft.net/texture/<hash>"
  Name: "<#A855F7>Beast Relic</#A855F7>"
~~~

Modern servers use `PlayerProfile` reflectively. Legacy servers use the available GameProfile route. A server exposing neither route rejects the definition.

### Colors

Leather armor, potions, splash/lingering potions, tipped arrows, firework stars, and rockets accept normal Bukkit color names, `#RRGGBB`, `R,G,B`, or typed components:

~~~yaml
Color:
  Red: 45
  Green: 212
  Blue: 191

# Potion.Color may be used to make the intent explicit.
Potion:
  Color: "#A855F7"
~~~

Potion/tipped-arrow custom color requires the server's reflective `PotionMeta.setColor` capability.

### Banner patterns

~~~yaml
Item:
  Material: "WHITE_BANNER"
  Patterns:
    - Color: "PURPLE"
      Pattern: "RHOMBUS_MIDDLE"
    - Color: "CYAN"
      Pattern: "CROSS"
~~~

Colors and pattern names are validated against the running server. Patterns on a non-banner/non-shield material are rejected.

### Armor trims

Armor trims are available only when the running server exposes the trim registries and `ArmorMeta.setTrim`:

~~~yaml
Item:
  Material: "DIAMOND_CHESTPLATE"
  Trim:
    Material: "QUARTZ"
    Pattern: "SENTRY"
~~~

Both values are required and must resolve in the server registries.

### Firework stars and rockets

~~~yaml
Item:
  Material: "FIREWORK_STAR"
  Firework:
    Type: "BALL_LARGE"
    Colors:
      - "#A855F7"
      - "#22D3EE"
    FadeColors:
      - "#FACC15"
    Flicker: true
    Trail: true
~~~

Rockets also accept `Firework.Power` and indexed/list `Firework.Effects`, each with its own type, colors, fades, flicker, and trail. Power must be in `0..127`.

## Requirements and actions

Requirements are a typed tree under each level. Canonical action phases are `BeforeCommit`, `AfterDelivery`, `OnDenial`, and `OnFailure`. Legacy `OnClaim`, `OnPurchase`, and `OnUpgrade` lists remain readable as after-delivery triggers and retain their trigger name in the action context. See [Requirements And Actions](requirements-and-actions.md).

## Bundled examples

- Starter.yml: one-level free/first-join kit using legacy-safe materials.
- Trailblazer.yml: three levels, EXP/BeastTokens/Vault prices, nested requirements, upgrades, equipment, particles, title, and firework.
- Apex.yml: permission-gated weekly kit with four lifetime uses.

These are original examples. Replace their permissions, prices, and rewards for production.
