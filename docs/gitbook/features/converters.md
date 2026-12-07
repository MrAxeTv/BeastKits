# Converters

Converters translate source data into native immutable BeastKits definitions. They do not run source plugin code, overwrite files silently, or make unsupported fields disappear without a report.

## Workflow

1. Detect the source and read it without mutation.
2. Map source fields into native models.
3. Record unsupported paths and lossy conversions.
4. Validate ids, levels, providers, items, requirements, and navigation.
5. Produce a temporary dry-run plan and report.
6. Choose SKIP, RENAME, or explicitly approved REPLACE for conflicts.
7. Create a recoverable backup.
8. Commit the still-fresh plan.
9. Validate the written native files before activating them.

The default requires a dry-run and expires plans after 15 minutes.

## Source adapters

The built-in clean-room adapters are Essentials, AdvancedKits, and PlayerKits2. They parse source YAML only; they do not load or invoke source plugin classes. Each dry run fingerprints the complete source, expires after the configured age, and is single-use.

The historical BeastKits layout is not currently a converter source. Its root menus/messages and unversioned item-only `Kits/*.yml` files must not be copied into the native data directory or relabeled with `ConfigVersion: 1`; that would not create complete native `Kit` definitions. Preserve the entire legacy directory for a future explicit migration instead.

Imported kits are mapped only to native category and preview ids that already exist. A missing source category or preview is reported and mapped to a deterministic native fallback. If no native category or preview exists, the plan is rejected before writing. After staged files move into place, BeastKits runs its native cross-file validator; a failure restores every changed target from the converter backup.

### AdvancedKits positions

AdvancedKits source positions are zero-based. BeastKits positions are one-based. Importers add one to:

- every individual slot;
- the start of every range;
- the end of every range.

Source slot 0 becomes BeastKits slot 1. Source range 0..8 becomes 1..9. The converted menu is then revalidated against Rows*9.

### Unsupported features

An unsupported custom item, provider, action, or placeholder becomes a report entry with source path and reason. Required security and economy behavior fails closed. The converter does not substitute a free vanilla reward.

## Conflicts

- SKIP preserves the existing id.
- RENAME creates a deterministic available native id and records the mapping.
- REPLACE is destructive and requires explicit approval after backup. The target fingerprint is checked again immediately before commit.

Ids differing only by case are conflicts.

## Licensing

AdvancedKits capability descriptions are research only. No GPL API source, proprietary implementation, messages, textures, or defaults are copied.

PlayerKits2 is MIT licensed. If source is copied or substantially adapted, preserve its notice, exact commit and paths, add licenses/PlayerKits2-LICENSE.txt, and update THIRD_PARTY_NOTICES.md. The current resources and documentation contain no such adaptation.
