# Claims, Purchases, And Upgrades

BeastKits treats every reward mutation as a request with a unique id, immutable definition snapshot, typed mode, and typed result.

## Claim pipeline

A normal claim:

1. Requires READY player data.
2. Resolves a stable kit and level snapshot.
3. Acquires only the affected player/profile/kit mutation guard.
4. Recomputes eligibility and simulates inventory delivery.
5. Publishes ClaimPreEvent.
6. Persists a durable payment/delivery intent with the request id.
7. Proves payment and applies the revisioned entitlement mutation.
8. Delivers, equips, or drops rewards according to policy.
9. Runs post-actions and publishes ClaimPostEvent.
10. Finalizes the durable journal and releases the guard.

Failure publishes ClaimFailureEvent with a typed reason. The duplicate window blocks repeated GUI or interaction events, while request-id idempotency prevents the same accepted request committing twice.

## Eligibility versus card status

The five card states are AVAILABLE, UNAVAILABLE, LOCKED, PURCHASABLE, and OVERUSED. Eligibility remains richer and may report loading, cooldown, permission, requirements, usage limit, inventory capacity, chance, disabled provider, insufficient funds, or definition failure.

APIs should use the typed result rather than parsing a translated GUI label.

## Payments and compensation

Prices carry Provider, Currency, and BigDecimal Amount. A missing required provider never makes an item free.

Payment and delivery use fixed fail-closed safety rules rather than configurable promises. A paid operation first persists a revision-only neutral record with `PAYMENT_PENDING`; usages, cooldowns, ownership, and purchased levels remain unchanged. After atomically claiming `PAYMENT_IN_PROGRESS`, BeastKits withdraws funds. Only a successful withdrawal may atomically publish the entitlement and advance the journal to delivery-ready `PENDING`.

Startup recovery safely moves `PAYMENT_PENDING` to `COMPENSATED`: that state proves the atomic claim into `PAYMENT_IN_PROGRESS` never happened, so no economy call could have started. `PAYMENT_IN_PROGRESS` means the external result may be ambiguous and is flagged for explicit administrator reconciliation; it is never blindly retried or automatically refunded. After checking the provider ledger, `/bka recovery payment ... not-charged` releases the neutral intent, while `charged` publishes the exact journaled entitlement without another withdrawal and leaves delivery in normal recoverable `PENDING`. A changed definition/request context or stale state rejects the decision. A known post-charge revision conflict triggers the provider's idempotent refund, while a failed refund stays visible as an in-progress manual-recovery record. Once item delivery may have happened, BeastKits never rolls back ownership or payment unless delivery compensation is proven successful. Failure and partial-success results carry the request id for investigation.

## Purchases

Purchasing level 1 unlocks an unowned kit when StartingLevel is 0. Later levels may require the previous level. PurchasePreEvent can cancel or safely amend the documented request fields. PurchasePostEvent describes a committed outcome and is not cancellable.

## Upgrades

Each kit may have unlimited numeric levels. A level can change:

- rewards and equipment targets;
- claim and purchase cooldowns;
- usage limits and scopes;
- currency provider, currency id, and price;
- requirements;
- inventory policy;
- claim, purchase, and upgrade actions.

ResetOnUpgrade independently controls cooldown and usage reset. Upgrade quotes can be simulated before mutation. The preview primary action changes to Upgrade only when the requested next level is valid and purchasable.

## Administrative grants

Admin and API grants use explicit modes. A force request states which gameplay checks it bypasses. Readiness, keyed concurrency, valid items, correct scheduler ownership, request idempotency, and persistence safeguards remain mandatory.
