# Effects And Vouchers

## Sounds

Effects/sounds.yml defines reusable profiles with one or more entries. Each entry has Sound, optional LegacySound, Category, Volume, Pitch, and Delay. A missing modern name may use the verified legacy fallback; an unknown future server does not assume a mapping.

Profiles may layer sounds. KitUpgrade, for example, combines activation and firework accents without blocking a region thread.

## Particles

Effects/particles.yml defines an audience, origin, and typed steps. A step can specify its particle/fallback, shape, count, radius, height, offset, speed, delay, repetitions, and repeat delay. Color and size apply only where the selected particle capability supports them.

The shared scheduler owns all repetitions. Per-viewer threads are forbidden.

## Voucher identity

Vouchers/<VoucherId>.yml contains a display item and a separate Identity section:

~~~yaml
Identity:
  Namespace: "beastkits"
  Key: "voucher_id"
  Value: "WelcomeBundle"
  SignPayload: true
~~~

Renaming an ordinary paper item to match the voucher does not create one. BeastKits uses BeastLib NBT support to verify identity and, when enabled, the signed payload.

## Redemption

Redemption explicitly defines interaction, accepted hands, amount consumed, duplicate window, expiry, inventory policy, and grants. Main-hand and offhand events share one mutation guard so a physical use cannot redeem twice.

Each grant has a Policy:

- CheckPermission
- CheckRequirements
- CheckCooldown
- CheckUsageLimit
- ChargePrice
- RecordUsage
- StartCooldown
- GiveItems

That makes voucher bypasses auditable. There is no hidden “bypass everything” behavior.

Before consumption, BeastKits durably reserves the authenticated serial and creates a request-bound transaction journal. The same signed serial cannot redeem for a different player or on another server sharing the database, and Redemption.MaximumRedemptions is enforced across the entire repository rather than per player.

The Bukkit inventory mutation and an external database cannot form one atomic transaction. BeastKits therefore records conservative checkpoints: RESERVED, CONSUME_IN_PROGRESS, CONSUMED, GRANTING, ACTIONS_PENDING, ACTIONS_IN_PROGRESS, COMPLETED, COMPENSATED, and AMBIGUOUS. A restart in CONSUMED or GRANTING resumes the same deterministic child request ids, so an already committed grant is detected instead of delivered twice. Post-actions are indexed and checkpointed individually; ACTIONS_IN_PROGRESS becomes AMBIGUOUS because the claimed action may already have run. A restart in CONSUME_IN_PROGRESS cannot prove whether Bukkit changed the item; it also becomes AMBIGUOUS and retains the serial. Neither side effect is automatically repeated or released.

Administrators inspect the parent request with `/bka recovery inspect`. Voucher decisions explicitly record whether the physical item remains or was consumed, and whether the claimed post-action executed. Incorrect/stale states and changed definitions reject the decision instead of guessing.

`VoucherRedemptionResult.getRecoveryState()` distinguishes an ordinary failure, an untouched reserved item, consumed/recoverable progress, completion, and `RECONCILIATION_REQUIRED`. Player messages use `Voucher.RecoveryPending` and `Voucher.RecoveryRequired`; neither `Voucher.Failed` nor an OnFailure example promises that the item was not consumed.

The bundled WelcomeBundle safely delivers Starter level 1. AscensionSeal unlocks Trailblazer level 2 without price but still checks permission and requirements.
