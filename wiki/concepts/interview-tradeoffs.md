---
title: "Flash Sale System Design: Interview Trade-offs"
category: "concept"
tags: [interview-preparation, flash-sale, trade-offs, reservations, stripe]
source_count: 16
updated: 2026-12-18
---

# Flash Sale System Design: Interview Trade-offs

## Overview

Start by answering aloud. Give a definition, name the requirement, trace one operation, then explain the best competing design and the cost you accepted. The examples below are practice answers. Use first-person claims only where they match your experience. The historical Hello Interview flash-sale PDF is summarized in [[sources/config-files]]. The repository determines what is implemented.

The central invariant is: **a saleable ticket must not be allocated to more than one buyer**. MySQL is the source of truth for inventory. A reservation temporarily owns units while payment is in progress; a ticket is confirmed only after a verified Stripe webhook.

**Jump to** [architecture diagram](#high-level-architecture) · [payment](#reservation-holds-and-stripe-checkout) · [admission control](#waiting-room-and-admission-control) · [evidence](#what-the-local-simulation-proves) · [incident drills](#second-round-diagnose-an-incident) · [project pitch](#project-motivation-and-full-system-answer)

## Mock interview, first round

### “What is Redis? Isn't a map also in memory?”

> Redis is a server that keeps data structures in memory and exposes operations over the network. A Go map would be faster to access locally. My problem is that User creates a login session and Ticket runs in a different process. They need to agree on whether a token still works. With Redis they can consult the same expiring key and logout can delete it. The price is that protected requests now depend on Redis.

**“Then why not MySQL? You already run it.”** I could use a session table with an indexed token digest and check expiry in the query. It would simplify infrastructure and help coordinate account deletion. Redis gives me expiration and sorted sets for rate limits, and keeps session refresh writes away from the inventory database. I would compare the latency and failure rates of both under mixed browsing and booking load. I have no benchmark proving SQL sessions were too slow.

**“So Redis is just a cache?”** For a cache miss I could reload the authoritative value. Here there is no second session record. A lost key means reauthentication. Redis also stores recent rate-limit attempts, where an outage has a different policy. Trace [session creation](../../services/user/internal/service/auth_service.go) and [validation](../../services/shared/pkg/middleware/auth.go) in [[redis]].

**“If I pull the plug during checkout?”** A new protected request gets 401 on a failed Redis read. A request that has already passed middleware may continue. A signed Stripe callback uses different authentication. Public browsing still uses MySQL. The login limiter may fail open but login itself needs a successful session write. This is why I would distinguish Redis timeouts from ordinary expired keys in telemetry.

### “What is Kafka? Why did you need it to send email?”

> Kafka is a platform for retaining and reading streams of events. Producers append records to topic partitions. Each consumer group tracks how far it has read. That lets Email catch up after downtime and a future analytics group replay the same retained purchases independently. The immediate requirement was to keep email outside settlement. A SQL job table would do that too. Kafka is a project constraint and a way to learn replay and independent subscriptions. The cost is running the broker and getting offsets, retries and duplicate effects right.

**“If you remove Kafka tomorrow, do buyers lose tickets?”** The paid ticket and publication intent live in MySQL. On an already running instance a broker outage grows the unpublished backlog. New Compose startup waits for Kafka initialization. To remove Kafka permanently I would replace the relay destination with a durable job handoff and preserve deduplication and backlog monitoring. Dropping the handoff and launching a goroutine would lose work on process death.

**“Do you guarantee one email?”** No. A relay can publish twice after a crash. The email table checks a reference before insertion but lacks a unique claim. More subtly, a bad record can be skipped when a later offset commits. I would durably accept a unique notification job or quarantine it before advancing, then handle uncertain provider success separately. The current provider only logs. See [[kafka-consumer]] and [[email-retry-strategy]].

**“Why is one partition important?”** One active consumer in the Email group owns the purchase partition. A second group can independently see every retained record. Adding members to the first group does not split that one partition. Adding partitions addresses parallelism. Replication addresses loss of a broker. We currently have one of each. See [topic creation](../../scripts/kafka/init-topics.sh) and [[kafka]].

### “Why MySQL? Couldn't Redis decrement a number atomically?”

> MySQL is a relational database. With InnoDB I can lock a set of available units, assign them to one reservation and commit or roll back together. Later I can commit the paid ticket, sale and outbox in the same engine. A Redis decrement could be atomic inside Redis but a crash before creating the SQL reservation would still leave a discrepancy. PostgreSQL could also support this design. The important choice was keeping the ownership transition in one transactional store.

**“Does skipping locks prevent overselling?”** Locking, restricting the update to available units and checking the quantity protect ownership. Skipping changes waiting behavior. If A locks the last unit and later rolls back, B can get a safe 409 in the meantime. A counter with a guarded decrement would be simpler under low contention. See [the allocator](../../services/ticket/internal/service/purchase_service.go) and [[mysql]].

### “Which trade-off would you reverse first?”

> For a small commercial team with one email worker I would consider a modular service plus MySQL jobs before taking on Kafka operations. For this project I would first fix recovery and data handling. A duplicate checkout request can create two holds, a consumer error can be skipped, and the delivery table stores the recipient in plaintext. Increasing partition count would fix none of those.

## High-level architecture

```mermaid
flowchart LR
    Browser[Browser / Checkout UI]
    User[User Service]
    Event[Event Service]
    Ticket[Ticket Service]
    Stripe[Stripe test mode]
    CLI[Stripe CLI webhook forwarder]
    Redis[(Redis sessions and limits)]
    MySQL[(MySQL)]
    Units[(event_db.reservation_units)]
    Reservations[(ticket_db.reservations)]
    Tickets[(tickets and outbox_events)]
    Kafka[(Kafka)]
    Email[Email Service]
    Provider[Email provider]

    Browser -->|login / bearer token| User
    User <--> Redis
    Browser -->|browse events| Event
    Event --> MySQL
    Browser -->|reserve with bearer token| Ticket
    Ticket -->|validate session| Redis
    Ticket --> Units
    Ticket --> Reservations
    Ticket -->|create PaymentIntent| Stripe
    Browser <-->|client secret / confirm payment| Stripe
    Stripe -->|signed webhook| CLI
    CLI --> Ticket
    Ticket -->|atomic settlement + outbox| Tickets
    Tickets -->|outbox relay| Kafka
    Kafka --> Email
    Email --> MySQL
    Email --> Provider
```

The four services run as separate processes, while their logical databases currently share one MySQL server. Redis stores authentication sessions and rate limits. MySQL owns inventory. Stripe test mode is external to the local services, and the Stripe CLI forwards signed webhook events to the Ticket Service during development.

The project has two goals worth stating plainly in an interview: learning how flash-sale systems protect scarce inventory under high concurrency, and learning how GitHub's spec-driven development workflow can make AI-assisted development more deliberate. Some technology choices are therefore learning choices as well as workload choices. Do not claim that a local learning project required Kafka or microservices at production scale.

### Main purchase flow

1. The user authenticates and receives a bearer token backed by a Redis session.
2. The browser asks the Ticket Service to reserve a quantity for an event.
3. In a short MySQL transaction, the Ticket Service claims available unit rows with `FOR UPDATE SKIP LOCKED`, creates a pending reservation, and marks the units reserved.
4. After committing, the Ticket Service creates a Stripe PaymentIntent and returns its client secret. No MySQL row locks are held while Stripe or the user completes payment.
5. The browser confirms payment with Stripe.js. Stripe sends a signed webhook through the local Stripe CLI forwarder.
6. After signature verification, the Ticket Service atomically marks the units sold, creates a ticket, marks the reservation purchased, and inserts an outbox event.
7. An outbox relay publishes the event to Kafka; the Email Service consumes it and sends the confirmation asynchronously.

If available inventory is insufficient, the reservation path attempts to reclaim a bounded batch of expired reservations and retries allocation. A matching late Stripe success for an expired hold triggers a refund request.

For each interview answer, use this sequence:

1. State the requirement or workload assumption.
2. Explain the choice and a credible alternative.
3. Say what the choice guarantees or improves.
4. Name its cost, limit, and failure mode.
5. Say what metric or requirement would make you evolve it.

Avoid presenting scale assumptions as measured facts. The repository's local 10,000-request reservation simulation is useful evidence for its tested setup; it does not establish Stripe or production capacity for a million users.

## Inventory authority: MySQL unit pool instead of a Redis lock

### Choice and benefit

`event_db.reservation_units` has one row per saleable unit. The Ticket Service selects available rows using `SELECT ... FOR UPDATE SKIP LOCKED`, reserves the selected units in a short transaction, and writes the reservation record in that transaction. Redis is not part of the inventory correctness path.

This keeps a single authority for whether each unit is available, reserved, or sold. There is no Redis lock state that must be reconciled with MySQL inventory after a crash or partial failure. `SKIP LOCKED` lets concurrent transactions claim different rows instead of queueing on one shared inventory counter.

### Costs and alternatives

- **More rows and indexes:** the database stores one row per unit. This is direct and auditable, but increases storage, index size, and migration/backfill work.
- **Database remains the contention boundary:** row-level allocation avoids one hot counter, but MySQL CPU, index pages, connection pools, and transaction throughput still have limits.
- **`SKIP LOCKED` can return fewer units:** a concurrent transaction may hold rows that are still in flight. A request can safely get fewer rows than requested and return insufficient inventory, even if those other transactions soon roll back.
- **Counter alternative:** an atomic conditional decrement is compact and can prevent overselling, but all buyers for one event contend on the same row.
- **Redis lock alternative:** it can coordinate outside the database, but introduces a second piece of state and more failure cases around lease expiry, lock ownership, and database reconciliation. Redis remains useful for sessions in this project; it simply does not decide inventory availability.

### Interview answer

> “I made MySQL the inventory authority and represented each saleable ticket as a row. A short transaction claims units with `FOR UPDATE SKIP LOCKED`, which avoids reconciling a Redis lock with the inventory state. The tradeoff is more database rows and continued database contention at high load. If measurements showed that the database could not safely absorb the admitted write rate, I would add admission control first and then revisit partitioning or inventory ownership.”

## Reservation holds and Stripe checkout

### Important distinction: inventory hold versus database lock

The system reserves inventory for a configurable checkout window of ten minutes by default, but it **does not keep MySQL row locks open for ten minutes**. It locks available unit rows only inside the brief reservation transaction, commits the `reserved` state, and then calls Stripe. Stripe network latency and a user's time entering payment details do not hold SQL row locks.

### Why hold inventory while payment is in progress?

If payment happened before inventory was secured, multiple buyers could pay for the same final unit. A reservation establishes ownership first and gives the buyer a bounded time to complete checkout. The cost is that an abandoned or slow checkout temporarily makes those units unavailable to others.

The argument that one million visitors may produce only thousands of simultaneous payment attempts can be a reasonable **capacity assumption**, but it must be stated and validated. The useful quantity is active checkout concurrency, which depends on arrival rate, conversion, and checkout duration—not the total number of visitors alone. Validate it against MySQL write/connection capacity, Stripe API limits, and the number of units that can be held concurrently.

### Stripe integration choice

The server creates a Stripe PaymentIntent after committing the reservation and returns its client secret. The browser confirms the payment directly with Stripe.js. The server confirms the booking only after receiving and verifying Stripe's signed webhook. A browser success response is not treated as proof that the server has settled the payment.

This keeps payment details away from the application server and makes Stripe's asynchronous result the input to fulfillment. It also means confirmation is eventually consistent: the payment may finish before the webhook arrives or is processed.

### Payment failure and partial failure cases

- A failed card attempt records the payment error and leaves the hold open until expiry, allowing the user to retry.
- An explicit matching PaymentIntent cancellation releases a pending hold.
- A PaymentIntent creation failure attempts to release the reservation. The release can also fail.
- If the service stops after committing a hold but before creating the PaymentIntent, the hold remains until it expires and is reclaimed.
- If Stripe creates the intent but the service fails to save its ID, the external intent may need reconciliation. The PaymentIntent uses a reservation-based idempotency key, which helps retry creation safely but is not a complete reconciliation system.
- A successful payment arriving after the reservation expired must not create a ticket for units that may have been reallocated. The current code refunds that late payment with an idempotency key.

### Interview answer

> “We hold inventory during checkout to avoid accepting payment for a ticket we cannot allocate, but we release all database row locks before calling Stripe. Ten minutes is a product and capacity choice: it bounds how long an abandoned checkout ties up inventory. I would justify the expected concurrent-checkout count using peak arrival rate and checkout duration, and validate it against database and Stripe limits. The verified webhook, rather than the browser, settles the booking; the cost is eventual confirmation and the need to handle duplicates, retries, expiry races, and late-payment refunds.”

## Expired reservation reclamation: on demand and scheduled cleanup

### Why not rely on a cron job alone?

If expired reservations remain marked `reserved` until a periodic sweeper changes them, then a buyer arriving just after the expiry deadline can be blocked until the next sweep. With a ten-second interval, the delay can approach ten seconds. That is undesirable in a flash sale, where available inventory should be reusable as soon as its hold expires.

The project performs **on-demand reclamation** in the purchase path: it first tries to claim available units; if the pool cannot satisfy the request, it reclaims a bounded batch of expired holds for that event and retries. Reservation status checks can also release the specific expired reservation being queried. So the purchase path does not need to wait for a periodic job to make expired inventory eligible again.

### What on-demand reclamation buys and costs

- **Benefit:** cleanup work is triggered by demand for that event instead of sweeping every event on a fixed schedule.
- **Benefit:** there is no periodic-job lag before a purchase request tries to reuse expired inventory.
- **Cost:** if an event is idle, expired rows can remain pending in storage until a status check or later purchase touches them.
- **Cost:** reclamation is capped at 100 expired reservations per attempt. A large backlog may take several requests to drain, and the current request can still fail if one batch does not free enough units.
- **Concurrency:** the implementation locks expired reservation records and uses `SKIP LOCKED`, so concurrent reclaimers can work without waiting on the same locked rows. Reclamation and allocation remain database transactions.
- **Locking tradeoff:** row-level `FOR UPDATE SKIP LOCKED` lets reclaimers process different expired reservations concurrently, but a transaction may skip rows another reclaimer holds and temporarily reclaim too few units. A per-event mutex could prevent overlapping cleanup and reduce such conflicts, at the cost of serializing cleanup for that event and adding lock lifecycle handling. A system-wide mutex would also block unrelated events. The current implementation has no separate global or per-event mutex.
- **External Stripe cancellation:** after database reclamation commits, the service attempts to cancel associated PaymentIntents. Cancellation is an external side effect and can race with successful payment; if success wins after expiry, the webhook path requests a refund.

A periodic sweeper is not inherently incompatible with this design. It could help keep idle data tidy and improve operational visibility, but it should not be the only mechanism that makes expired units reusable. The request path should still use expiry timestamps and reclaim expired inventory synchronously when demand needs it.

Keep row-level locking unless measurements show that concurrent reclamation causes meaningful contention or user-visible false conflicts. If needed, consider a per-event lock around the reclamation step only. MySQL `GET_LOCK()` locks belong to a database session and are not released by transaction commit or rollback, so use requires explicit release and care with pooled connections. [MySQL locking reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html) [MySQL locking functions](https://dev.mysql.com/doc/refman/8.4/en/locking-functions.html)

### Interview answer

> “A cron-only expiry design leaves a gap between the deadline and the next sweep. I reclaim expired holds when a new reservation cannot get enough available units, so the buyer does not wait for the sweep interval. The tradeoff is lazy cleanup for idle events, and the current reclaim batch is bounded at 100, so a very large backlog can take repeated requests to drain. A background sweeper could still be added for housekeeping, but correctness and availability on the purchase path should not depend on its schedule.”

## Waiting room and admission control

The PDF includes a virtual waiting room and an admission controller for cases where incoming traffic exceeds the database's safe write rate. The project does not implement that layer. The reservation-unit pool protects the inventory invariant; it does not by itself protect the service from a massive burst of requests.

A waiting room can smooth the rate admitted to the purchase path, reduce overload, and provide an explicit queue experience. It adds queue state, operational complexity, and fairness questions. The PDF describes randomized ordering before sale start, FIFO ordering after sale start, and one queue entry per account. Redis can store queue state without becoming the source of truth for inventory: the queue controls admission, while MySQL decides whether a unit can be reserved.

If the workload assumption is that only a few thousand users enter payment, still distinguish that from request concurrency. A million visitors can create a burst of reservation requests even if only a smaller subset ever reaches payment. Admission control is about protecting the reservation service from the burst, not merely limiting active Stripe checkouts.

## Atomic purchase state and transactional outbox

After a verified successful webhook, one MySQL transaction updates `event_db.reservation_units` (reserved units become sold) and `ticket_db.reservations` (the reservation becomes purchased), then inserts rows into `ticket_db.tickets` and `ticket_db.outbox_events`. These four table changes commit together, so the booking state and durable intent to notify downstream services cannot be committed separately on the current shared MySQL server.

The relay later updates the outbox row with a lease and attempt count, publishes asynchronously to Kafka, then marks the row published or schedules a retry. This keeps email delivery outside the checkout response. The relay attempts **at-least-once publication**. Kafka may accept an event and the relay may fail before recording it as published, so the event can be sent again. Consumers need idempotency. The Email Service records the resulting delivery state in `email_db.email_status`.

This transaction spans `event_db` and `ticket_db` schemas on the same MySQL server. That is operationally simple for this project, but it couples the transaction to a shared server. If the schemas move to separate servers, the purchase flow needs a saga or a redesigned ownership boundary rather than assuming a cross-server SQL transaction.

## Data model and availability reads

One unit row per ticket makes allocation and state transitions explicit. The `(event_id, status, id)` index supports selecting available rows. Unit-level state is more auditable than a single mutable count, but it creates more records and requires migrations to backfill existing inventory correctly.

The event catalog's availability count is an aggregate over unit rows. It accurately describes the database state at query time, but is not a promise: another reservation can claim units immediately after the response. The reservation transaction is the final authority, and the client must handle an insufficient-inventory response.

## API, identity, and fairness boundaries

The reservation endpoint requires an authenticated bearer token and scopes reservation status to its owner. This is important because a reservation ID alone should not authorize access to another user's checkout state. Quantity is bounded (1–10) to keep one buyer from consuming an unbounded number of units in a single request.

The design does not by itself establish fairness among users or stop bots. `SKIP LOCKED` is a concurrency technique, not a queue-ordering guarantee. If fairness, bot defense, or pre-sale access rules become requirements, add explicit admission, identity, and rate-limit policy rather than claiming the database allocation order is fair.

## Service boundaries and shared infrastructure

The User, Event, Ticket, and Email services separate identity, catalog, checkout, and delivery responsibilities. This makes ownership and asynchronous boundaries visible, and lets the Email Service be unavailable without making email part of the purchase request. It is also useful for learning service design.

The cost is operational and network complexity: each service needs configuration, health checks, deployment, logs, and failure handling. These are logical service boundaries, not fully independent microservices yet. All four logical databases run on one MySQL server, and Ticket Service reads event data while Email Service reads user email data directly. That weakens ownership and makes the shared database a common capacity and failure boundary. A modular monolith would be simpler for a small product; separate services make sense here because the project is explicitly exploring distributed-system patterns.

The services use Go, which provides a compact runtime and straightforward HTTP services and concurrency primitives. The tradeoff is a language-specific ecosystem and, for Kafka, a CGO/native-library dependency that affects container builds. Use Go as a pragmatic implementation choice, not as the reason the architecture is correct.

## Redis sessions and rate limits

Redis remains useful for opaque login sessions and rate-limit state. It gives all service instances access to shared key-value data, supports TTL expiry, and makes session revocation a key deletion. A process-local map would be fast but would be different in each process and lost on restart. A relational session table is another option, with more MySQL reads on authenticated requests.

Redis also adds an availability dependency: authenticated routes need the session lookup, and rate limiting is not currently a hardened abuse-control boundary. The limiter keys on `RemoteAddr` (including the source port), performs multiple non-atomic operations, and allows the request through if Redis errors. A production limiter should identify clients behind a trusted proxy, update counters atomically, and define fail-open versus fail-closed behavior.

The original purchase design used Redis distributed locks. That was a reasonable experiment in shared coordination, but it separated lock state from durable inventory state in MySQL and created lease-expiry and reconciliation cases. The current implementation removed Redis from inventory allocation. Describe the lock as a historical experiment.

## Kafka choice and message semantics

Kafka carries `ticket.purchased` from Ticket Service to Email Service, so checkout does not synchronously call the email provider. It can retain events while a consumer is down, and consumer groups allow processing to be scaled independently. A retained log also gives a path to replay or add consumers.

The tradeoff is a broker and its operational, schema, offset, and duplicate-processing complexity. Kafka is not automatically the best choice for one email worker: RabbitMQ or a managed queue can be simpler for task delivery, and a managed broker can reduce operations. In this project Kafka is also a learning choice for durable event-stream processing; the single email consumer alone does not prove that Kafka is required by scale. The `user.created` topic has a producer but no active consumer, so describe that as an extension point, not a live business flow.

The current consumer is vulnerable to both replay and skipped work. A crash after sending but before commit can repeat a record. If offset 41 fails and the handler continues, committing a successful 42 moves the group to 43. The previous failure has no automatic recovery in that case. A durable handoff before commit and an atomic unique job claim address different parts of this problem.

## Email delivery and actual retry behavior

Keeping email in a separate consumer means provider latency or downtime does not block ticket settlement. Persisted email status makes delivery outcomes inspectable, and the provider interface creates a seam for replacing the current `LogProvider` with a real provider.

The cost is eventual delivery, duplicate handling, and a separate retry lifecycle. Be precise about the implementation: a retry service and backoff schedule exist, but the current retry update helper updates the last-attempt time but does not persist the incremented retry count. The documented retry/dead-letter policy is therefore not reliably enforced by the current code. Do not claim production-grade exponential retries or a complete dead-letter workflow; describe the intended behavior and this implementation gap.

## Identity, authentication, and PII

The User Service owns registration and login. Passwords are stored as bcrypt hashes; session tokens are opaque and Redis-backed rather than self-contained JWTs. Opaque sessions make immediate logout straightforward because the server can delete the session. JWTs can reduce per-request session reads, but immediate revocation then needs short expiries, refresh-token controls, or a blocklist.

The tradeoff is Redis dependency on authenticated requests and rolling expiry that needs a deliberate absolute session lifetime. Application-level AES-GCM encryption protects selected PII fields in the database and is portable across database engines. It complicates search, key rotation, and operations; the email lookup value is an unkeyed SHA-256 hash, which can be guessed offline for common email addresses. User and Email use one configured 32-byte key directly. The delivery status and logging provider also expose the decrypted address. Do not claim complete PDPA compliance from encryption and anonymization alone; retention, access, deletion, key rotation, and audit processes are broader requirements.

## Event catalog and API scope

The Event Service exposes a public paginated catalog; browsing does not require login, while reservation does. This keeps discovery simple and avoids unnecessary authentication on reads. Availability is calculated from available reservation-unit rows, but that count is only a point-in-time view; the reservation transaction decides whether a request succeeds.

Search, filtering, organizer administration, and a gateway/BFF are deferred. This keeps the learning project focused on booking correctness, but limits product usability and central policy management. Add them when query volume, product needs, client count, or public-edge policy justifies their cost.

## Local development and deployment choices

Docker Compose starts the services and local dependencies with low setup cost. That is a good fit for reproducible learning and manual inspection. It is not a production orchestrator: the topology is single-region, Kafka is a single broker with replication factor one, and the project lacks production rollout, backup, disaster-recovery, and resource-management policies. Kubernetes would add scheduling and rollout controls, but would not by itself make the data services highly available or the application production-ready.

The current CI workflow builds and vets Go, runs unit/integration/E2E jobs, and builds service images; main pushes images to GHCR. This creates repeatable build evidence and traceable SHA tags. Publication does not wait for test jobs in this workflow. It does not deploy, perform a deployed smoke test, enforce coverage, or run image/dependency security scans. Treat CI as build-and-test automation, not full continuous delivery.

## Testing and evidence limits

Mocks and embedded Redis make much of the test suite fast and independent of Docker. This supports quick feedback in local development and CI. The cost is lower confidence in real MySQL migrations, Kafka offsets and acknowledgements, cross-database behavior, and dependency failures. The E2E test uses in-process stubs and does not prove a real purchase-to-email flow. The manual reservation burst exercises the real local MySQL allocation path, but it is not a production capacity benchmark.

The constitution specifies TDD and a core-logic coverage target, but those documents are not proof that every feature followed TDD or that CI enforces that threshold. Describe the tests that exist and their scope, not the aspirational requirement as an achieved guarantee.

## Spec-driven development and AI use

The development workflow keeps a constitution, specification, plan, and task breakdown as artifacts before and alongside implementation. The benefit is that requirements and constraints are reviewable, tasks are bounded, and AI has a clearer context than a one-line feature request. This directly served the goal of learning to use AI effectively while learning flash-sale design.

The cost is maintaining artifacts: specs can drift, detailed plans can encode a bad assumption, and AI-generated code can look plausible without meeting the invariant. The human still owns the architecture, implementation review, and evidence. In an interview, name a concrete example where you used the spec to constrain AI output, then describe how you checked the resulting behavior. Avoid implying that the presence of specs or AI guarantees correctness.

## Operations and scale signals

HTTP request logs and correlation IDs provide a basic cross-service trail. Metrics, tracing, dashboards, and alerts are deferred, so operators would have limited visibility into lock waits, pool saturation, Kafka lag, email backlog, and webhook delay. The project is also single-region and does not implement a waiting room, fairness guarantee, bot defense, or multi-region inventory ownership.

If this were moving toward production, measure reservation latency percentiles, MySQL CPU/lock waits and connection-pool saturation, conflict rates, outbox age/retries, Kafka consumer lag, email delivery age, and payment webhook delay. Use those measurements to choose admission control, partitioning, managed services, or further isolation. Do not infer million-user capacity from a local 10,000-request run.

## Failure and security boundaries

- **Stripe webhook authenticity:** verify the Stripe signature before processing events; reject live-mode events in this test-mode project.
- **Webhook retries and ordering:** apply state transitions idempotently. A cancellation or failure arriving after purchase must not undo the purchase.
- **Late payment:** never issue a ticket for an expired reservation whose units may have been reallocated; refund the payment.
- **Redis outage:** inventory correctness remains in MySQL, but authenticated routes may still depend on Redis-backed sessions.
- **MySQL outage or saturation:** reservations cannot be made safely; admission control and database capacity planning are needed before claiming high-scale availability.
- **Single-region topology:** the project does not solve cross-region inventory coordination, multi-region failover, or regional disaster recovery.
- **Test-only payment setup:** the current integration is Stripe test mode. Production key management, reconciliation, dispute handling, and broader payment methods are out of scope.

## What the local simulation proves

The documented simulation sent 10,000 reservation requests through the local reservation path with a fake payment gateway. In one recorded run, 500 requests succeeded for a 500-unit event, 9,500 received conflicts, and no request returned a 5xx. It verifies the unit-allocation behavior for that local configuration and checks the resulting inventory invariant.

It does not exercise Stripe checkout or webhook settlement, and it is not a production-capacity benchmark. The [historical run](../log.md) recorded p95 of 9.088 seconds including client waiting. The load generator was capped at 1,000 HTTP connections and the simulation's MySQL pool at 100 connections. Do not infer million-user capacity from this result. Useful next measurements include reservation latency percentiles, database CPU and lock waits, pool saturation, expiry-backlog size, webhook processing lag, and behavior during dependency failures.

## Second round, diagnose an incident

Cover the right column and explain the first piece of evidence you would seek.

| Interviewer’s observation | Reasoning to practice |
|---|---|
| “The catalog shows zero, yet a buyer just reserved two.” | Count only includes stored available rows. The shortage path can reclaim expired holds and retry. Compare timestamps and statuses in [[event-service]] |
| “My card succeeded before the deadline. Where is my ticket?” | Compare provider completion, webhook arrival and locked reservation state. Processing can occur after expiry. Verify refund outcome before claiming resolution |
| “Kafka lag is zero and no email arrived.” | Check outbox age first. An unpublished event creates no Kafka lag. Then inspect skipped offsets, email job state and the logging provider |
| “p95 was nine seconds. Did MySQL take nine seconds?” | The historical p95 includes client connection waiting. Separate client queue time, middleware time, pool wait, SQL and payment setup before assigning blame |
| “One million visitors arrive. How many database connections?” | Separate browsers from reservation attempts. At a hypothetical 200 transactions/s and 50 ms mean connection occupancy, the steady average is 10 busy connections. Bursts, variability, other queries and headroom require measurement. Never reserve a connection throughout card entry |
| “The app reports healthy but confirmations stopped.” | HTTP liveness is independent of the consumer goroutine. Check reader errors, last progress, backlog and retry scanner age. Avoid automatic restarts based solely on an idle topic |
| “Could I split the databases next sprint?” | Identify the tables sharing one transaction, move them under one writer first or design compensation. Changing a DSN alone breaks that assumption |

**Practice standard.** For each answer, name one observable failure, the relevant code or row, a simpler workable alternative and a measurement that could change the decision. If you cannot name what the alternative does better, revisit [[trade-offs]].

## Interview narrative

> “The main invariant was that two buyers must never reserve the same ticket. I made MySQL the inventory authority and represented each saleable ticket as a unit row, so correctness does not depend on Redis lock state. Requests claim rows with `FOR UPDATE SKIP LOCKED` inside a short transaction and commit a timed hold before contacting Stripe. The buyer confirms payment with Stripe.js; the server marks the booking purchased only after a verified webhook. Expired inventory is reclaimed on demand when a new request cannot get enough units, so the buyer does not wait for a periodic cleanup job. The costs are more MySQL rows, continued database capacity limits, eventual payment confirmation, lazy cleanup for idle events, and races that require idempotent cancellation or refund handling. The project’s 10,000-request local test validates the reservation invariant for that setup, not a million-user production claim. If traffic exceeded the database’s safe write rate, I’d add admission control while keeping MySQL authoritative for inventory.”

## Project motivation and full-system answer

> “I created this project to learn two things: how flash-sale systems handle high concurrency, and how to use AI effectively through GitHub’s spec-driven development workflow. The system’s core invariant is that a ticket can only be allocated once. I first tried Redis locks, but keeping lock state in Redis while inventory lived in MySQL gave me two coordination states to reconcile. I changed the purchase path so MySQL owns inventory and claims ticket rows transactionally. Redis still handles sessions and rate limits, where shared TTL-based state is useful. After payment is verified through Stripe’s signed webhook, a MySQL outbox records the event with the purchase, and Kafka carries it to the Email Service asynchronously. I chose Kafka partly to learn durable event streaming; for a single email consumer, a simpler queue could also work. I used specs, plans, and tasks to give AI bounded context and reviewable work, while I remained responsible for architecture and checking behavior. This is a learning project: the local reservation burst is useful evidence for that setup, not proof of production-scale capacity.”

When asked “why this technology?”, avoid defending it in isolation. State the requirement, why the chosen tool meets it, the nearest credible alternative, the cost you accepted, and what evidence would cause you to change it. For Redis, distinguish the original lock experiment from its current session/rate-limit role. For Kafka, distinguish a learning choice from a requirement imposed by one email consumer.

## Cross-references

- [[reservation-unit-pool]] — implementation details and source design scope
- [[ticket-service]] — reservation, payment, and webhook responsibilities
- [[mysql]] — schemas and shared-server transaction boundary
- [[redis]] — session store, not inventory authority
- [[service-decoupling]] — outbox and asynchronous email delivery
- [[testing-strategy]] — simulation scope and verification limits
- [[trade-offs]] — broader architecture decision record
