# Decision map
repo: microservices | built from: 9a29294 | date: 2026-11-30
root problem: I wanted to learn how flash-sale systems handle high concurrency, and how GitHub's spec-driven development workflow can help me use AI effectively.

## D1. Keep a ticket from being allocated twice
- Problem: Multiple buyers may request the final units at once; each successful reservation must own distinct inventory.
- Given: MySQL is available and inventory changes must remain consistent with reservations.
- Constraints, in order:
  1. Concurrent requests must not claim the same units -> breaks: read-then-decrement without a transaction.
  2. A single event's inventory can be hot -> breaks: making one counter row the only claim point.
- Decision: Row-level allocation — represent each saleable ticket as a row and claim rows transactionally, skipping rows another transaction has locked.
- Options:
  - Read a count then decrement: simple, but races without carefully conditional atomic updates.
  - One conditional counter row: compact and safe when atomic, but concentrates contention.
  - Redis lock: coordinates outside SQL, but adds lock expiry, stale owner, and reconciliation failure modes.
  - MySQL unit rows with `FOR UPDATE SKIP LOCKED`: distinct concurrent claims and one inventory authority; costs more rows and remains bounded by database capacity.
- Evidence: commit 9a29294 "removed redis instance"; files `scripts/db/init.sql`, `services/ticket/internal/service/purchase_service.go`.
- Where: `services/ticket/internal/service/purchase_service.go::CreateReservation` - begins and commits the reservation transaction
- Where: `services/ticket/internal/service/purchase_service.go::lockAvailableUnits` - claims distinct available units
- Where: `scripts/db/init.sql::reservation_units` - stores per-unit inventory state

## D2. Bound the time inventory is unavailable during checkout
- Problem: Buyers need time to pay, but an abandoned checkout must not hold inventory forever, and payment network latency should not hold database locks.
- Given: Inventory ownership must be established before payment can complete.
- Constraints, in order:
  1. A buyer may take minutes to finish checkout -> breaks: keeping a SQL transaction open across the user interaction.
  2. Payment providers can be slow or fail -> breaks: holding row locks during external calls.
  3. Abandoned reservations must return to sale -> breaks: permanent reservation state.
- Decision: Timed reservation — commit a pending hold with an expiry, then perform payment outside the SQL transaction and release expired holds when needed.
- Options:
  - Charge before inventory claim: risks taking payment without units.
  - Hold SQL locks until payment: serializes requests and ties up connections.
  - Short committed hold then payment: bounds lock duration; temporarily reduces availability and requires expiry/recovery handling.
- Evidence: code only; `services/ticket/internal/service/purchase_service.go`.
- Where: `services/ticket/internal/service/purchase_service.go::CreateReservation` - commits inventory before calling payment gateway
- Where: `services/ticket/internal/service/purchase_service.go::reclaimExpiredReservations` - releases expired holds when inventory is short
- Where: `services/ticket/internal/service/purchase_service.go::ReservationStatus` - lazily expires an owner's reservation

## D3. Decide when a paid reservation becomes a ticket
- Problem: A browser response can be lost or forged, and payment events may be repeated or arrive after an inventory hold has expired.
- Given: Stripe test-mode checkout returns signed asynchronous events; the reservation can expire while payment is underway.
- Constraints, in order:
  1. The server needs trustworthy payment confirmation -> breaks: treating client-side success as fulfillment proof.
  2. Delivery may repeat -> breaks: blindly applying every callback as a new purchase.
  3. A late success may refer to inventory already sold elsewhere -> breaks: always fulfilling late payments.
- Decision: Verified webhook settlement — verify Stripe's signature and settle payment, reservation, units, ticket, and outbox record transactionally and idempotently; refund late success.
- Options:
  - Trust the browser callback: low latency, but not authoritative.
  - Poll the provider: simpler callback surface, but adds polling delay and load.
  - Signed webhook plus idempotent transaction: provider-backed confirmation and atomic local state; requires webhook/reconciliation handling.
- Evidence: code only; `services/ticket/internal/service/purchase_service.go`.
- Where: `services/ticket/internal/service/purchase_service.go::HandleStripeWebhook` - verifies signature and dispatches supported event types
- Where: `services/ticket/internal/service/purchase_service.go::settleSuccessfulPayment` - atomically applies successful settlement
- Where: `services/ticket/internal/service/purchase_service.go::releaseReservationForPaymentIntent` - handles expired or mismatched payment ownership

## D4. Avoid losing confirmation events between SQL and Kafka
- Problem: A purchase can commit in SQL while the process fails before publishing its email event, or publish succeeds before SQL records success.
- Given: Ticket state is stored in MySQL and confirmation delivery uses Kafka.
- Constraints, in order:
  1. SQL and Kafka do not share a transaction -> breaks: a naive dual write with no recovery record.
  2. Delivery may be retried -> breaks: assuming exactly-once network delivery.
