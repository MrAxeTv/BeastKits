# Placeholders

When PlaceholderAPI is installed and enabled, BeastKits automatically registers the `beastkits` identifier. There is no PlaceholderAPI enable or expansion-registration switch in config.yml.

Common examples:

~~~text
%beastkits_lifecycle%
%beastkits_player_data_state%
%beastkits_total_kits%
%beastkits_available_kits%
%beastkits_kit_trailblazer_status%
%beastkits_kit_trailblazer_current_level%
%beastkits_kit_trailblazer_cooldown%
%beastkits_kit_apex_usages_remaining%
~~~

The per-kit pattern is:

~~~text
%beastkits_kit_<kit_id>_<field>%
~~~

Fields include exists, display_name, plain_name, category, status, denial_reason, can_claim, can_purchase, can_upgrade, current_level, maximum_level, next_level, cooldown, cooldown_seconds, usages, maximum_usages, usages_remaining, price, price_amount, price_provider, price_currency, last_claim, and last_claim_epoch.

Kit ids compare case-insensitively. The canonical spelling remains visible in display/configuration. The suffix is parsed from the documented field list, so ids containing underscores remain addressable.

## Loading behavior

Placeholders never block for storage. While player data is loading:

- text fields return loading;
- numeric fields return 0;
- boolean fields return false.

Unknown kits return unknown/0/false. Provider failures return unavailable where applicable. Exceptions and database details are never exposed.

## Local placeholders

Language, kits, menus, actions, and vouchers also accept context placeholders such as %prefix%, %player%, %request_id%, %kit_id%, %kit_name%, %current_level%, %preview_level%, %cooldown%, %usages%, %price%, %denial_reason%, %page%, and %maximum_pages%.

The complete registry, return values, scope, and maintenance rules live in the repository-root Placeholder.yml. Update it in the same change whenever placeholder behavior changes.
