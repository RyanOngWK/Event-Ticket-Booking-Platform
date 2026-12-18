---
title: "Source Map: Config Files"
category: "source-map"
tags: [sources, config, devops, build]
source_count: 7
updated: 2026-12-18
---

# Source Map: Configuration & Infrastructure Files

## Overview

Read Compose for topology, SQL for constraints, the Makefile for local commands and the workflow for publication. These describe a local environment and image pipeline. None establishes the state of a production deployment.

## Files

| File | Description | Maps to Wiki Pages |
|------|-------------|-------------------|
| [docker-compose.yml](../../docker-compose.yml) | 4 application services + MySQL + one session and rate-limit Redis + Kafka + Zookeeper with health checks; `image:` field references GHCR | [[overview]], all entity pages, [[kafka]], [[redis]], [[mysql]], [[ci-cd-pipeline]] |
| [docker/Dockerfile](../../docker/Dockerfile) | Multi-stage Go build (glibc-based for confluent-kafka-go), parameterized by `SERVICE_NAME` arg | [[kafka]], [[trade-offs]], [[ci-cd-pipeline]] |
| [.github/workflows/ci.yml](../../.github/workflows/ci.yml) | CI pipeline: go build/vet, unit/integration/e2e tests, Docker build+push to GHCR | [[ci-cd-pipeline]], [[testing-strategy]] |
| [.env.example](../../.env.example) | Environment variable template (encryption key, DB passwords, ports, session Redis, Stripe test keys, reservation TTL) | [[pii-encryption]], [[mysql]], [[redis]], [[ticket-service]] |
| [Makefile](../../Makefile) | up/down/build/test/seed, 10,000-client reservation simulation, and schema migration targets | [[testing-strategy]], [[ticket-service]], [[mysql]] |
| [scripts/db/init.sql](../../scripts/db/init.sql) | 4 MySQL databases, tables, indexes, constraints, reservation-unit pool, timed reservations, ticket outbox | [[mysql]], [[reservation-unit-pool]], [[ticket-service]] |
| [scripts/db/migrations/002_event_fencing_tokens.sql](../../scripts/db/migrations/002_event_fencing_tokens.sql) | Historical migration for the retired fencing-counter design | [[ticket-service]], [[mysql]] |
| [scripts/db/migrations/003_ticket_outbox.sql](../../scripts/db/migrations/003_ticket_outbox.sql) | Idempotent outbox schema migration for existing MySQL volumes | [[ticket-service]], [[mysql]], [[service-decoupling]] |
| [scripts/kafka/init-topics.sh](../../scripts/kafka/init-topics.sh) | One partition and one replica each for `user.created` and `ticket.purchased` | [[kafka]] |
| [scripts/seed/seed_events.go](../../scripts/seed/seed_events.go) | 6 sample events and their available/sold reservation units | [[event-service]], [[reservation-unit-pool]] |
| [scripts/db/migrations/004_reservation_units.sql](../../scripts/db/migrations/004_reservation_units.sql) | Backfills one unit row per existing event capacity and removes fencing counters | [[ticket-service]], [[mysql]], [[reservation-unit-pool]] |
| [scripts/db/migrations/005_stripe_checkout.sql](../../scripts/db/migrations/005_stripe_checkout.sql) | Adds event prices, reserved unit state, and timed checkout reservation table for existing volumes | [[ticket-service]], [[mysql]], [[reservation-unit-pool]] |
| [services/ticket/internal/payment/](../../services/ticket/internal/payment/) | Stripe test-mode PaymentIntent creation/cancel/refund and signed webhook verification | [[ticket-service]], [[reservation-unit-pool]] |
| [services/ticket/internal/handler/checkout.html](../../services/ticket/internal/handler/checkout.html) | Local browser checkout using Stripe.js Payment Element and reservation polling | [[ticket-service]] |
| [.specify/memory/constitution.md](../../.specify/memory/constitution.md) | Governing principles v1.1.0 | [[constitution]], [[reservation-unit-pool]] |
| [.specify/templates/](../../.specify/templates/) | Spec/plan/task templates | [[constitution]] |
| Hello Interview, *Design a Flash Sale System* (historical local PDF outside this repository) | Source design for per-unit inventory pools, row-lock claims, expiry, and admission control | [[reservation-unit-pool]], [[ticket-service]] |

## How configuration changes the answer

- **Fresh versus existing volumes.** The MySQL init script supplies the current tables for a fresh volume. On older volumes inspect the schema before applying migrations. 003 creates the outbox, 004 backfills the unit pool and drops the retired counter table, 005 adds timed checkout. Its `ADD COLUMN` statements are one-time changes. A rebuild alone does not upgrade existing tables. The Makefile’s `down` and `clean` targets remove volumes.
- **Host versus container.** Services use `redis:6379` while the simulator defaults to `127.0.0.1:6380`. Kafka advertises `kafka:9092`. A host client must be able to resolve the advertised broker address. A published port alone does not establish that.
- **Local uptime.** Only MySQL has a named data volume. User, Ticket and Email wait for topic initialization. Event depends on MySQL. Compare startup dependencies with runtime behavior in [[service-decoupling]].
- **Scope.** The historical design discusses a waiting room. No admission controller is wired here. Compare [[interview-tradeoffs]] with [[sources/code-structure]] before describing it as a feature.

## Ingest History

- **2026-12-18** Checked database upgrades, Redis ports, Kafka topology and publication gates for [[trade-offs]], [[kafka]] and [[ci-cd-pipeline]].

- **2025-07-17**: Ingest `.github/workflows/ci.yml` — documented CI pipeline with Docker build+push. Created [[ci-cd-pipeline]]. Updated index, log, trade-offs.
- **2025-07-16**: Full bootstrap — all config files ingested to create initial wiki pages. See the initial bootstrap in [[log]].
