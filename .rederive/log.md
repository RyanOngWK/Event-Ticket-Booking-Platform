## D1. Keep the last ticket from being oversold
struggled with: Initially focused on moving a shared inventory count into Redis, which improves access speed but leaves the single counter as a contention point. Was unsure whether the project used one transaction for locking and status change.
found on their own: Proposed representing inventory as individual units and using SKIP LOCKED so buyers can work on different available tickets; recognized that the row lock and available-to-reserved transition need one transaction.
did well: Reasoned that a system failure before commit must not leave a ticket unavailable without a successful claim, and connected that failure case to atomicity.
did ok: Correctly identified that contention on a shared count serializes work, though the initial conditional update's effect depends on whether it targets one shared row or separate ticket rows.

## D2. Hold stock while a buyer completes payment
struggled with: None; described the checkout flow directly.
found on their own: Proposed reserving inventory in MySQL, creating a Stripe PaymentIntent, returning its client secret, and settling from a Stripe webhook; identified a TTL for the buyer's checkout window and releasing the reservation if Stripe cannot create the intent.
did well: Kept the payment provider call after the database reservation and understood that the buyer needs a bounded time to complete checkout.
did ok: The explicit release on a known Stripe setup failure is clear; the TTL provides recovery if the process fails before that release can run.

## D3. Reconcile late and expired checkout attempts
struggled with: Needed a prompt to consider duplicate webhook delivery and refund retries.
found on their own: Decided not to honor payment after the hold expires and to refund the buyer; proposed a stable idempotency key uniquely linked to each reservation.
did well: Preserved the inventory invariant while recognizing that a late successful charge needs compensation.
did ok: Identified that the same refund key must be reused across retries so the payment provider recognizes a repeated request as the same operation.

## D4. Keep ticket issuance and inventory changes consistent
struggled with: None; proposed one atomic database change and an outbox worker immediately.
found on their own: Proposed an outbox table and a worker that publishes committed events to Kafka; agreed the outbox insert must share the same transaction as the ticket and reservation changes.
did well: Connected purchase consistency to database atomicity and separated event publishing from the purchase transaction.
did ok: The outbox is durable only if its row is committed with the sale, which they confirmed after considering the crash gap.

## D5. Send confirmation without holding the purchase request open
struggled with: Initially proposed Redis `sending`/`sent` states with a TTL, which cannot distinguish a delivered email from a worker crash before recording `sent`.
found on their own: Identified an idempotency key for repeated email requests and proposed a durable database record so the consumer can remember processed purchase events across restarts.
did well: Kept email delivery asynchronous and reasoned through worker recovery and duplicate delivery rather than assuming a message is processed once.
did ok: Combined a stable provider key with durable consumer-side processing state to handle retries while keeping email outside the purchase transaction.

## D6. Let users revoke access immediately
struggled with: Initially suggested removing the user's token and checking token validity, which cannot revoke a still-valid copied token by itself.
found on their own: Proposed shared valid/invalid session state and identified a global Redis instance as the place for all service instances to read the same updates.
did well: Followed the requirement that logout must affect requests across service instances, not just remove a token from one device.
did ok: Reached the server-side session check after considering why cryptographic token validity alone does not reflect logout.
