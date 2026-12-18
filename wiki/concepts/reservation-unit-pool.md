---
title: "Reservation Unit Pool"
category: "concept"
tags: [inventory, concurrency, mysql, reservations, flash-sale]
source_count: 5
updated: 2026-12-18
---

# Reservation Unit Pool

## Overview

Ticket inventory is represented by one database row for each saleable unit. The Ticket Service claims available rows with `SELECT ... FOR UPDATE SKIP LOCKED`, marks them reserved for a time-limited checkout, and sells them only after Stripe confirms payment through a signed webhook. MySQL is the single source of truth for availability; purchase correctness does not depend on a Redis lock or a shared hot counter.

This is the repository's implementation of the reservation-unit pool and timed checkout approach in the Hello Interview flash-sale design (historical source in [[sources/config-files]]). Checkout uses Stripe test mode so the project can simulate client-side payment confirmation and server-side webhooks without processing real payments.

## Rationale

A conditional decrement of one `events.remaining_count` row can prevent overselling, but all buyers for the same event still serialize on that row. Redis coordination adds another stateful component to the purchase critical path. Partitioning inventory across unit rows spreads concurrent claims across rows while retaining the database transaction as the correctness boundary.

## Alternatives

- **Shared inventory counter**: safe with an atomic conditional decrement, but remains a per-event hot row at high contention.
- **Redis distributed lock**: serializes purchase requests outside MySQL and needs a second coordination mechanism; removed from this purchase path.
- **Wait for locks** with plain `FOR UPDATE` when the exact seat matters. Skipping seat A12 and silently substituting B7 would violate a seat-selection contract. Here quantity is sufficient and units are interchangeable.

## Implementation

1. `event_db.reservation_units` stores `(event_id, unit_number, status, reservation_id, ticket_id)`. Its composite index `(event_id, status, id)` supports selecting available units.
2. Inside a short transaction, Ticket attempts to claim the full quantity with `FOR UPDATE SKIP LOCKED`. When short it reclaims a bounded batch of expired pending reservations for this event and tries once more.
3. If still short, the service commits any cleanup and returns 409. Otherwise it inserts a pending reservation, marks all selected units reserved and commits.
4. The service creates a Stripe PaymentIntent after committing the reservation, then returns its client secret to the authenticated client. No SQL row locks are held during the Stripe call.
5. On a verified `payment_intent.succeeded` webhook, one transaction creates the ticket, marks reserved units sold, marks the reservation purchased, and inserts the Kafka outbox event.
6. Payment failure leaves the hold available for a card retry until its deadline. Explicit PaymentIntent cancellation releases it. For a matching late success the service requests a refund with an idempotency key.
7. Reservation status checks lazily release the requested expired reservation. Event catalog responses calculate availability from available unit rows. The legacy `events.remaining_count` column is not the inventory authority.
8. `make migrate-reservation-units` creates/backfills the unit pool; `make migrate-stripe-checkout` upgrades existing volumes after migration 004. Fresh databases get the full schema from `scripts/db/init.sql`.

### Prove the last-unit case

The [allocator](../../services/ticket/internal/service/purchase_service.go) uses this locking read inside a transaction.

```sql
SELECT id FROM event_db.reservation_units
WHERE event_id = ? AND status = 'available'
ORDER BY id LIMIT ? FOR UPDATE SKIP LOCKED;
```

`FOR UPDATE` obtains exclusive locks for the claim. `SKIP LOCKED` changes what happens on contention. It allows a buyer to move past a locked row. The locks and guarded state transition protect ownership. Skipping trades completeness for less waiting. See [MySQL locking reads](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking-reads.html).

| Moment | Buyer A wants two | Buyer B wants one |
|---|---|---|
| Units 7 and 8 are available | Locks both, has yet to commit | A catalog query could still show two |
| Transactions overlap | Inserts a pending hold and updates both rows where still available | Skips both. If reclaim and retry still find none, gets 409 |
| A commits | The reservation ID now holds both rows even after locks release | A later attempt sees reserved rows |
| Alternate ending, A rolls back | Both rows become available again | B’s earlier 409 was safe but temporary |

