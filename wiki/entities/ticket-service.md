---
title: "Ticket Service"
category: "entity"
tags: [service, purchase, concurrency, inventory]
source_count: 10
updated: 2026-12-18
---

# Ticket Service

## Overview

The Ticket Service (`:8083`) owns authenticated timed reservations, Stripe test-mode checkout, paid tickets, and purchase history. It claims individual MySQL reservation-unit rows, creates a PaymentIntent outside the database transaction, and settles payment only after a verified Stripe webhook.

## Responsibilities

- Claim available inventory units without a Redis purchase lock
- Create time-limited reservations and return a PaymentIntent client secret
- Lazily reclaim expired reservations when an event's available unit pool cannot satisfy a request
- Request a refund for a matching late payment after expiry
- Commit sold unit rows, ticket, reservation status, and outbox event in one MySQL transaction after payment
- Generate unique booking references (`TBK-{8 alphanumeric}`)
- Relay committed `ticket.purchased` outbox records to [[kafka]] with retry
- Retrieve paginated purchase history with event details
- A separate [simulation tool](../../services/ticket/cmd/loadsim/main.go) exercises this handler with 10,000 clients and a fake gateway. See [[testing-strategy]]

## Interfaces

### REST API

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/api/v1/payments/config` | — | Test publishable key for the browser |
| `POST` | `/api/v1/tickets/purchase` | Bearer | Compatibility alias that starts a reservation |
| `GET` | `/checkout` | — | Local Stripe test-mode checkout page |
| `POST` | `/api/v1/tickets/reservations` | Bearer | Hold units and create a Stripe PaymentIntent. Body: `{"event_id": 1, "quantity": 2}` |
| `GET` | `/api/v1/tickets/reservations/{id}` | Bearer | Check own state, expire a stale hold and look up the booking reference if purchased |
| `POST` | `/api/v1/payments/stripe/webhook` | Stripe signature | Verify and process test-mode payment events |
| `GET` | `/api/v1/tickets` | Bearer | Purchase history with nested event details |

### HTTP Status Codes (Reservation)

| Code | Meaning |
|------|---------|
| `201` | Reservation created; ticket confirmation follows webhook processing |
| `400` | Invalid input or event has passed |
| `401` | Missing/expired session |
| `404` | Event or reservation not found |
| `409` | Could not claim the full quantity after retry |
| `500` | Unexpected failure, including setup or saving the intent. A hold may already exist |

### Kafka

After a successful payment webhook, the service writes the stable `ticket.purchased` event envelope, including `event_id` and `correlation_id`, to the outbox in the same transaction that creates the ticket and sells units. A background relay publishes it to Kafka.

### Tables touched by settlement and delivery

The **payment settlement transaction** updates `event_db.reservation_units` (reserved units become sold and receive a `ticket_id`) and `ticket_db.reservations` (the reservation becomes purchased and receives its `ticket_id`). It inserts the purchased ticket into `ticket_db.tickets` and the event envelope into `ticket_db.outbox_events`. All four table changes commit together.

The **outbox relay** later updates `ticket_db.outbox_events` as it claims a row, records attempts, marks successful publication, or schedules a retry. After Kafka delivery, the Email Service writes and updates the corresponding delivery record in `email_db.email_status`.

## Purchase Flow

```mermaid
sequenceDiagram
    participant Client
    participant Redis
    participant Ticket as Ticket Service
    participant MySQL
    participant Stripe
    participant CLI as Stripe CLI
    participant Relay as Outbox Relay
    participant Kafka

    Client->>Ticket: POST /api/v1/tickets/reservations
    Ticket->>Redis: auth middleware GET session:{token}
    Redis-->>Ticket: user context (user_id)
    Ticket->>MySQL: BEGIN reservation transaction
    Ticket->>MySQL: SELECT available unit rows FOR UPDATE SKIP LOCKED
    opt first claim is short
        Ticket->>MySQL: reclaim expired holds and retry the claim once
    end
    alt still short
        Ticket->>MySQL: commit cleanup without creating a new hold
        Ticket-->>Client: 409 Conflict
    else enough units
        Ticket->>MySQL: create pending reservation; mark units reserved
        Ticket->>MySQL: COMMIT reservation
        Ticket->>Stripe: create PaymentIntent outside SQL transaction
        Stripe-->>Ticket: intent ID and client secret
        Ticket->>MySQL: attach intent to unexpired pending hold
        Ticket-->>Client: 201 with client secret
        Client->>Stripe: confirm card with Payment Element
        Stripe-->>CLI: signed payment event
        CLI->>Ticket: forward webhook
        Ticket->>MySQL: verify reservation; sell units; create ticket + outbox
        Ticket->>MySQL: COMMIT settlement
        Relay->>Kafka: publish outbox event and retry on failure
    end
