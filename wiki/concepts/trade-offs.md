---
title: "Architecture Trade-offs: Resume Deep Dive"
category: "concept"
tags: [trade-offs, architecture, technical-debt, interview-preparation, v1-scope]
source_count: 17
updated: 2026-12-18
---

# Architecture Trade-offs: Resume Deep Dive

## Overview

The hardest question is **which state must agree immediately?** Two buyers must never own the same unit. A successful settlement must leave a matching ticket, sold quantity and publishable event. An email can arrive later. A displayed count can be stale. These differences explain why the project uses several storage and messaging mechanisms.

Read each decision as an argument you can challenge. Code links establish what runs. Benefits are design reasoning unless a measurement is given. A missing retry update is a defect, while choosing one shared database for a learning project is a scope decision. See [[interview-tradeoffs]] for shorter spoken answers.

**Jump to** [simpler architecture](#would-i-build-the-same-system-with-fewer-components) · [Go and services](#service-boundaries-and-repository-shape) · [inventory](#purchase-correctness-and-concurrency) · [Stripe](#choosing-a-hold-duration-and-a-recovery-policy) · [Kafka](#asynchronous-messaging-and-email-delivery) · [Redis](#redis-versus-keeping-everything-in-memory) · [priorities](#what-would-i-fix-first)

## Executive Summary

| Decision | What it optimizes | Main cost | Production evolution |
|---|---|---|---|
| Four-service Go monorepo | Clear domain boundaries with fast iteration | Shared module and packages couple releases | Split modules/repos only when team ownership and release cadence diverge |
| One MySQL instance with four databases | Logical data ownership without four operational stacks | Shared credentials and failure domain | Separate instances, service accounts, backups, and independent scaling |
| MySQL reservation-unit allocation | Avoids double allocation while keeping inventory authority in SQL | More rows; MySQL remains the capacity boundary | Add admission control, then revisit partitioning or inventory ownership based on measured contention |
| Kafka for confirmation email | Settlement can commit while Email is offline | Duplicate publication and skipped consumer work are possible | Monitor outbox backlog and deduplicate by stable event ID |
| AES-256-GCM application encryption | Column-level PII protection for profile fields | Key lifecycle and searchable encrypted data remain hard | KMS/Vault envelope encryption, rotation, keyed lookup hashes |
| Opaque Redis sessions | Shared validation and single-token logout | Redis is on every authenticated request | Add user session index and absolute lifetime; assess short-lived JWTs only if needed |
| Docker Compose and mock-heavy tests | Reproducible, fast development feedback | Limited evidence for real distributed infrastructure | Add a smaller real MySQL/Redis/Kafka CI lane |

## How To Tell The Story

Use this structure for any decision:

1. State the workload or constraint.
2. Explain the choice and the alternative deliberately not chosen.
3. Name the concrete benefit it provided in v1.
4. Name the failure mode, scaling limit, or coupling it introduced.
5. Describe the observable signal that would cause an upgrade and the next design.

> I used two short commits. First I claimed units and stored a timed hold. After a verified Stripe success, I committed the sale, ticket and notification intent together. The buyer can take minutes to pay without holding SQL locks. That leaves a race at expiry, so I check the locked reservation and request a refund for a matching late success. I would measure late refunds alongside abandoned inventory before changing the deadline.

Do not overclaim. Earlier specs describe Redis locking, per-user keys and a terminal email retry policy. Use [[sources/specs]] to distinguish a retired design from an implementation gap.

## Would I build the same system with fewer components?

For a small team with one confirmation email and no independent subscribers, a modular Go application, one SQL database, a session table and a durable jobs worker would be a credible baseline. Keep the reservation and payment state machine. Add a component when the problem it removes is worth the failure mode it adds. The [[constitution]] fixes some choices for this project. This comparison tests their engineering merits independently.

| Remove one piece | Smallest replacement that still works | What is lost | Evidence that would justify keeping it |
|---|---|---|---|
| [[redis]] | Indexed SQL sessions, expiry checks and cleanup | Native TTL and isolation of session traffic from booking SQL | Mixed-load tests show session refreshes materially raise reservation latency or saturate the shared pool |
| [[kafka]] | Worker claims committed SQL jobs | Built-in independent group positions and retained replay | A second team needs independent catch-up or a new projection must be rebuilt from history |
| Separate Email process | In-process worker on durable jobs | Independent rollout and resource isolation | Slow sends compete with settlement CPU or worker restarts interrupt checkout |
| [[reservation-unit-pool]] | Conditional counter update plus a reservation ledger for releases | Concrete unit ownership and concurrent claims on different rows | Same-event row waits dominate a measured counter baseline |
| Shared MySQL instance | Move the inventory writer and settlement records together before splitting servers | Easy cross-schema access and one operational stack | Measured noisy neighbors, a security boundary or distinct recovery objectives justify migration |

**What cannot simply be removed?** Dropping Kafka can be safe if a durable job replaces it. Dropping the durable handoff while keeping Kafka reintroduces the crash window between SQL commit and publish. Removing Redis can work if User and Ticket still agree on session validity. Replacing shared session state with independent maps silently changes that agreement.

## Service Boundaries And Repository Shape

### Four bounded services in one Go module

**Choice.** User, Event, Ticket, and Email are separate deployable services. They share crypto, Kafka, and HTTP middleware under `services/shared/pkg/`, run from one Go module, and are orchestrated locally by Docker Compose. See [[user-service]], [[event-service]], [[ticket-service]], [[email-service]], and [[sources/code-structure]].

**Why it was reasonable.** The domains have different consistency and availability needs. Identity owns credentials and PII; Event owns the public catalog; Ticket owns the purchase workflow; Email owns an eventually consistent side effect. The monorepo removes cross-repository coordination and makes shared build, test, and Compose workflows simple for a four-service project.

**What it sacrifices.** Service boundaries are organizational rather than fully independent: a shared Go module and shared packages can require coordinated upgrades. There is no API gateway, discovery layer, independently versioned service SDK, or separately owned deployment repository. The operational overhead of four processes also exceeds a modular monolith at this scale.

**Alternative.** A modular monolith would be easier to debug and transact across. Separate repositories and modules would better enforce independent ownership, but slow early iteration and introduce dependency-version management.

**When to change.** Split shared modules or repositories when different teams need independent release cadence, access control, or language/runtime choice. Until then, preserve boundaries through package ownership and public contracts rather than prematurely adding delivery overhead.

### Why Go for this workload?

HTTP handlers spend time waiting on MySQL, Redis and Stripe. Go lets them use blocking-looking calls with request contexts, while goroutines also run the [relay](../../services/ticket/cmd/main.go) and [email worker](../../services/email/cmd/main.go). Interfaces such as [the payment gateway](../../services/ticket/internal/payment/gateway.go) let the simulator substitute a fake. A common toolchain and standard HTTP testing simplify a four-service learning project.

The language does not enforce cross-process invariants. A goroutine per caller can create more work than MySQL can serve. The simulator sets a database connection cap. Ticket startup does not set an equivalent explicit cap. Size pools across replicas against the database budget, reserve room for callbacks and reject or queue excess traffic before it exhausts the service. Measure pool waits, cancellation, provider latency and CPU before blaming the runtime.

A JVM service with comparable transaction boundaries or an asynchronous Node service could implement the same protocol. Team expertise, available provider libraries and measured resource use are better selection criteria than assuming one language prevents races. The native Kafka dependency is a concrete cost of this Go client choice.

### Logical database per service on one MySQL instance

**Choice.** The system has `user_db`, `event_db`, `ticket_db`, and `email_db`, all in one MySQL 8 container. The schemas establish ownership while keeping local infrastructure small. See [[mysql]] and [database initialization](../../scripts/db/init.sql).

**Benefit.** Each service has a natural data boundary and an extraction path without running four database servers. The approach avoids the coupling of a single shared schema while staying approachable for local development.

**Cost.** This is not physical isolation. The services use the MySQL root account, share CPU, storage, availability, and backup/restore fate. A noisy workload or instance failure affects all services. The [current schema](../../scripts/db/init.sql) declares no foreign keys for the cross-service references. This is a design choice in this DDL.

**Alternative.** Separate instances and least-privilege database accounts provide fault and security isolation, but impose more provisioning, observability, backup, and migration work. A single shared schema is simpler initially but is harder to split later.

**Interview phrasing.** "The databases establish ownership early; the shared MySQL instance is an explicit MVP operational tradeoff, not true service isolation."

### Direct cross-service database reads

**Choice.** Ticket reads `event_db.events` and writes `event_db.reservation_units`; Email reads and decrypts `user_db.users.email_enc`. Compare the historical [data model](../../specs/001-event-ticket-booking/data-model.md) and [[ticket-service]].

**Benefit.** It avoids a synchronous Event or User Service network call on the critical purchase and delivery paths. It is low latency and easy to run while all schemas share one local MySQL instance.

**Cost.** It violates strict service data ownership. Ticket and Email become coupled to another service's schema, credentials, availability, encryption representation, and migration timing. It bypasses an API authorization boundary and makes independent database extraction harder. Ticket history also resolves event data per ticket, creating an N+1 lookup risk.

**Alternative.** Use Event/User APIs for fresh synchronous reads, or Kafka-fed local read models for asynchronous ownership. An inventory service or reservation projection could own availability independently.

**When to change.** Replace these reads before independently scaling or deploying services, before exposing a stronger security boundary, or when schema changes become coordination-heavy. This is the clearest documented `TODO(v2)`.

## Purchase Correctness And Concurrency

### Reservation-unit pool replaces Redlock and fencing

**Former choice.** The earlier implementation coordinated purchases with five Redis Redlock masters and per-event MySQL fencing counters. This duplicated concurrency state and still serialized booking activity around event-level inventory.

**Current choice.** `event_db.reservation_units` has one row per saleable unit. Ticket Service selects available rows with `FOR UPDATE SKIP LOCKED`, holds them during a timed checkout, and sells them with the ticket and outbox event after a verified Stripe webhook. Redis serves sessions and authentication rate limits. See [[reservation-unit-pool]].

**Benefit.** The database owns both availability and allocation; no external lock manager or fencing counter is needed for ticket correctness. Concurrent transactions can claim different rows.

**Cost.** The inventory table has one row per unit. `SKIP LOCKED` may report too few units while concurrent transactions hold rows, so a buyer can receive a conflict and retry. Availability reads aggregate the unit pool.

**Migration.** `make migrate-reservation-units` backfills existing capacity, preserving the legacy remaining count as available rows and setting other units to sold, then drops the obsolete fencing-counter table.

**Expiry and migration.** Existing volumes use `make migrate-stripe-checkout` after migration 004; fresh databases include the schema in `init.sql`. Expired holds are reclaimed on demand when inventory is short or when the owner checks status. There is no scheduled expiry worker.

### Why a correct counter can still be the wrong throughput choice

The simplest competing design is a single conditional statement inside the hold transaction.

```sql
UPDATE events SET remaining_count = remaining_count - ?
WHERE id = ? AND remaining_count >= ?;
```

Bind the same positive quantity twice. Only continue if one row changed. This avoids the read-then-write race where A and B both read one and both decide to sell. Hold creation must commit with the decrement, and expiry must restore it exactly once. A counter is compact and easy to read. Every writer for a popular event still needs the same row.

For intuition, if that row stays locked for an illustrative 5 ms, a strictly serialized path has a rough ceiling of 200 such critical sections/s for that event before other overheads. Adding application replicas cannot raise that ceiling. Unit rows allow disjoint claims, but all buyers still walk a common index and the last unit is inherently contested. Compare both designs at equal quantity mix, database size and concurrency. Measure successful holds, lock waits, deadlocks, rows examined and tail latency separately from sold-out responses.

**Why a Redis lease was insufficient by itself.** A takes a lease, pauses, and resumes after B acquires a new lease. Checking an owner token before deleting avoids deleting B’s lease. It does nothing to stop A writing stale inventory. A fencing token is a monotonically ordered value that the database must check to reject older writers. The older project used such machinery. The current SQL claim removes that coordination boundary entirely. See [[redis]] and [[mysql]].

### Row locks versus a per-event reclamation lock

**Current choice.** Reclamation selects a bounded batch of expired pending reservations using `FOR UPDATE SKIP LOCKED` inside the reservation transaction. The row locks prevent two transactions from reclaiming the same reservation, while allowing them to work on different expired reservations concurrently.

**Benefit.** Concurrent workers can reclaim distinct reservations without a separate lock manager. This avoids an explicit global queue, though broad scans may still lock more records than expected. See the index analysis in [[mysql]].

**Cost.** A transaction skips expired rows another transaction has locked. Under contention, it may reclaim too few units and return a conflict even though another transaction may soon release more inventory. The bounded batch can also mean that one attempt does not free enough units.

**Alternative.** A per-event mutex around reclamation would allow only one cleanup operation for an event at a time. This could reduce overlapping scans and temporary conflicts, but adds waiting and coordination, and it serializes cleanup for that event. A system-wide mutex would also block unrelated events and is broader than the invariant requires. MySQL named locks are session-scoped rather than transaction-scoped, so a pooled connection must explicitly release them; transaction-bound row locks avoid that lifecycle concern.

**When to change.** Keep row-level locking unless production measurements show reclamation contention or user-visible false conflicts. If that happens, evaluate a per-event lock around reclamation only; do not serialize all reservation traffic or all events without evidence that the wider scope is needed.

### Cross-schema booking transaction

**Choice.** On the current shared MySQL server, one transaction creates the hold and reserves units. A later transaction sells the held units in `event_db`, updates the reservation, inserts the ticket and writes `ticket.purchased` to the `ticket_db` outbox.

**Benefit.** A failure at any point before commit rolls back inventory, ticket, and event intent together. The transaction avoids the prior partial-booking and database-to-Kafka dual-write gaps.

**Cost.** Atomicity depends on these schemas remaining on the same transactional MySQL server and on Ticket Service having cross-schema write access. It couples service data ownership at the database boundary.

**Alternative.** If service databases move to separate servers, use a reservation state machine/saga with compensation or move inventory ownership into Ticket Service. This local cross-schema transaction cannot span independent MySQL instances.

### Stripe test-mode payment simulation

**Choice.** Authenticated checkout creates a timed reservation and Stripe PaymentIntent using test keys. The browser confirms through Stripe.js; a signed webhook creates the ticket and outbox event. Matching late successes trigger a refund request with a stable key.

**Benefit.** The full asynchronous client-to-provider-to-webhook path can be exercised locally without live charges. The SQL transaction boundary is clear: hold inventory before external payment, then settle ticket, sold units, and outbox together.

**Cost.** Test mode does not prove production payment operations. It still omits payment-method breadth, disputes, production secret management, reconciliation, and operational refund review. Lazy expiry leaves idle expired reservations pending until another request needs stock or the owner checks status.

**Production evolution.** Add a scheduled expiry sweeper for visibility, production key/secrets handling, payment reconciliation, and broader provider-event coverage. Keep the database state machine and provider idempotency keys authoritative.

### Choosing a hold duration and a recovery policy

The configurable ten-minute default reserves capacity for people who may abandon checkout. A shorter window recycles stock sooner but raises the chance that a buyer pays and then needs a refund. A longer window improves tolerance of slow clients and callbacks but can make the catalog look sold out while very few customers have paid.

Model **held units**, not just users. Suppose admitted holds arrive at 2/s, average 1.5 units and last 120 seconds at steady state with comparable durations across order sizes. That implies about 360 held units. If the mean doubles, demand for holds would exceed a 500-unit pool. Real inventory caps admissions and completed sales shrink the pool. For a burst, inspect the time series and abandonment distribution instead of projecting this steady-state approximation blindly.

The [payment code](../../services/ticket/internal/service/purchase_service.go) checks the deadline while processing success. A provider success at 09:59 with a 10:00 deadline can reach the server at 10:01 and trigger a refund. Accepting it retrospectively risks reselling a reallocated unit. Track callback delay, expired paid orders and unresolved refund age. A grace period is safe only if ownership is also preserved during it.

| Failure | What remains | Recovery obligation |
|---|---|---|
| Client loses 201 and retries POST | A new UUID can create another hold | Add a scoped request key and resume the first checkout. Provider idempotency alone cannot merge two UUIDs |
| Payment succeeds, settlement DB commit fails | Provider and local state diverge | Retry verified settlement against the locked reservation and reconcile provider records |
| Refund request fails after releasing inventory | Local availability is correct, money state unresolved | Persist refund work, retry with the same key and verify outcome |
| Same success arrives twice | Matching purchased reservation short-circuits the second | Assert one ticket and outbox row in a concurrent integration test |

## Asynchronous Messaging And Email Delivery

### Kafka over synchronous service calls for side effects

**Choice.** User publishes `user.created`; Ticket publishes `ticket.purchased`; Email consumes the purchase topic and sends confirmation outside the HTTP request. See [[service-decoupling]], [[kafka-producer]], and [[kafka-consumer]].

**Benefit.** A buyer receives a booking response without waiting for Email Service or an email provider. Kafka retains messages for later consumption and permits future consumers such as analytics, audit, or notifications without changing Ticket Service.

**Cost.** The system accepts eventual consistency: email may arrive later than the booking response. It must handle duplicates, poison messages, schema evolution, consumer lag, and broker operations. `user.created` has no consumer today, which is acceptable as an extension point but has no immediate user-facing value.

**Alternative.** Direct HTTP is easier to understand but ties purchase availability to Email Service health. A job queue is lighter operationally for one worker but offers less general event-stream capability.

**Interview phrasing.** "Kafka was selected for non-blocking domain side effects, not because four services inherently require a streaming platform."

### Transactional outbox delivery to Kafka

**Current implementation.** After a verified payment webhook, one MySQL transaction updates `event_db.reservation_units` (reserved to sold) and `ticket_db.reservations` (pending payment to purchased), and inserts into `ticket_db.tickets` and `ticket_db.outbox_events`. A background relay leases the row and increments attempts, publishes, then records the publication timestamp or schedules a retry. The Email Service records delivery state in `email_db.email_status`.

**Benefit.** A committed booking always has a durable event intent. Kafka outages leave retryable backlog instead of silently losing the event.

**Risk.** The relay retries and can publish more than once. If the relay crashes after Kafka accepts a message but before MySQL marks it published, it can publish the same stable event ID again. Consumers need durable idempotency. The relay also requires monitoring for backlog age and retry counts.

**Next design.** Add operational metrics/alerts for pending row count, oldest age, and attempts; enforce durable consumer deduplication by event ID. CDC is an alternative when the event volume or relay operational needs justify it.

### When Kafka helps and when it is excess infrastructure

A conventional work queue can route one task to one available worker. The current email requirement also fits a MySQL jobs table. Kafka’s particular benefit is a retained, partitioned log. If fraud scoring and analytics later join, they can each use a different group and advance independently without Ticket creating three tasks. Replay only reaches retained history. An old event must still decode and its effects must be safe to repeat.

[Topic setup](../../scripts/kafka/init-topics.sh) creates one partition and one replica per topic. Ten readers in the same email group still yield one active partition owner. Adding partitions improves potential parallelism but narrows ordering to each partition, requires a key strategy and can expose duplicate work. Adding replicas addresses broker failure, a separate problem. With one broker, `acks=all` has no redundant copy. The local system demonstrates the mechanics. It supplies no high-availability evidence.

### Where delivery can duplicate or disappear

| Boundary | Specific failure | Appropriate mitigation |
|---|---|---|
| Registration → Kafka | [User](../../services/user/internal/service/auth_service.go) inserts then calls a blocking publisher. An error is logged and no outbox row exists | Add durable publication if registration becomes a required downstream input |
| Outbox → Kafka | Acknowledgement succeeds, then relay dies before marking publication | Preserve the event ID across retries and deduplicate at the consumer |
| Kafka → handler | [Consumer](../../services/shared/pkg/kafka/consumer.go) continues after a failed offset 41. Success at 42 can commit 43 | Stop advancing past unresolved work or persist a retry or quarantine record first |
| Handler → SQL | Two checks can both see no previous reference. An index is not a uniqueness constraint | Unique claim per booking and notification type plus recovery of unfinished jobs |
| SQL → provider | Send accepted, then status update fails | Provider idempotency or reconciliation. A unique job alone cannot protect a remote effect |

**Decision.** The useful invariant is that every paid ticket has a durable notification intent. Whether it reached a recipient needs additional evidence. Compare the specific failure points in [[kafka-producer]] and [[kafka-consumer]]. The relay’s timestamp-derived event ID is stable once stored. It is distinct from the business booking reference and the request correlation ID.

### Durable email status and retry policy

**Choice.** Email writes delivery status to `email_db`, sends through an `EmailProvider` interface, and has a scheduled retry loop using 1m, 5m, 15m, 1h, and 4h delays. The default provider writes to the application log. See [[email-retry-strategy]] and [[email-service]].

**Benefit.** Email-provider failures do not block booking. Delivery state survives restarts, and the provider interface separates business logic from SMTP, SendGrid, or another future vendor.

**Current gap.** The repository updates `last_attempt_at` but drops the new `retry_count`. As a result, the advertised five-attempt transition to `dead` is not enforced and failed rows can retry indefinitely. The planned 24-hour maximum age is also absent. `recipient_hash` currently stores and reuses plaintext email, not a hash, and the log provider prints recipient details and message content.

**Next design.** Persist attempt count, next-attempt timestamp, last error, and terminal state atomically. Encrypt or avoid retaining recipient PII, use provider idempotency keys, move retries/DLQ to explicit workflows, and alert on age, dead-letter count, and consumer lag.

## Security And Privacy

### Application-level PII encryption

**Choice.** User name and email are encrypted before being written to MySQL using AES-256-GCM. The system stores a SHA-256 digest of the supplied email without normalization to enforce uniqueness and look up users without decrypting every row. Passwords use bcrypt cost 12. See [[pii-encryption]] and `services/shared/pkg/crypto/crypto.go`.

**Benefit.** AES-GCM provides confidentiality and integrity at the column level, works without MySQL Enterprise TDE, and keeps the application portable across database providers. Encryption outside MySQL reduces the impact of a database-only compromise. A deterministic lookup value preserves registration/login efficiency.

**Cost.** Application encryption protects stored values, not data while it is being processed. One environment key is used directly in the current code: per-user key derivation and key versioning documented in earlier research are not implemented. An unsalted SHA-256 email hash is deterministic and susceptible to dictionary enumeration for common addresses. Encryption also complicates operational debugging, search, data export, and key rotation.

**Alternative.** MySQL TDE encrypts storage files but is coarser-grained and often edition-dependent. KMS/Vault envelope encryption offers stronger key custody and rotation but adds cloud or platform dependency. A keyed HMAC is more appropriate than raw SHA-256 for a lookup value that must resist offline guessing.

**Next design.** Store key IDs with ciphertext, use KMS/Vault envelope encryption and rotation, migrate lookups to HMAC with a separately managed key, and define re-encryption and key-loss recovery procedures.

### Opaque Redis sessions instead of JWTs

**Choice.** Login returns a random opaque token. Redis stores the decimal user ID for 24 hours and middleware refreshes the TTL on authenticated use. Logout deletes the key. See [[session-management]].

**Benefit.** Revocation is immediate and simple: delete the Redis key. Every service instance can validate sessions without sticky routing. The opaque token carries no profile claims. It is still a sensitive bearer credential, so protect it in transit and exclude it from logs.

**Cost.** Redis becomes a dependency on every authenticated request; an outage impacts protected endpoints. Rolling expiry can create effectively indefinite active sessions. The middleware ignores refresh failures. Account anonymization does not currently invalidate active sessions, and there is no session index for revoking all devices after deletion or password change.

**Alternative.** Short-lived JWT access tokens reduce validation reads but still need a refresh-token/revocation design for immediate logout. Database sessions provide durability but add relational read load.

**Next design.** Add a per-user session index, fixed absolute expiry, revocation on account deletion and credential change, Redis availability monitoring, and explicit fail-open/fail-closed policy.

### Redis versus keeping everything in memory

Redis itself works in memory. The distinction is **whose memory**. A Go map inside User cannot validate a request in Ticket. Sticky routing to a User replica cannot help a different service. A mutex cannot synchronize processes. A central User validation API could own that map but would now be called on every protected request, and multiple User instances would need coordination.

The [middleware](../../services/shared/pkg/middleware/auth.go) pays for two sequential Redis commands on success, `GET` and `EXPIRE`. Compare that path with one SQL read plus conditional expiry refresh and with local JWT verification. Measure p99 protected-route latency, write load, timeouts and the required revocation delay. If the product tolerates short stale access, signed access tokens become attractive. If account deletion must immediately prevent new purchases, an account check or session version invalidation matters more than saving a network call.

A successful logout removes one token. An in-flight authorization can finish. Account redaction currently removes no token. The user service can fail open on rate limiting while the session middleware denies access on a Redis error. A signed Stripe webhook bypasses this middleware, so an already paid order can still settle during a Redis outage on a running instance.

### Rate limiting and developer security posture

**Choice.** Registration and login use a Redis sorted-set sliding window. Docker Compose exposes the application, database, Redis and broker ports and uses plaintext local transports and root MySQL credentials. See `services/shared/pkg/middleware/ratelimit.go` and [Docker Compose](../../docker-compose.yml).

**Benefit.** The rate limiter is a small shared protection mechanism, while the open Compose topology makes debugging and onboarding fast.

**Current gap.** The limiter keys on `RemoteAddr`, which includes the client source port, so reconnecting can bypass a per-IP limit. Its remove/count/add sequence is not atomic under concurrency, and Redis errors fail open. Compose has no TLS/mTLS, Redis authentication, Kafka ACLs, network segmentation, least-privilege database users, or secret manager. This is acceptable only as a local developer environment.

**Next design.** Trust forwarded client identity only behind a configured proxy, use an atomic Lua or gateway limiter, combine IP and account/email controls, and move production credentials/transports into managed secret, network, and identity controls.

### Deletion and privacy retention

**Choice.** Account deletion anonymizes encrypted user fields rather than deleting ticket history.

**Benefit.** It preserves booking/audit records while removing the direct user profile content, a pragmatic first step toward retention requirements.

**Cost.** Ticket records retain `user_id`; active sessions survive anonymization; no formal retention, subject-access, deletion-verification, or legal-hold workflow is implemented. It should not be described as complete PDPA compliance.

**Next design.** Define data inventory and retention schedules, revoke sessions, decide whether pseudonymous IDs qualify for each legal purpose, record erasure evidence, and obtain legal/privacy review.

## API, Data, And Product Scope

### Minimal public API and no gateway

**Choice.** Each HTTP service exposes its own port with `net/http` and `gorilla/mux`; Ticket serves a local checkout page. There is no general storefront, BFF, gateway, service discovery, or service mesh. Event browsing supports pagination but not search or filters.

**Benefit.** The HTTP surface is small, direct, and easy to test. Pagination validates catalog behavior without inventing unproven search requirements. Avoiding a gateway removes another availability and configuration layer.

**Cost.** Clients must know multiple service endpoints. Cross-cutting concerns are duplicated in service wiring. There is no centralized authentication edge, request shaping, API version lifecycle, or public traffic policy. Pagination alone will not meet discovery needs once catalog volume or product requirements grow.

**Next design.** Add a gateway/BFF only when clients, public exposure, or cross-cutting policies justify it. Add search/filtering from product evidence, likely backed by indexes or a search read model rather than arbitrary database queries.

### Seeded catalog and no administration workflow

**Choice.** Events are loaded with seed data; there is no admin event CRUD interface.

**Benefit.** It keeps the project focused on read catalog behavior and inventory correctness. Administration is a separate authorization, audit, and product domain.

**Cost.** The product cannot be operated by a real event organizer. There are no roles, audit logs, event publishing lifecycle, inventory adjustments, or content moderation controls.

**Next design.** Introduce an administrative bounded context with RBAC, auditability, validation, and a clear policy for changing inventory after tickets exist.

### Single region

**Choice.** The local topology models a single region with one Redis instance and one Kafka broker.

**Benefit.** The concurrency model is understandable: protected requests share session validation and all inventory writers reach one MySQL instance. It avoids cross-region replication and clock/failover complexity while validating the core flow.

**Cost.** A regional outage is a total outage. Cross-region locks, replicated inventory, Kafka replication, session locality, latency, and split-brain concerns are unresolved.

**Next design.** Start with managed multi-AZ data services in one region. Expand to multi-region only for a quantified availability/latency requirement, and make one region or partition authoritative for a given event's inventory.

## Operations, Deployment, And Delivery

### Docker Compose over Kubernetes

**Choice.** Docker Compose runs MySQL, Redis, ZooKeeper, Kafka, topic initialization, and four services. The Dockerfile is a reusable, CGO-enabled Debian build for all services. See [[sources/config-files]].

**Benefit.** One command starts the full topology and health dependencies. A single parameterized Dockerfile reduces duplicated build logic. Debian avoids Alpine `musl` compatibility issues with the native `confluent-kafka-go` dependency.

**Cost.** Compose is a local orchestration tool, not a production scheduler. The Kafka configuration is single-broker with replication factor one and uses ZooKeeper-era setup. The service health endpoints do not verify readiness of dependencies. Automated failover, restore testing and autoscaling are outside this setup. Debian images are generally larger than Alpine.

**Alternative.** Kubernetes, ECS, Nomad, or a managed container platform add scheduling, rollout, and scaling capabilities but impose operational and local-development cost. Managed Kafka/MySQL/Redis shift reliability work to a provider.

**Interview phrasing.** "Compose optimizes developer experience. Production readiness means managed dependencies, immutable artifacts, resource policies, real readiness, backup/restore, and deployment automation, not simply converting Compose YAML to Kubernetes YAML."

### CI builds and tests, but does not deploy

**Choice.** GitHub Actions builds/vets Go, runs test jobs, builds four images in parallel, and pushes images to GHCR on `main`. See [[ci-cd-pipeline]].

**Benefit.** Every change has repeatable build/test evidence. Per-service image builds are parallelized, and commit SHA tags give a more traceable artifact than `latest` alone.

**Cost.** The Docker job has no dependency on test success. A main image can publish during a failing run. The pipeline has no deployment, environment promotion, smoke test against a deployed stack, coverage gate, schema migration gate, image/dependency scan, SBOM, signature, or vulnerability check. `latest` remains mutable. CI confidence is bounded by the mock-heavy test design below.

**Next design.** Produce immutable signed images and SBOMs, add dependency/image scanning and coverage reporting, deploy a staging environment pinned to an image digest, run smoke/contract tests, and promote with rollback criteria.

### Observability is logging-first

**Choice.** [Shared middleware](../../services/shared/pkg/middleware/logging.go) logs request method, path, status, duration and a correlation ID. Dedicated metrics, a tracing backend, dashboards, and alerts are deferred.

**Benefit.** Correlation IDs give a useful manual trail across HTTP and event-related logs with minimal infrastructure.

**Cost.** Logs alone do not answer whether inventory contention, Kafka lag, email failure, Redis availability, or latency SLOs are degrading. Debugging a distributed failure remains expensive, especially when asynchronous event propagation is involved. PII must be carefully excluded from every log path; the current log email provider violates that boundary.

**Next design.** Add RED metrics per API, business metrics such as successful reservations and sold-out/lock-conflict rates, Kafka consumer lag, email age/dead-letter count, distributed traces with propagated correlation IDs, dashboards, and SLO-driven alerts.

## Testing Strategy And Its Limits

### Fast, deterministic tests over real infrastructure

**Choice.** The suite uses Go's test tooling, `httptest`, mocks/stubs, and `miniredis`. Most tests avoid live dependencies for rapid feedback. See [[testing-strategy]].

**Benefit.** Developers can run a fast suite locally and in CI without environment flakiness. Unit tests cover crypto, validation, authentication, pagination and handlers. A manual burst exercises the real allocation path.

**Cost.** Most "integration" tests use mocked repositories or embedded Redis rather than the actual MySQL schema and Kafka broker. The E2E test builds an in-process router with stubs and covers registration/login/browse, not a real four-service purchase-to-email flow. Some untagged purchase tests skip when they cannot open or ping MySQL. This does not validate Kafka producer acknowledgements, consumer loop commit behavior, schema drift, cross-database partial failures, hold expiry races, Redis outage behavior, or actual email retry persistence.

**Alternative.** Testcontainers or a Compose CI job provide higher fidelity but are slower, more expensive, and more failure-prone. Contract tests improve service/API compatibility without requiring the complete stack.

**Next design.** Keep the fast suite, then add a small mandatory infrastructure lane for the riskiest invariants: real MySQL migrations, Redis logout and session expiry, Kafka produce-consume and duplicate delivery, transactional outbox recovery, and a cross-service reservation/email smoke test. Run `go test -race` for concurrent paths.

**Accurate claim.** Avoid saying every integration test is infrastructure-backed or that the E2E suite covers purchase/email. Count test functions from the repository at the time of a presentation rather than relying on stale documentation.

## Deferred Product And Platform Scope

| Area | v1 decision | Why it was deferred | What it would require |
|---|---|---|---|
| Payment | Stripe test-mode checkout simulation with timed holds, webhook settlement, and late-payment refunds | Validates the asynchronous lifecycle without live charges | Production credentials/operations, reconciliation, disputes, and broader payment-method coverage |
| MFA and social login | Email/password only | Orthogonal to purchase correctness | Identity-provider integration, recovery flows, risk controls |
| Search/filtering | Pagination only | No evidence yet for search relevance needs | Query/index design or search read model, product relevance rules |
| Admin event management | Seed data only | Separate operator domain | RBAC, audits, lifecycle, inventory-change policy |
| Multi-region | Single region | Distributed inventory coordination is complex | Authoritative partitioning, replication/failover strategy, regional SLOs |
| Kubernetes | Compose only | No deployment-scale requirement in v1 | Platform operations, secrets, policies, rollout/observability practices |
| Gateway/gRPC | Direct public service endpoints and database reads | Avoids adding network layers before need | Versioned service contracts, auth/policy edge, service discovery or mesh |
| Real email provider | Logging provider | Allows deterministic local verification | Credentials, provider idempotency, deliverability, bounce handling |
| Full monitoring | Logs and correlation IDs | Reduces MVP infrastructure | Metrics, tracing, dashboards, alerts, on-call/runbooks |

## What would I fix first?

1. **Before handling real users**, eliminate plaintext recipient storage and logging, enforce account revocation and restrict data access. A profile encryption claim is only as strong as the next copy of the address.
2. **Before accepting live money**, handle duplicate requests, persist reconciliation and refund obligations, and test the payment and expiry race. A lost confirmation is inconvenient. A paid buyer with neither ticket nor refund needs an explicit recovery owner.
3. **Before promising delivery**, close the offset gap, atomically claim recoverable jobs, persist retries and verify provider outcomes. Reconcile paid bookings to jobs even when lag is low.
4. **Before adding scale infrastructure**, establish a baseline under representative contention and failure. The [[testing-strategy]] burst produced 500 holds alongside 9,500 conflicts and p95 above nine seconds. It gives an allocation observation and a reason to investigate waiting, without establishing production capacity.

## Cross-references

- [[overview]] - system topology and critical purchase flow
- [[constitution]] - non-negotiable security, concurrency, decoupling, and TDD principles
- [[reservation-unit-pool]] - current inventory coordination design
- [[pii-encryption]] - encrypted PII storage
- [[session-management]] - opaque session behavior
- [[service-decoupling]] - event-driven side effects
- [[kafka-producer]] and [[kafka-consumer]] - producer and consumer implementation walkthroughs
- [[email-retry-strategy]] - email delivery state and retries
- [[testing-strategy]] - test pyramid and test-environment constraints
- [[ci-cd-pipeline]] - CI and image publication
- [[sources/specs]] and [[sources/config-files]] - raw decision and infrastructure sources