- Decision: Transactional outbox — write the event alongside the purchase, then relay it with retryable claim state; consumers must tolerate duplicates.
- Options:
  - Publish after commit only: small implementation, but crash can lose the event.
  - Publish before commit: can notify for a rolled-back purchase.
  - Distributed transaction: stronger coordination, but substantially more infrastructure and operational complexity.
  - SQL outbox plus relay: recoverable eventual publication; duplicates remain possible.
- Evidence: commit ad5f983 "added redlock, fencing token, atomic update"; files `services/ticket/internal/outbox/relay.go`, `services/ticket/internal/service/purchase_service.go`.
- Where: `services/ticket/internal/service/purchase_service.go::settleSuccessfulPayment` - writes outbox with ticket settlement
- Where: `services/ticket/internal/outbox/relay.go::publishOne` - claims and publishes pending rows
- Where: `services/ticket/internal/outbox/relay.go::retry` - schedules failed publications for retry

## D5. Keep confirmation email failures off the purchase path
- Problem: Booking correctness should not depend on email provider availability, while transient delivery failures still need recovery.
- Given: A paid ticket is final before the user receives a confirmation email.
- Constraints, in order:
  1. Email is a side effect and may be slow -> breaks: synchronous delivery inside checkout.
  2. Provider failures can be temporary -> breaks: one attempt with no retry.
  3. Events and retries may repeat -> breaks: assuming every delivery runs exactly once.
- Decision: Asynchronous, retryable consumer — the Email Service consumes purchase events separately, persists delivery status, and retries with increasing delay.
- Options:
  - Synchronous email call: simple flow, but provider latency/failure delays or breaks checkout.
  - Fire-and-forget goroutine: fast response, but process failure loses work.
  - Kafka consumer with persisted retry state: decouples checkout and supports recovery; adds broker and duplicate/idempotency work.
- Evidence: code only; `services/email/internal/consumer/consumer.go`, `services/email/internal/sender/retry.go`.
- Where: `services/email/internal/consumer/consumer.go::HandleTicketPurchased` - handles purchase event and records outcome
- Where: `services/email/internal/sender/retry.go::processRetry` - applies delivery retry schedule

## D6. Protect personal data while retaining usable identities
- Problem: The service needs to use account fields while limiting exposure if someone reads the database directly.
- Given: User and ticket workflows store personal data and need account lookup.
- Constraints, in order:
  1. Stored PII should not appear in plaintext -> breaks: plain database columns.
  2. Login still needs to find an account by email -> breaks: randomized ciphertext alone as lookup key.
- Decision: Application-level authenticated encryption with a separate deterministic lookup hash — encrypt values for storage and hash normalized lookup keys.
- Options:
  - Database disk encryption only: protects lost disks, not plaintext access through the database.
  - Deterministic encryption: searchable, but leaks equality and is not a safe general encryption mode.
  - Randomized AES-GCM plus hash index: authenticated confidentiality and lookup support; requires key management and rotation planning.
- Evidence: code only; `services/shared/pkg/crypto/crypto.go`.
- Where: `services/shared/pkg/crypto/crypto.go::Encrypt` - encrypts plaintext with AES-GCM
- Where: `services/shared/pkg/crypto/crypto.go::Decrypt` - authenticates and decrypts values
- Where: `services/shared/pkg/crypto/crypto.go::Hash` - generates lookup hash

## D7. Split responsibilities without adding needless deployment machinery
- Problem: Identity, public browsing, purchase state, and notification delivery have distinct responsibilities and failure patterns.
- Given: The project is a local learning/development platform with a multi-service goal and shared local infrastructure.
- Constraints, in order:
  1. Email outages should not block booking -> breaks: coupling delivery directly into the ticket request.
  2. The local stack must be practical to run -> breaks: requiring production orchestration for local development.
- Decision: Four independently run services with Docker Compose locally — separate service responsibilities and asynchronous messaging, while keeping the developer stack simple.
- Options:
  - One monolith: fewer network/process boundaries, but less direct practice in service contracts and asynchronous failure handling.
  - Four services with Compose: clear boundaries and easy local startup; shared MySQL instance means not full production isolation.
  - Kubernetes and managed infrastructure: closer to production operations, but raises the cost of a learning/dev environment.
- Evidence: code only; `README.md`, `docker-compose.yml`, four `services/*/cmd/main.go` entry points.
- Where: `services/user/cmd/main.go::main` - starts identity service
- Where: `services/event/cmd/main.go::main` - starts catalog service
- Where: `services/ticket/cmd/main.go::main` - starts purchase service
- Where: `services/email/cmd/main.go::main` - starts email consumer
