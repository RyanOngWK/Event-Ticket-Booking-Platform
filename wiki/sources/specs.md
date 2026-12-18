---
title: "Source Map: Specs"
category: "source-map"
tags: [sources, spec, requirements, research]
source_count: 6
updated: 2026-12-18
---

# Source Map: Specification Documents

## Overview

The original specification explains requirements and initial design choices. The [current constitution](../../.specify/memory/constitution.md) establishes project rules. Check [[sources/code-structure]] and [[sources/config-files]] for actual implementation, then [[testing-strategy]] for measured evidence.

## Files

| File | Description | Maps to Wiki Pages |
|------|-------------|-------------------|
| [spec.md](../../specs/001-event-ticket-booking/spec.md) | Functional requirements, success criteria, user stories and edge cases | [[overview]], all entity pages, [[constitution]] |
| [plan.md](../../specs/001-event-ticket-booking/plan.md) | Tech stack decisions, service decomposition, file layout | [[overview]], all entity pages |
| [tasks.md](../../specs/001-event-ticket-booking/tasks.md) | Task breakdown with file paths and dependencies | [[sources/code-structure]] |
| [research.md](../../specs/001-event-ticket-booking/research.md) | Historical technical decisions; concurrency choice superseded by reservation-unit pool | [[pii-encryption]], [[reservation-unit-pool]], [[service-decoupling]], [[session-management]], [[email-retry-strategy]], [[mysql]], [[kafka]] |
| [data-model.md](../../specs/001-event-ticket-booking/data-model.md) | Historical entity schemas, indexes, constraints, fencing counters, and state transitions | [[user-service]], [[event-service]], [[ticket-service]], [[email-service]], [[mysql]], [[reservation-unit-pool]] |
| [contracts/](../../specs/001-event-ticket-booking/contracts/) | REST API specs and Kafka topic schemas | All entity pages (API tables), [[kafka]] |
| [quickstart.md](../../specs/001-event-ticket-booking/quickstart.md) | Historical validation scenarios to compare with current routes | [[testing-strategy]] e2e test |
| [checklists/](../../specs/001-event-ticket-booking/checklists/) | Spec quality validation checklist | [[testing-strategy]] |

## Where the original design and implementation diverge

| Design source | Check against | Answer supported today |
|---|---|---|
| [Ticket contract](../../specs/001-event-ticket-booking/contracts/ticket-service.md) | [Handler](../../services/ticket/internal/handler/handler.go) | The purchase alias starts checkout. A hold and a paid ticket have distinct states |
| [Data model](../../specs/001-event-ticket-booking/data-model.md) | [Current DDL](../../scripts/db/init.sql) | Unit rows own availability. Fencing and counter designs are historical |
| [Kafka contract](../../specs/001-event-ticket-booking/contracts/kafka-topics.md) | [Ticket builder](../../services/ticket/internal/publisher/publisher.go) and [User publisher](../../services/user/internal/publisher/publisher.go) | IDs are timestamp-derived. Ticket payload omits `purchased_at` and User payload omits `created_at` from the examples |
| Same consumer contract | [Handler](../../services/email/internal/consumer/consumer.go), [loop](../../services/shared/pkg/kafka/consumer.go) and [repository](../../services/email/internal/repository/email_repo_mysql.go) | Checks booking reference, can commit past errors, persists attempt time but drops count |
| [Research](../../specs/001-event-ticket-booking/research.md) | [Crypto](../../services/shared/pkg/crypto/crypto.go) and [auth](../../services/user/internal/service/auth_service.go) | The configured key is used directly. Redis stores a user ID string |

A useful spec-driven review asks what assertion would fail if a requirement drifted. For example, deserialize an actual emitted envelope into the expected contract and fail on missing required fields. A written example alone cannot enforce compatibility.

## Ingest History

- **2026-12-18** Compared historical contracts with [[ticket-service]], [[kafka-producer]], [[kafka-consumer]], [[pii-encryption]] and [[interview-tradeoffs]].

- **2025-07-16**: Full bootstrap — all spec files ingested to create initial wiki pages. See the initial bootstrap in [[log]].
