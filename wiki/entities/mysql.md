---
title: "MySQL"
category: "entity"
tags: [infrastructure, database, storage, schema]
source_count: 10
updated: 2026-12-18
---

# MySQL

## Overview

**MySQL is a relational database server.** Applications express relationships and constraints in tables and use SQL to read or change them. InnoDB is the transactional storage engine used for the booking data. Its key contribution here is that concurrent writers can lock the rows they intend to change, verify the result and commit several table changes as one unit.

> **Why MySQL?** I need a durable answer to who owns each unit and a way to commit a paid ticket with its notification intent. These records fit one relational transaction. I can use indexed locking reads under contention and inspect the resulting rows. PostgreSQL could support the same design. MySQL 8 was already in the stack, and I have no benchmark showing it beats another engine.

## Responsibilities

One [MySQL 8.0 instance](../../docker-compose.yml) hosts four schemas. A schema names and groups tables. It does not isolate CPU, disk, backup, credentials or outages. The local services connect as root.

| Schema | Main records and owner | Important exception |
|---|---|---|
| `user_db` | [[user-service]] owns `users`, encrypted profile fields and unique email digest | Email reads the encrypted address |
| `event_db` | [[event-service]] reads `events` and counts `reservation_units` | Ticket writes those units through the event connection |
| `ticket_db` | [[ticket-service]] owns `reservations`, `tickets`, `outbox_events` | The same reservation transaction can qualify tables in both schemas |
| `email_db` | [[email-service]] owns `email_status` | Its booking reference index allows duplicates |

## Interfaces

In [PurchaseService](../../services/ticket/internal/service/purchase_service.go), `BeginTx` creates a transaction on one connection. Passing that same `*sql.Tx` to [CreateWithTx](../../services/ticket/internal/repository/ticket_repo_mysql.go) matters. A call through a separate `*sql.DB` pool could commit independently even on the same server.

| ACID property | Concrete meaning | Boundary |
|---|---|---|
| Atomicity | If the outbox insert fails, the ticket insert and unit sale roll back together | Stripe can already have charged the test payment |
| Consistency | Unique keys reject duplicate booking references. Application code checks the sold quantity | No constraint here proves every reservation has exactly its quantity of units |
| Isolation | Locking reads coordinate competing claims and settlement against expiry | A catalog read reserves nothing. A skipped row may become available |
| Durability | A committed reservation survives an application process restart | Database durability settings, replication, backups and restore tests still matter for storage loss |

## Data Model

Use the [actual DDL](../../scripts/db/init.sql) for constraints. The [earlier model](../../specs/001-event-ticket-booking/data-model.md) records design history.

- `UNIQUE(event_id, unit_number)` prevents duplicate physical inventory labels. The allocator also relies on correct seeding. The unique key alone would allow an extra distinct unit beyond capacity.
- `INDEX(event_id, status, id)` lets the allocator narrow to one event and status, then walk IDs in order. Status changes also update the index. `events.remaining_count` is a legacy field whose check constraint does not police the unit pool.
- The reservation UUID identifies the hold. A unique nullable `payment_intent_id` prevents binding a populated ID to two holds. A ticket can represent several units. `booking_ref` is unique in `tickets` and `event_id` is unique in the outbox. None of these deduplicates two new checkout requests.
- The application follows links such as `user_id` and `ticket_id`. The DDL declares no foreign keys for these relationships. Moving to independent servers would also lose the local cross-schema transaction.

### Where would a performance investigation start?

Inspect the plan for the actual access pattern. The claim index looks useful, but releasing inventory filters by `reservation_id`, which lacks a dedicated unit index. The expiry scan filters by event as well as status and time, while its index starts with `(status, expires_at)`. Large scans can expand the records examined and locked. See [InnoDB lock scope](https://dev.mysql.com/doc/refman/8.0/en/innodb-locks-set.html).

```sql
EXPLAIN SELECT id FROM event_db.reservation_units
WHERE event_id = 42 AND status = 'available'
ORDER BY id LIMIT 2 FOR UPDATE SKIP LOCKED;

EXPLAIN SELECT id FROM event_db.reservation_units
WHERE reservation_id = '00000000-0000-0000-0000-000000000001' AND status = 'reserved';
```

Compare the chosen key and estimated rows with representative data. Test `(reservation_id, status)` and `(event_id, status, expires_at)` on their respective tables against release latency, lock waits and write cost. These are candidate indexes. A plan estimate alone cannot prove throughput.

## Key Decisions

- **Conditional SQL counter.** A guarded decrement with enough stock and an affected-row check can be correct and much smaller. It serializes updates to the same event row. Unit rows spread claims and record exactly which units to release at the cost of more writes and aggregate reads.
- **Redis counter or lease.** An atomic Redis operation can decide a local winner, but the SQL reservation still has to commit. A crash between the two leaves two authorities to reconcile. Use [[redis]] for expiring sessions where loss has a different consequence.
- **PostgreSQL or a transactional key-value store.** Either can be evaluated against the same invariants. The former offers similar relational tools. The latter needs an explicit partition key and a transaction design covering all affected items. No measured requirement here justifies migrating.
- **Separate servers.** First colocate inventory, reservations, tickets and outbox under one writer, then feed catalog availability asynchronously. Alternatively use a saga, a sequence of local commits with compensating actions such as release and refund. That buys independence at the cost of intermediate states and recovery work. A read replica can serve stale-tolerant discovery, never authorize the last unit.

## Cross-references

See [[reservation-unit-pool]] for competing transactions, [[service-decoupling]] for the outbox, [[pii-encryption]] for search and [[sources/config-files]] for upgrades.
