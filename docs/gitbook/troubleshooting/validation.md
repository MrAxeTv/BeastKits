# Validation And Common Problems

Run:

~~~text
/bka validate
~~~

Validation is read-only. A report entry contains severity, file, path, submitted value, message, and suggested correction.

## Reload rejected

This is safe behavior. The previous snapshot remains active. Fix every ERROR, run /bka validate again, then /bka reload.

Common causes:

- a kit references a missing category or preview;
- two ids differ only by case;
- a level or amount is negative;
- a duration has no valid suffix;
- a required provider is absent;
- a GUI slot is 0 or greater than Rows*9;
- a static button and kit slot collide;
- category navigation has no reachable back/close path.

## A kit stays locked

Check in this order:

1. Player data is READY.
2. Kit.Enabled is true.
3. Visibility.Permission and ClaimPermission.
4. The selected level and StartingLevel.
5. Every typed requirement and optional flag.
6. Economy/item provider health in /bka diagnostics.
7. Price, cooldown, usage limit, and inventory simulation.

Use %beastkits_kit_<kit_id>_status% and denial_reason for display, but use /bka diagnostics or API typed reasons for diagnosis.

## A kit became free

Disable it immediately and inspect configuration/provider logs. Missing required economies must fail closed. Price.Amount should be a quoted decimal, with Provider and Currency supplied separately. Never use compact strings such as VAULT;500.

## Menu slots look shifted

Native BeastKits slots are one-based. Slot 1 is the first cell. If imported from AdvancedKits, the converter must add one to individual positions and both endpoints of ranges.

Do not manually subtract one for Triumph GUI; BeastKits performs the internal conversion.

## Players can move preview items

Treat this as a safety defect. Verify the menu is built through the BeastKits GUI session layer and that default, top, player, outside, drag, number-key, shift, and double-click paths are cancelled. Do not wire one action in both a default handler and GuiItem callback.

## A click grants twice

Collect the request id, operation-journal state, and relevant server log lines. Check session click guard, callback cancellation, and service-level idempotency. Fixing only the visual button is insufficient because duplicate scheduled tasks can still reach the mutation service.

## Storage is slow or unavailable

Reward mutations write directly through asynchronous authoritative CAS operations; there is no in-memory reward queue to enlarge. `/bka diagnostics` reports provider and cache state. Fix backend latency, connectivity, or SQL pool sizing. A storage failure before commit denies delivery; an ambiguous external side effect is retained in its journal for investigation rather than guessed.

## Database credentials appeared in logs

Rotate them immediately. Validation and public failure results must redact passwords and connection secrets. Do not upload config.yml or raw connection exceptions to public support.

## Folia warning

The bundled plugin descriptor intentionally lacks folia-supported metadata. Do not add it locally as a workaround. The full scheduling path must be corrected and tested first.
