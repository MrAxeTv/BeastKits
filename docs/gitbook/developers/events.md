# Events

Every mutation family has separate pre, post, and failure events with independent Bukkit HandlerList instances.

## Claim events

- ClaimPreEvent is cancellable and occurs after eligibility/inventory simulation but before payment and commit.
- ClaimPostEvent describes a committed claim and is not cancellable.
- ClaimFailureEvent reports a typed failure and compensation state.

## Purchase and upgrade events

- PurchasePreEvent, PurchasePostEvent, PurchaseFailureEvent
- UpgradePreEvent, UpgradePostEvent, UpgradeFailureEvent

Pre-events may cancel or amend only the fields documented as safe. Changing player identity, definition snapshot, request id, or price behind the quote is not permitted. The service validates any permitted amendment again before commit.

## Vouchers and automatic grants

- VoucherRedeemPreEvent, VoucherRedeemPostEvent, VoucherRedeemFailureEvent
- GrantPreEvent, GrantPostEvent, GrantFailureEvent

Voucher pre-events fire before durable reservation and protected-stack consumption. Post-events fire only after redemption commits. Failure events distinguish clean failure from committed partial success; an ambiguous consumed stage is retained for recovery/manual reconciliation and is never automatically repeated.

Grant events include the trigger or administrator source and explicit bypass policy.

## Ordering

For a successful claim:

~~~text
eligibility and simulation
→ ClaimPreEvent
→ durable payment/delivery intent
→ payment proof and entitlement mutation
→ delivery
→ actions
→ durable journal finalization
→ ClaimPostEvent
~~~

Failure after the pre-event publishes the matching failure event once. Cancelling a pre-event returns a cancelled typed result; no post-event fires.

## Threading

Events involving an online player and Bukkit inventory/world behavior fire on that player's correct scheduler domain. Offline/data-only completions may be asynchronous when the event contract says so. Inspect Event.isAsynchronous() and the event Javadocs; never assume every event is the Bukkit main thread on Folia.

Listeners must not block with SQL, file, web, Redis, or CompletionStage.get. Hand asynchronous work back through the API or platform scheduler.

## Re-entrancy

Calling the same mutation recursively from its pre-event is rejected by the keyed request guard. To schedule a later independent action, create a new request id after the current event completes.
