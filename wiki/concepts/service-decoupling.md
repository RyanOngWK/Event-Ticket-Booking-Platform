---
title: "Service Decoupling"
category: "concept"
tags: [architecture, kafka, async, messaging, coupling]
source_count: 8
updated: 2026-12-18
---

# Service Decoupling

## Overview

Decoupling means deciding which components must be working together at the same instant, which may catch up later and what contract connects them. A service boundary alone provides no such guarantee. Consider a purchase while Email is down.

## Rationale

The buyer needs an immediate answer about a hold. Only a verified payment can turn that hold into a ticket. Email can lag without changing who owns the ticket. The [[constitution]] specifies asynchronous side effects and Kafka. The workload explains the asynchronous boundary. Independent subscribers and replay explain what Kafka adds beyond a simple job table.

## Implementation

| Operation | What waits | What can happen later |
|---|---|---|
| Browse | Event reads MySQL | Availability may change before reserve |
| Reserve | Ticket checks Redis, commits a hold, then calls Stripe and stores the intent ID | Browser confirmation and provider callback |
| Settle | Webhook handler verifies payment and commits sale, ticket and outbox | Relay publication, consumption and delivery |
| Register | User inserts account then waits for a Kafka delivery result | No current subscriber. A failed publish is logged, with no outbox |
| Notify | Email reads the User schema, records status and calls the provider | Failed sends can be revisited by a SQL poller |

A **transactional outbox** is a table of messages to publish written inside the business transaction. The [settlement code](../../services/ticket/internal/service/purchase_service.go) stores the exact envelope. A [relay](../../services/ticket/internal/outbox/relay.go) reads it after commit. While Kafka is unavailable, a running Ticket instance can accumulate unpublished rows. A fresh [Compose startup](../../docker-compose.yml) still depends on successful topic initialization. Runtime independence and startup independence are separate properties.

## Alternatives

| Approach | What fails under a crash? |
|---|---|
| Call Email before committing | Email may announce a sale that rolls back. Waiting also extends lock time |
| Commit and start an in-memory task | Process death can lose work between commit and send |
| Commit a SQL email job | Durable handoff without a broker. A natural fit for one worker, with polling and retry ownership in SQL |
| Commit an event and relay to Kafka | A publish can be repeated after an ambiguous acknowledgement. Independent groups can replay retained events |

## Trade-offs

**Backlog moves.** Suppose the relay stops for ten minutes while 20 sales/s commit. That creates 12,000 unpublished rows. At recovery a relay sustaining 50/s with 20/s still arriving drains 30/s net, taking about 400 seconds. If it only drains 20/s it never catches up. These are example rates. Measure oldest unpublished age, storage growth and recovery throughput before promising a recovery time.

**Find the stalled stage.** Old unpublished rows point to the relay or broker. Published rows with rising consumer lag point to reading or handling. Low lag with missing email rows can indicate a skipped error. Pending rows with old attempt times point to the worker. A sent row with no inbox message is expected for the local logging provider.

**Contracts still couple services.** Ticket includes event details but omits the recipient. Email can format a message without Event, yet depends on the User schema and decryption key. Add optional fields before requiring them, test old events against new readers and keep compatibility for retained history. An analytics replay should use a separate group. Rewinding a live mail group risks repeating side effects.

## Cross-references

[[user-service]], [[ticket-service]] and [[email-service]] illustrate three different responsibilities. See [[kafka]], [[kafka-producer]], [[kafka-consumer]], [[email-retry-strategy]] and [[trade-offs]].
