---
title: "Source Map: Code Structure"
category: "source-map"
tags: [sources, code, go, services, structure]
source_count: 6
updated: 2026-12-18
---

# Source Map: Code Structure

## Overview

Four Go binaries share [one module](../../go.mod), some libraries and one database server. To understand actual behavior, start from each router or goroutine and follow the call into SQL. Package names alone can be misleading. For example, the direct ticket publisher exists but the active path uses the outbox.

## Directory Layout

```mermaid
flowchart LR
    subgraph services["services/"]
        direction TB
        subgraph shared["shared/pkg/"]
            sh_crypto["crypto/<br/>AES-256-GCM · SHA-256"]
            sh_kafka["kafka/<br/>producer · consumer"]
            sh_mw["middleware/<br/>auth · rate-limit · logging"]
        end
        svc_user["user/<br/>identity · auth"]
        svc_event["event/<br/>public catalog"]
        svc_ticket["ticket/<br/>reservations · Stripe test checkout · settlement · outbox"]
        svc_email["email/<br/>Kafka consumer"]
        svc_e2e["e2e/<br/>in-process smoke test"]
    end
    subgraph scripts["scripts/"]
        direction TB
        sc_db["db/init.sql + migrations"]
        sc_kafka["kafka/init-topics.sh"]
        sc_seed["seed/seed_events.go"]
    end
```

## Service Details

| Directory | Wiki Page | Key Files |
|-----------|-----------|-----------|
| [services/user/](../../services/user/) | [[user-service]] | handler, service, repository, models |
| [services/event/](../../services/event/) | [[event-service]] | handler, service, repository, models |
| [services/ticket/](../../services/ticket/) | [[ticket-service]] | checkout page, reservation and settlement service, Stripe gateway, ticket repository, outbox relay, and local reservation load simulator |
| [services/email/](../../services/email/) | [[email-service]] | consumer handler, email provider interface, status repository |
| [services/shared/pkg/crypto/](../../services/shared/pkg/crypto/) | [[pii-encryption]] | encrypt, decrypt, hash functions |
| [services/shared/pkg/kafka/](../../services/shared/pkg/kafka/) | [[kafka]], [[service-decoupling]], [[kafka-producer]], [[kafka-consumer]] | producer, consumer, event envelope types |
| [services/shared/pkg/middleware/](../../services/shared/pkg/middleware/) | [[session-management]] | auth middleware (Redis lookup), rate limiter, request logging |

## Files to read in execution order

| Question | Follow these files | Look for |
|---|---|---|
| How can Ticket trust a login? | [User routes](../../services/user/cmd/main.go) → [AuthService](../../services/user/internal/service/auth_service.go) → [auth middleware](../../services/shared/pkg/middleware/auth.go) → [Ticket routes](../../services/ticket/cmd/main.go) | Same key prefix and decimal ID, protected subrouter, public webhook. See [[redis]] |
| Is remaining stock authoritative? | [Catalog SQL](../../services/event/internal/repository/event_repo_mysql.go) → [list mapping](../../services/event/internal/service/event_service.go) → [unit claims](../../services/ticket/internal/service/purchase_service.go) | Count versus locking read, plus price mapping. See [[reservation-unit-pool]] |
| What commits together? | [Handlers](../../services/ticket/internal/handler/handler.go) → [PurchaseService](../../services/ticket/internal/service/purchase_service.go) → [ticket insert](../../services/ticket/internal/repository/ticket_repo_mysql.go) | Find both commits and the use of `*sql.Tx`. Compare [Stripe calls](../../services/ticket/internal/payment/stripe.go) with SQL boundaries in [[mysql]] |
| What does Kafka acknowledge? | [Envelope builder](../../services/ticket/internal/publisher/publisher.go) → [relay](../../services/ticket/internal/outbox/relay.go) → [producer](../../services/shared/pkg/kafka/producer.go) | A stable envelope and a delivery report. Compare [User publication](../../services/user/internal/publisher/publisher.go) |
| Can an email disappear or repeat? | [Shared loop](../../services/shared/pkg/kafka/consumer.go) → [handler](../../services/email/internal/consumer/consumer.go) → [retry worker](../../services/email/internal/sender/retry.go) → [SQL](../../services/email/internal/repository/email_repo_mysql.go) | Follow both nil and error returns, then read the actual UPDATE. See [[email-retry-strategy]] |

## Test files

| Scope | Examples | Boundary |
|---|---|---|
| User | [Auth tests](../../services/user/internal/service/auth_service_test.go), [router tests](../../services/user/tests/integration/handler_test.go) | Local logic and middleware |
| Event | [Service tests](../../services/event/internal/service/event_service_test.go), [router tests](../../services/event/tests/integration/handler_test.go) | Separate mapping from real query execution |
| Ticket | [Service tests](../../services/ticket/internal/service/purchase_service_test.go), [tagged tests](../../services/ticket/tests/integration/integration_test.go), [burst](../../services/ticket/cmd/loadsim/main.go) | Check skipped tests before citing coverage |
| Email | [Handler](../../services/email/internal/consumer/consumer_test.go), [retries](../../services/email/internal/sender/retry_test.go) | No real broker offset test in these files |
| Cross-service | [E2E](../../services/e2e/e2e_test.go) | In-process register, login and browse. See [[testing-strategy]] |

## Ingest History

- **2026-12-18** Traced active service calls and test boundaries for the entity guides, [[trade-offs]] and [[interview-tradeoffs]].

- **2025-07-16**: Full bootstrap — cataloged service directories. See the initial bootstrap in [[log]].
