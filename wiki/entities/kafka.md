---
title: "Apache Kafka"
category: "entity"
tags: [infrastructure, messaging, async, event-driven]
source_count: 8
updated: 2026-12-18
---

# Apache Kafka

## Overview

**Apache Kafka is an event streaming system.** Producers append records to named streams called topics. Brokers store the records in ordered partitions. Consumers read from a position in each partition and can revisit records while retained. Reading a record does not remove it. That is why an email worker and a future analytics pipeline could each read the same purchase at their own pace. See the [Apache Kafka introduction](https://kafka.apache.org/intro/).

> **Why Kafka?** Checkout should still settle when Email is offline. MySQL commits the ticket and a durable instruction to publish. A relay later puts the purchase on Kafka. Kafka adds independent subscriptions and replay. A database job worker would meet today’s single-consumer need more simply. The project explicitly calls for Kafka and gives me a way to practice those streaming semantics. I pay for broker operations, schema compatibility and recovery from duplicates and missed processing.

## Responsibilities

A **command** like “send this email” assigns work. A **fact** like “ticket purchased” records an outcome another service can interpret. The latter lets consumers evolve without adding an HTTP call to Ticket for each new use. It also means Ticket cannot infer delivery from a publish acknowledgement.

| Term | Meaning in this project | Consequence |
|---|---|---|
| Topic | A named stream such as `ticket.purchased` | A subscriber can ignore `user.created` |
| Partition | An ordered append log within a topic | Ordering is local to a partition. Append order can differ from SQL commit order when relays retry |
| Offset | A record position within one partition | A committed group offset is a restart position, never a per-message success ledger |
| Consumer group | Readers sharing partitions and progress | Two Email replicas in the same group share work. A separate analytics group gets its own progress |
| Replication factor | Number of copies of a partition across brokers | One here. An acknowledgement has no second broker protecting it |
| Retention | Policy determining how long history remains readable | A sufficiently long outage can outlast history. Rebuilding needs a source such as the ticket database |

## Interfaces

[Topic initialization](../../scripts/kafka/init-topics.sh) requests **one partition and replication factor one per topic**. [Compose](../../docker-compose.yml) runs one broker with ZooKeeper, disables automatic topic creation and waits for topic initialization before starting User, Ticket and Email.

| Topic | Writer and key | Reader | Publication path |
|---|---|---|---|
| `ticket.purchased` | [[ticket-service]], booking reference | [[email-service]], group `email-service` | Settlement stores an envelope, then the relay waits for Kafka |
| `user.created` | [[user-service]], decimal user ID | None wired | Registration calls the publisher after insert and logs errors. A crash between those steps can lose the event |

## Data Model

The [JSON envelope](../../services/shared/pkg/kafka/producer.go) carries `event_id`, `event_type`, `timestamp`, `correlation_id` and `payload`. No dedicated `idempotency_key` exists. The outer ID identifies the message. The nested `payload.event_id` identifies the concert. The booking reference identifies the purchase. The correlation ID traces a request. Replaying one purchase may produce two offsets with the same outer ID.

## Key Decisions

| Alternative | Why it might win | What we give up or have to build |
|---|---|---|
| Direct HTTP to Email | One call, immediate result | Provider latency and outages affect the caller. After SQL commit a timeout still needs durable recovery |
| Background goroutine | Minimal code, no separate broker | A process crash loses queued work unless persisted |
| MySQL job table and worker | Atomic enqueue in existing settlement transaction, convenient delayed retries | Polling and job cleanup share database capacity. Independent readers and replay need their own tracking |
| Conventional [RabbitMQ queue](https://www.rabbitmq.com/docs/queues) | Natural task acknowledgement, redelivery and routing | Independent subscribers typically need separate queues. Replaying already acknowledged work needs retained history or a stream |
| Kafka | Multiple groups can independently reprocess retained history | Partition planning, storage, offsets, monitoring, replay-safe consumers and schema evolution |

### Why not reuse Redis for messages?

[Redis Pub/Sub](https://redis.io/docs/latest/develop/pubsub/) sends to current listeners. If Email disconnects during a sale it misses that publication. A successful publish followed by marking the SQL outbox row done would then leave no ordinary catch-up path. This is a poor fit for confirmation delivery.

[Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/) is a more serious alternative. It provides retained entries, groups and a record of pending deliveries. Workers could acknowledge individual jobs and reclaim abandoned work. We would have to choose trimming, persistence and pending-entry recovery policies. Sharing the existing Redis instance would also put message backlog and active sessions in the same memory and failure budget. Kafka isolates that workload and offers partitioned replay. For modest volume, evaluate Redis Streams or SQL jobs before introducing a dedicated broker.

### How should I reason about lag?

Imagine records at offsets 100 through 109 in one partition, with log end 110. The Email group has committed 105 and an analytics group has committed 109. Their offset lags are five and one. Advancing analytics does nothing to Email. If the Email handler records a failed attempt in SQL and returns success, Email lag can shrink while undelivered mail grows. Check business completion separately.

**Would adding ten Email instances help?** Only one member in this group can own the one purchase partition at a time. Extra members can take over after failure, but cannot divide that partition. They would also start extra SQL retry loops. First measure whether reading, SQL, sending or offset commits limit progress. If readers are the bottleneck, partition by a stable key and test distribution. If the provider is throttling, bound concurrency and pace retries.

**What survives a crash?** The outbox protects the database-to-publish gap. Kafka retention enables catch-up after publication. A crashed relay can duplicate a publish. A later commit in the consumer can skip an earlier failure. Even perfect broker deduplication cannot atomically commit a third-party email send. See [[kafka-consumer]] for the offset example.

## Cross-references

Trace [[kafka-producer]] → [[kafka-consumer]] → [[email-retry-strategy]]. Compare [[service-decoupling]], [[constitution]] and [[trade-offs]] for the policy and the alternatives.
