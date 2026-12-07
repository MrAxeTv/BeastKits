# Requirements And Actions

## Requirement trees

A requirement is a typed node. All, Any, and Not create nested logical groups:

~~~yaml
Requirements:
  Type: "All"
  Children:
    - Type: "Permission"
      Permission: "BeastKits.Kit.Trailblazer"
    - Type: "PlayerLevel"
      Operator: ">="
      Value: "15"
    - Type: "Any"
      Children:
        - Type: "World"
          Operator: "EQUALS"
          Value: "world"
        - Type: "Permission"
          Permission: "BeastKits.Bypass.World"
~~~

Built-in requirement families begin with Permission, PlayerLevel, World, and Placeholder. Provider extensions may register more under a namespaced id.

Numeric operators are >, >=, ==, !=, <=, and <. String operators include EQUALS, NOT_EQUALS, EQUALS_IGNORE_CASE, CONTAINS, STARTS_WITH, ENDS_WITH, IN, and provider-defined operators.

Malformed numbers, unknown operators, missing required hooks, and provider errors deny the requirement. Optional: true permits only the documented absence/failure for that node and should be used sparingly.

Eligibility preserves all denial reasons. The GUI may render one primary status while commands and API results expose the detailed reason list.

## Action phases

Actions are typed and execute only in their configured phase. Canonical kit phases are:

- `BeforeCommit`: after eligibility/pre-events but before the authoritative reward mutation;
- `AfterDelivery`: after committed delivery (or after a purchase with no item delivery);
- `OnDenial`: when eligibility denies the request;
- `OnFailure`: when an accepted operation fails.

`OnClaim`, `OnPurchase`, and `OnUpgrade` remain compatibility aliases for after-delivery actions and preserve the legacy trigger name in the action context. New API-authored definitions use canonical keys.

~~~yaml
Actions:
  AfterDelivery:
    - Type: "MESSAGE"
      Text: "%prefix% &bThe vault answers."
    - Type: "SOUND"
      Profile: "KitClaim"
    - Type: "PARTICLE"
      Profile: "ClaimSpiral"
~~~

Initial types are MESSAGE, TITLE, SOUND, PARTICLE, FIREWORK, PLAYER_COMMAND, CONSOLE_COMMAND, and BROADCAST. Text, effects, and commands are validated before a candidate configuration becomes active.

World, player, sound, particle, firework, inventory, title, and command operations run on the correct server/entity/region thread. Long database, file, network, and Redis work never runs there.

Console and player commands may be written with or without the leading slash; the built-in provider normalizes it before dispatch. A missing required action provider fails the operation at its configured phase. An explicitly optional action may be skipped with a warning. Requirement, security, and economy failures never inherit that optional-action behavior.

## Provider ownership

Custom requirement and action types are registered under a namespace, associated with the owning plugin, rejected on duplicates, and unregistered when that plugin disables. A definition depending on a removed non-optional provider becomes unavailable rather than retaining a stale handler.
