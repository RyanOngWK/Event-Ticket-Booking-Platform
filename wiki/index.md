# Event ticket platform study guide

**Start with [the mock interview](concepts/interview-tradeoffs.md)** if you have an interview soon. Answer the Redis, Kafka and MySQL questions aloud before reading the follow-ups. Use [the architecture decisions](concepts/trade-offs.md) to check what each choice costs and when a simpler design wins.

Open the [system diagram](overview.md), [Redis](entities/redis.md), [Kafka](entities/kafka.md), [MySQL](entities/mysql.md) or [Ticket Service](entities/ticket-service.md) directly. The double brackets below link pages in Obsidian.

## Study routes

| Time | Read in order | Explain without notes |
|---|---|---|
| 5 minutes | [[overview]] → [[ticket-service]] | What is true at 201, after the webhook and after publication? |
| 10 minutes | [[redis]] → [[session-management]] → [[user-service]] | Why does a local map fail across processes? What can still happen after logout? |
| 15 minutes | [[mysql]] → [[reservation-unit-pool]] → [[event-service]] | How can a safe 409 occur with stock left? Why release locks before payment? |
| 15 minutes | [[kafka]] → [[kafka-producer]] → [[kafka-consumer]] → [[email-retry-strategy]] | Where can a purchase notification disappear or repeat? |
| 10 minutes | [[testing-strategy]] → [[ci-cd-pipeline]] → [[trade-offs]] | What evidence would justify changing the design? |

## Entities

| Component | What to learn |
|---|---|
| [[redis]] | Shared memory across processes, TTL, sorted sets, SQL and JWT alternatives |
| [[kafka]] | Topics, partitions, replication, groups, replay and the case for a simpler queue |
| [[mysql]] | Transaction boundaries, indexes, constraints and why one shared server matters |
| [[user-service]] | Registration races, authentication, redaction and active sessions |
| [[event-service]] | Public reads, pagination and why counts can mislead buyers |
| [[ticket-service]] | Timed holds, Stripe test checkout, settlement, refunds and outbox writes |
| [[email-service]] | Delivery worker, logging provider, duplicate sends and data exposure |

## Concepts

| Page | What to learn |
|---|---|
| [[interview-tradeoffs]] | Spoken answers, interviewer follow-ups and incident exercises |
| [[trade-offs]] | Architecture alternatives, costs, failure recovery and change criteria |
| [[reservation-unit-pool]] | Two buyers racing, skipped rows and lazy expiry |
| [[session-management]] | Token lifecycle, rolling expiration and rate-limit races |
| [[pii-encryption]] | Encryption, email lookup, password hashing and plaintext copies |
| [[service-decoupling]] | Durable handoff, failure isolation and backlog recovery |
| [[kafka-producer]] | Registration versus outbox publication, delivery reports and leases |
| [[kafka-consumer]] | Offsets, replay and a worked example of skipped work |
| [[email-retry-strategy]] | Intended schedule, SQL persistence gap and a recovery design |
| [[testing-strategy]] | Evidence limits of mocks and the historical 10,000-request burst |
| [[ci-cd-pipeline]] | Parallel jobs, image publication and missing release gates |
| [[constitution]] | Which decisions are mandated and where implementation falls short |

## Sources and maintenance

| Page | Purpose |
|---|---|
| [[overview]] | Trace a purchase across all four services |
| [[sources/code-structure]] | Follow the active Go call paths and find the tests |
| [[sources/config-files]] | Check runtime dependencies, schema migrations and CI |
| [[sources/specs]] | Compare original intent with current implementation |
| [[log]] | Historical decisions and recorded results. Earlier entries may describe retired designs |
| [[SCHEMA]] | Page conventions and review workflow |