With a third unit, B could instead claim 9 immediately. A request for two that obtains only one never commits a partial hold. `setUnitsReserved` verifies the update count. Reclamation can commit useful cleanup even on a conflict. A 409 is a statement about this attempt, not a guarantee of permanent sellout or queue fairness.

### What if checkout and expiry race?

Both settlement and expiry coordinate through the reservation row. If settlement locks a timely pending reservation first, the quantity check, sale and purchased status commit together. Reclamation skips locked reservations. If expiry commits first, a later matching successful webhook sees an expired hold and requests a refund. It cannot take units back from a new buyer. The code compares processing time to the deadline, so even a payment completed before expiry can lose to delayed delivery. See [[ticket-service]].

**Cleanup cost.** A shortage triggers at most 100 expired reservations per attempt, then one more claim. A single reclaim mutex per event could reduce duplicate scans but would queue all cleanup for that event. A global mutex would serialize unrelated events too. The current work is bounded by reservation count, not by wall time. After commit the service calls Stripe cancellations sequentially before proceeding, so reclaimed inventory can still add request latency. Measure both SQL time and post-commit time.

**Operational check.** For a fully seeded event, available + reserved + sold should equal capacity. Also compare each pending reservation’s quantity to its own reserved rows, and each new purchased ticket to its sold units. Totals alone can hide two wrongly linked reservations. Historical sold rows from migration 004 can lack a ticket ID.

### How the implementation differs from the source design

Both designs use temporary reservations during checkout. A unit is held until its `expiresAt`; successful payment changes the reservation to purchased, while failure or timeout eventually makes the unit available again. The PDF discusses both durable delayed expiry work and on-demand reclamation when the available pool is empty. On-demand reclamation marks expired reservations and returns their units in a short database transaction, with one per-product coordination lock to avoid duplicate cleanup work.

For traffic beyond the database's safe write rate, the PDF adds a virtual waiting room and an admission controller. Redis stores queue state in that optional layer; it does not become a second inventory authority. The PDF also describes randomized ordering for users waiting before sale start, FIFO after sale start, and one queue entry per account.

Here, row locks replace a per-event cleanup lock. The service has no scheduled expiry worker and it reclaims expired units on demand when a request needs inventory, and when an owner checks their reservation. It also does not implement the PDF's optional virtual waiting room or admission controller.

## Trade-offs

- The schema stores one row per unit, increasing row count in exchange for removing the hot inventory counter.
- `SKIP LOCKED` can return fewer rows while other transactions hold units. The request fails safely and a retry may succeed after those transactions commit.
- The event catalog count is an aggregate over unit rows; it is accurate at query time but can change immediately after the response.
- Lazy reclamation means expired rows can stay marked pending while the product is idle. A periodic sweeper could be added later for cleanup visibility, while the database remains authoritative.
- Stripe test mode and the local CLI webhook forwarder make the lifecycle reproducible, but do not model every production payment method, dispute, or refund workflow.
- The transaction spans `event_db` and `ticket_db` on the same MySQL server. If they move apart, either move inventory ownership too or coordinate local commits with a saga.

## Cross-references

- [[interview-tradeoffs]] — interview-ready reasoning for the inventory, Stripe, expiry, and scale tradeoffs.

- [[ticket-service]] — unit claiming and transactional purchase implementation
- [[mysql]] — reservation-unit schema and database authority
- [[event-service]] — available unit count returned to clients
- [[redis]] — continues to provide user sessions, not purchase coordination
- [[constitution]] — Principle II inventory concurrency rule
- [[trade-offs]] — former lock approach and its replacement
- [[sources/config-files]] — schema and migration
- [[sources/code-structure]] — purchase and catalog code
