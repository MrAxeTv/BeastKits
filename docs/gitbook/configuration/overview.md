# Configuration Overview

BeastKits separates definitions by responsibility so a large network does not have to maintain one giant YAML document.

~~~text
plugins/BeastKits/
├── config.yml
├── Lang/en-US.yml
├── Kits/<KitId>.yml
├── Menus/kits-menu.yml
├── Menus/Categories/<CategoryId>.yml
├── Menus/Previews/<PreviewId>.yml
├── Menus/menu-fillers.yml
├── Effects/sounds.yml
├── Effects/particles.yml
└── Vouchers/<VoucherId>.yml
~~~

## Key and id rules

Static keys use UpperCamelCase: ConfigVersion, CurrentLevel, and MaximumUsages. Dynamic ids keep their chosen spelling. Id lookup is case-insensitive while diagnostics and display retain canonical spelling. Two ids that differ only by case are an error.

Every managed file has an integer ConfigVersion. Do not edit that number to suppress a migration.
The root config.yml currently uses ConfigVersion 2; native kit, menu, effect, language, and voucher definitions remain on their independently versioned schemas.

## config.yml sections

| Path | Purpose |
| --- | --- |
| Settings | Language, update notices, server id, profile, and timezone |
| Commands | Fixed primary labels plus configurable enablement, aliases, permissions, and tab completion |
| Storage | Provider connections, direct-write flush/recovery lifecycle, and Redis coordination |
| Claims | Duplicate interaction guard and cooldown display formatting |
| Menus | Default preview id and click guard |
| AutomaticGrants | First-join and respawn triggers |
| Converters | Backup location and maximum dry-run age |
| Migrations | Pre-migration backup enablement |

The fixed primary labels are `beastkit`, `beastkitpreview`, and `BeastKitsAdmin`. PlaceholderAPI requires no config section: when the plugin is installed and enabled, BeastKits automatically registers its expansion and enables external placeholder resolution.

ConfigVersion 1 is migrated with a recoverable backup. The migration renames `Storage.SQL` to `Storage.MySQL`, preserves its values, copies formerly shared table-prefix/pool values to the provider-specific SQLite, H2, and PostgreSQL paths, removes the former command `Name` fields, and removes the former PlaceholderAPI enable/register switches.

## Durations

Durations are single values with explicit units:

- ms for milliseconds
- t for server ticks
- s for seconds
- m for minutes
- h for hours
- d for days

Examples: 500ms, 20t, 30s, 12h, and 7d. Values are parsed strictly; malformed durations do not silently become zero.

## Text formatting

BeastLib's renderer accepts:

~~~text
&bClassic cyan
&#22D3EE modern hex
&x&2&2&D&3&E&E legacy hex
<gradient:#A855F7:#22D3EE><bold>MiniMessage gradient</bold></gradient>
~~~

The formatter applies BeastKits placeholders and then PlaceholderAPI in a safe order. MiniMessage, modern hex, legacy hex, and classic color codes are supported by the shared BeastLib renderer; unsupported RGB colors are downsampled for legacy clients.

## Reload and validation

/bka validate never changes runtime state. /bka reload parses every file into a separate candidate, validates cross-file references, and swaps the complete immutable snapshot only when it has no blocking errors.

Validation catches missing kits, categories, menus, levels, providers, duplicate case-insensitive ids, negative values, impossible chances, invalid durations, slot conflicts, positions outside 1..Rows*9, and unreachable navigation.
