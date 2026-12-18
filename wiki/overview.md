---
title: "System Overview"
category: "entity"
tags: [overview, architecture, synthesis]
source_count: 12
updated: 2026-12-18
---

# System Overview

## The Big Picture

This is a distributed event ticket booking platform with four independently deployable Go services. Ticket availability is kept in MySQL reservation-unit rows and allocated transactionally, without a Redis purchase lock or a hot per-event inventory counter.

| Service | Port | Responsibility |
|---------|------|----------------|
| [[user-service]] | :8081 | Identity, authentication, PII management |
| [[event-service]] | :8082 | Public catalog of upcoming events |
| [[ticket-service]] | :8083 | Timed reservations, Stripe test checkout, paid-ticket settlement, and outbox relay |
| [[email-service]] | :8084 | Async Kafka consumer for confirmation delivery |

## Three questions to ask before naming a technology

| Question | Authority | What happens if it disappears? |
|---|---|---|
| May this caller act as user 42? | [[redis]] maps a bearer token to an ID, and also holds authentication rate limits | Protected requests fail. Public browsing and signed payment webhooks use other paths |
| Who owns the last unit? | [[mysql]] coordinates unit rows and paid booking records across four logical databases | Stop allocating. A cached count cannot safely decide |
| Who still needs to hear about a purchase? | MySQL outbox tracks unpublished work, [[kafka]] retains records and group progress, Email tracks attempts | Check each stage separately. A paid ticket can exist without an email |

**Try explaining one order.** A buyer requests two tickets. The API returns 201 after reserving two units and setting up Stripe. The buyer owns a temporary hold. A verified, matching success before the deadline creates one ticket for quantity two and one outbox event. The email worker can run later. These are three different milestones for the customer.

Start with [[interview-tradeoffs]] for practice or [[trade-offs]] for a decision-by-decision review. The [service entry points](../services/) and [local topology](../docker-compose.yml) show the runtime boundaries.

## The Reservation and Payment Flow

```mermaid
sequenceDiagram
    participant Client
    participant Redis
    participant Ticket as Ticket Service
    participant MySQL
    participant Stripe
    participant CLI as Stripe CLI
    participant Kafka
    participant Email as Email Service

    Client->>Ticket: POST /api/v1/tickets/reservations
    Ticket->>Redis: auth middleware validates session
    Redis-->>Ticket: authenticated user context
    Ticket->>MySQL: BEGIN reservation transaction
    Ticket->>MySQL: SELECT available units FOR UPDATE SKIP LOCKED
    opt first claim is short
        Ticket->>MySQL: reclaim expired holds and retry the claim once
    end
    alt still short
        Ticket->>MySQL: commit cleanup without creating a new hold
        Ticket-->>Client: 409 Conflict
    else enough units
        Ticket->>MySQL: create reservation and mark units reserved
        Ticket->>MySQL: COMMIT
        Ticket->>Stripe: create test PaymentIntent outside transaction
        Stripe-->>Ticket: intent ID and client secret
        Ticket->>MySQL: attach intent to unexpired pending hold
        Ticket-->>Client: 201 with client secret
        Client->>Stripe: confirm card payment
        Stripe-->>CLI: signed webhook
        CLI->>Ticket: forward event
        Ticket->>MySQL: sell units and create ticket + outbox
        Ticket->>MySQL: COMMIT settlement
        Ticket->>Kafka: relay outbox event asynchronously
        Kafka--)Email: consume ticket.purchased
    end
```

## Governing Principles

All work is governed by the [[constitution]]:

1. Security-First — protect PII. Email storage and logs still expose recipient data.
2. Concurrency Management — claim inventory unit rows and commit the purchase atomically.
3. Service Decoupling — async messaging for side effects.
4. Test-Driven Development — unit and integration coverage for core logic.

## Key Architectural Decisions

- [[pii-encryption]] — application-level AES-256-GCM encryption
- [[reservation-unit-pool]] — MySQL unit rows spread concurrent claims and are the inventory source of truth
- [[service-decoupling]] — Kafka over direct HTTP for asynchronous side effects
- [[session-management]] — Redis-backed opaque tokens and single-session logout

## Known Limitations

- Ticket Service reads `event_db` directly → tagged `TODO(v2)` for Event Service API
- Stripe test-mode simulation only; no live payment credentials are accepted
- Expiry cleanup is on demand (when the pool is short or owner checks status), not a scheduled worker
- Local single-server topology with no regional failover
- The Kafka Go client uses a native library. This build uses Debian and CGO
- Cross-schema transaction requires one shared MySQL server; separate servers need a saga/reservation flow

The diagram shows a successful payment. On actual failures, see [[ticket-service]] for refunds and [[kafka-consumer]] for skipped offsets. The default provider logs a confirmation. The [local burst](log.md) exercised the hold step with a fake payment gateway.

## Cross-references

- [[constitution]] — governing principles
- [[reservation-unit-pool]] — inventory allocation design
- [[trade-offs]] — conscious scope decisions
- [[testing-strategy]] — test practices
- [[ci-cd-pipeline]] — CI and Docker image publishing
- [[sources/specs]] — specification traceability
- [[sources/config-files]] — infrastructure configuration
- [[sources/code-structure]] — source layout
