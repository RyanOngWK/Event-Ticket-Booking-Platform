---
title: "Kafka Producer (Code Walkthrough)"
category: "concept"
tags: [kafka, producer, messaging, go, code-walkthrough]
source_count: 5
updated: 2026-12-18
---

# Kafka Producer (Code Walkthrough)

## Overview

The producer is the **sending side** of [[kafka]]. A service that wants to announce something (a user registered, a ticket was purchased) builds a message and hands it to Kafka. Kafka stores it on a topic; any interested consumer can read it later — the producer never waits to see if a consumer is alive.

There are **two layers** of producer code:

1. A **shared `Producer`** in `services/shared/pkg/kafka/producer.go` — common client code used by User and Ticket.
2. **Per-service publishers** in `services/ticket/internal/publisher/publisher.go` and `services/user/internal/publisher/publisher.go` — thin wrappers that say *what* to publish and *where*.

**Two paths matter.** [Registration](../../services/user/internal/service/auth_service.go) calls the publisher inline. [Settlement](../../services/ticket/internal/service/purchase_service.go) creates an envelope and inserts it in SQL. Only the [outbox relay](../../services/ticket/internal/outbox/relay.go) calls the publisher on the live purchase path. Follow the caller before inferring timing from a method name.

## Rationale

The ticket belongs to the SQL transaction. A broker call before commit risks announcing a rolled-back sale. A call after commit risks never running if the process dies. Writing a durable outbox row inside the transaction closes that gap. The relay can wait for Kafka without holding inventory locks.

## The Wire Format (EventEnvelope)

The [shared envelope](../../services/shared/pkg/kafka/producer.go) describes the JSON structure. The ticket builder can construct it before publication.

```go
type EventEnvelope struct {
    EventID       string      `json:"event_id"`
    EventType     string      `json:"event_type"`
    Timestamp     string      `json:"timestamp"`
    CorrelationID string      `json:"correlation_id"`
    Payload       interface{} `json:"payload"`
}
```

`interface{}` just means "any type" — the payload is whatever event-specific data the publisher attaches. An illustrative purchase looks like this.

```json
{
  "event_id": "evt_1786528800000000000",
  "event_type": "ticket.purchased",
  "timestamp": "2026-08-12T10:00:00Z",
  "correlation_id": "abc-123",
  "payload": {
    "booking_ref": "TBK-ABCD1234",
    "user_id": 42,
    "event_id": 100,
    "event_name": "Test Event",
    "event_date": "2026-09-01 20:00:00",
    "venue": "Test Venue",
    "quantity": 2
  }
}
```

Notes for a Go beginner:
- The backtick tags (`json:"event_id"`) tell Go's JSON library which key name to use when encoding/decoding.
- The outer `event_id` is timestamp-derived, not guaranteed unique by the generator. A unique outbox constraint rejects collisions. Reusing the saved envelope preserves the identifier on retry.
- `payload.event_id` is the catalog event ID. No ticket ID is present. The booking reference is the Kafka key for purchases.
- `correlation_id` comes from the webhook request context during settlement. [Middleware](../../services/shared/pkg/middleware/correlation.go) reads a header or generates a UUID. Do not assume it is the browser’s initial reservation request ID.

## Shared Producer Walkthrough

### Creating the producer

```go
p, err := kafka.NewProducer(brokers)
```

This opens a connection config (`ConfigMap`) with three settings:

| Setting | Value | Why |
|---------|-------|-----|
| `bootstrap.servers` | the broker address | Where to connect (e.g. `kafka:9092`) |
| `acks` | `all` | Wait for the in-sync replicas. With replication factor one this is only the leader |
| `retries` | `5` | Retry transient failures up to 5 times |

Go note: `NewProducer` returns **two values** — the producer and an `error`. The caller checks the error before using the returned producer.

### Publishing a message

```go
func (p *Producer) Publish(topic string, key string, eventType string, correlationID string, payload interface{}) error
```

`(p *Producer)` is the **method receiver** — it means "this function belongs to the Producer type." The `*` means it's a pointer: the method can modify the producer. Inside, four things happen:

1. **Build the envelope** — fill in `EventID`, `Timestamp`, `CorrelationID`, `Payload`.
2. **Marshal to JSON** — `json.Marshal` converts the struct into bytes; this is what actually gets sent over the wire. Errors here mean the payload couldn't be serialized.
3. **Produce** — hand the message to the Kafka client with a target topic and a key. The key (`booking_ref` for purchases, `user_id` for registrations) determines which partition the message lands on; the current topics have one partition each. Consumers see partition append order.
4. **Wait for the broker's ack** — this is the `<-deliveryChan` line:

   ```go
   deliveryChan := make(chan kafka.Event, 1)
   err = p.producer.Produce(&kafka.Message{...}, deliveryChan)
   e := <-deliveryChan
   ```

   A **channel** (`chan`) is Go's way of passing values between goroutines. Here it's used as a "call me back when done" mailbox: the Kafka client puts the delivery result in the channel, and `<-deliveryChan` **blocks** the function until that result arrives. Then `m.TopicPartition.Error` is checked — non-nil indicates delivery failed or could not be confirmed, and the error is returned to the caller.

   `Publish` builds a new envelope and delegates steps 2–4 to `PublishEnvelope`. After a successful enqueue, the calling goroutine waits for a delivery report, which can indicate failure. It never waits for Email. The [acknowledgement setting](https://kafka.apache.org/38/generated/producer_config.html) says nothing about successful email delivery.

### Closing

```go
func (p *Producer) Close()
```

`Close` calls `Flush(10*1000)` to wait up to ten seconds for pending delivery, then closes the producer. A process crash can bypass this cleanup.

## Per-Service Publishers

The publishers exist so each service can call a named, typed method instead of raw Kafka plumbing.

### Ticket publisher and relay

The [ticket publisher](../../services/ticket/internal/publisher/publisher.go) has a direct `PublishTicketPurchased` helper. Settlement instead calls `NewTicketPurchasedEvent` once, serializes the typed payload and stores it with topic and booking reference. This difference preserves identity across retries.

1. [Ticket startup](../../services/ticket/cmd/main.go) starts one relay with a one-second ticker. It processes more rows immediately while work is found.
2. It selects one due, unpublished and unleased row in ID order with `FOR UPDATE SKIP LOCKED`, increments attempts, sets a two-minute lease and commits. A lease is time-limited permission to work after releasing SQL locks.
3. It decodes the saved JSON and calls `PublishEnvelope`. On successful delivery it sets `published_at` and clears the lease and error. A decode or publish error schedules another try after 2, 4, 8 seconds and so on, capped at 256 seconds by the exponent limit. This SQL retry cycle is separate from the client’s five retries.
4. If Kafka accepts the record and the process dies before marking it, lease expiry allows another copy. If publishing exceeds the lease another worker can overlap. Completion updates use row ID alone. A lease generation check would protect SQL bookkeeping, while downstream deduplication is still needed for the external publish.

### User publisher (`services/user/internal/publisher/publisher.go`)

```go
p.PublishUserCreated(userID, emailHash, correlationID)
```

- Builds a plain `map[string]interface{}` payload — a looser format than the ticket one.
- Publishes to topic **`user.created`** with `key = user_id`. No consumer yet; future services can subscribe.

See [UserEventPublisher](../../services/user/internal/publisher/publisher.go). Registration can wait for the delivery report even though it only logs a failure. A durable user outbox becomes valuable if another service must observe every registration.

## Alternatives and trade-offs

Polling is easy to inspect and retry with familiar SQL. A change-data-capture connector could stream committed outbox changes from the database log at the cost of connector operations, offsets and recovery procedures. Compare oldest unpublished age, poll query load and sustained drain rate before switching.

**Proof exercise.** Inject a publisher that records an accepted envelope, then fail the SQL mark. Advance past lease expiry. Expect two records with one event ID and booking reference, one paid ticket and one intended confirmation. A fake can test the relay state machine after introducing an interface. A real broker test must separately check delivery reports, restart and replay. The current publishers hold concrete producer types.

## Cross-references

- [[kafka]] — the async backbone, topics, and message format
- [[kafka-consumer]] — the matching reading side
- [[ticket-service]] — produces `ticket.purchased`
- [[user-service]] — produces `user.created`
- [[service-decoupling]] — why services send async events at all
- [[testing-strategy]] — how the suite works around not having Kafka
- [[sources/code-structure]] — source location: `services/shared/pkg/kafka/producer.go`