```

Redis in the auth step is only for session validation; it does not coordinate inventory.

## Data Model

`event_db.reservation_units` is the inventory authority. Each row represents one saleable unit and has `available`, `reserved`, or `sold` status, an optional `reservation_id`, and an optional `ticket_id`. `ticket_db.reservations` tracks owner, amount, Stripe PaymentIntent, state, and expiry. `ticket_db.tickets` stores the aggregate purchased quantity; `ticket_db.outbox_events` stores the durable event envelope.

See [current tables](../../scripts/db/init.sql) and the [historical model](../../specs/001-event-ticket-booking/data-model.md).

## Key Decisions

- **Reservation-unit pool** — unit rows spread concurrent claims across inventory rows. `FOR UPDATE SKIP LOCKED` prevents two transactions from claiming the same unit. See [[reservation-unit-pool]].
- **Payment outside SQL transaction** — the reservation and unit hold commit before calling Stripe, so network latency does not hold inventory row locks.
- **Webhook settlement transaction** — unit sale, ticket insertion, reservation completion, and outbox insertion commit together after signed webhook verification.
- **Lazy expiry reclaim** — when the pool cannot satisfy a request, pending expired reservations are marked expired and their units are released in a bounded transaction. A matching late success triggers a refund request with a stable key.
- **Derived availability** — Event Service calculates `remaining_count` from available unit rows; the old counter is retained only for existing schema compatibility.
- **Transactional outbox** — The relay retries publication. Consumers must handle duplicates. [[kafka-consumer]] explains the remaining gaps.

### Why separate a reservation from a ticket?

A hold is a durable promise to set aside quantity for a limited time. A ticket is evidence of settlement. Charging first would let two buyers pay for the last unit. Holding a SQL transaction through card entry would tie up a connection and locks while a buyer might walk away. The middle ground costs abandoned inventory and a refund path.

Follow [CreateReservation and settlement](../../services/ticket/internal/service/purchase_service.go), [the Stripe adapter](../../services/ticket/internal/payment/stripe.go), [HTTP handlers](../../services/ticket/internal/handler/handler.go) and [checkout page](../../services/ticket/internal/handler/checkout.html). The server validates 1–10 units, checks the event date and computes the total in minor units from stored price before beginning the hold. The default `RESERVATION_TTL` is ten minutes. Stripe setup consumes part of this window.

### Why use Stripe test mode?

A local fake can force a timeout cheaply, which is useful in the burst simulator. Stripe test mode also exercises the client secret exchange, browser Payment Element, webhook signature and asynchronous event timing without live charges. The cost is an external dependency, configured test keys and a local webhook forwarder. A hosted checkout could reduce client integration work but changes the page flow. Either approach still needs server-side fulfillment and reconciliation. A different provider would require mapping its authentication, payment states and retry rules, beyond just changing an API endpoint.

### Which evidence lets the server issue a ticket?

A PaymentIntent tracks the provider’s payment attempt. The client secret lets the browser confirm it. The webhook is a separate HTTP request. The service verifies the signature on the raw body, rejects live mode, finds the reservation by metadata and locks it. Authenticity alone does not establish entitlement. The stored intent ID, amount received, currency, reservation state and processing deadline matter. [Stripe documents duplicate and unordered delivery](https://docs.stripe.com/webhooks).

| Situation | Current behavior | Consequence |
|---|---|---|
| Card fails | Save error for matching pending hold | Buyer may try again before expiry |
| Matching cancellation | Release pending units and mark cancelled | A late cancellation cannot undo a purchased ticket |
| Success with different or missing stored intent ID | Return an error | Investigate attachment failure. Never match by amount alone |
| Matching ID, wrong amount or currency | Expire if pending, commit and request refund using `refund-mismatch:<intent>` | This check precedes the purchased-state short circuit |
| Matching success, purchased already | Commit without another ticket | Duplicate success follows the same state |
| Matching success, expired or other non-pending state after those checks | Release if still pending past deadline, commit, request `refund-expired-reservation:<intent>` | Refund completion remains external |
| Valid pending success | Insert ticket, sell only rows for this hold, verify quantity, update reservation and insert outbox | Any failed SQL step rolls back that settlement |

### Which retries are safe?

The [gateway](../../services/ticket/internal/payment/stripe.go) sets `reservation:<UUID>` on intent creation. The UUID is generated inside each reservation call. If a client loses the 201 and resends the POST, it can obtain **two holds**. The Stripe key covers repeated creation for the same hold only. A proposed fix is a client request key scoped to user and operation, a unique SQL mapping with a request fingerprint, and a way to resume setup for the existing reservation. Reject reuse with different quantity or event.

A crash after hold commit can leave a pending reservation without an intent. A creation error attempts release as `payment_setup_failed`. An error saving a created intent can leave an external payment without a local link. A conditional update affecting zero rows attempts cancellation. Reconcile stale holds against provider metadata and persist unresolved refund work before claiming production recovery. A successful local commit cannot prove a remote refund succeeded.

## Known Technical Debt

- **Shared-instance transaction boundary**: inventory is in `event_db`; tickets and outbox are in `ticket_db`. Atomicity depends on both schemas sharing one MySQL server. A split requires moving the atomic writes together or coordinating independent commits.
- **Cross-database read**: Ticket Service reads `event_db.events` directly for validation. Tagged `TODO(v2)` — future iteration should use Event Service API calls.
- **Retry on skipped locks**: `SKIP LOCKED` may find too few rows while other transactions hold units, so a safe request can receive a conflict and retry.
- **No scheduled expiry worker**: expired reservations are reclaimed on demand when more inventory is needed, or when their owner checks status. Idle expired rows can remain marked pending until one of those operations occurs.
- **Stripe is simulated in test mode**: no live payment credentials are accepted; Stripe CLI forwards signed webhooks locally.

## Cross-references

- [[reservation-unit-pool]] — inventory concurrency approach
- [[mysql]] — reservation and settlement tables
- [[redis]] — session validation only
- [[kafka]] — `ticket.purchased` topic
- [[kafka-producer]] — `TicketEventPublisher` walkthrough
- [[email-service]] — consumer of purchase events
- [[event-service]] — event details and available inventory count
- [[constitution]] — Principle II (Concurrency Management)
- [[trade-offs]] — purchase architecture decisions
- [[sources/code-structure]] — source location: `services/ticket/`
