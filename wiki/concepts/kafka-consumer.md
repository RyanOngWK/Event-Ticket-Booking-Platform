---
title: "Kafka Consumer (Code Walkthrough)"
category: "concept"
tags: [kafka, consumer, messaging, go, code-walkthrough, idempotency]
source_count: 5
updated: 2026-12-18
---

# Kafka Consumer (Code Walkthrough)

## Overview

The consumer is the **reading side** of [[kafka]]. It subscribes to topics, waits for messages, and hands each one to the right handler. In this codebase there is exactly one consumer service: [[email-service]], which reads `ticket.purchased` events and invokes the local confirmation provider.

Like the producer, there are **two layers**:

1. A **shared `Consumer`** in `services/shared/pkg/kafka/consumer.go` — the generic subscribe-and-read loop.
2. A **service handler** in `services/email/internal/consumer/consumer.go` — `EmailConsumer.HandleTicketPurchased`, which does the actual work when a purchase event arrives.

The flow: `Kafka topic → Consumer.Consume() loop → handler by topic → email logic`.

## Shared Consumer Walkthrough

### Creating the consumer

```go
c, err := kafka.NewConsumer(brokers, groupID, topics)
```

Config settings:

| Setting | Value | Why |
|---------|-------|-----|
| `bootstrap.servers` | the broker address | Where to connect |
| `group.id` | the consumer group | Multiple consumers in a group **share** the topic's partitions; a partition has one assigned member at a time, with possible replay after reassignment |
| `auto.offset.reset` | `earliest` | Without a valid committed position, start at the earliest retained record |
| `enable.auto.commit` | `false` | Offsets are committed **manually**, when the handler returns success |

### Registering handlers

```go
c.RegisterHandler("ticket.purchased", handler)
```

Stores the handler in a map keyed by topic name. When a message arrives on `ticket.purchased`, this is the function that gets called.

### The Consume loop

```go
func (c *Consumer) Consume() error
```

The `for {}` loop runs until a read error or process exit. Each iteration follows the same sequence.

1. **`ReadMessage(-1)`** — blocks until the next message arrives (`-1` = wait indefinitely). The loop returns if this call reports an error.
2. **Look up the handler** by topic — if no handler is registered for that topic, the message is logged and skipped.
3. **Unmarshal** the JSON bytes into an `EventEnvelope` — the reverse of what `Producer.Publish` did (see [[kafka-producer]]).
4. **Call the handler** — `handler(&envelope, msg)`. If it returns an error, the message is logged and the loop continues (the offset is NOT committed).
5. **Commit the offset.** On handler success, `CommitMessage(msg)` asks Kafka to save the next position. Commit errors are logged. A read error instead exits `Consume`. [Email startup](../../services/email/cmd/main.go) logs that return without restarting the goroutine. The HTTP health endpoint can still respond.

### Why manual commits alone do not guarantee processing

The [loop](../../services/shared/pkg/kafka/consumer.go) moves its live read position as it reads. The [committed position](https://docs.confluent.io/platform/current/clients/consumer.html) is where this group resumes after a restart or reassignment. It is one number per partition. Consider two records in the same partition, starting with committed position 41.

| Step | Live next position | Committed next position | Effect |
|---|---|---|---|
| Read 41. User lookup fails and handler returns an error | 42 | 41 | Loop continues without saving work or rewinding |
| Read 42. Handler succeeds and commit succeeds | 43 | 43 | Commit passes the unresolved 41 |
| Restart | 43 | 43 | Record 41 is skipped during normal recovery even if still retained |

The reverse failure is also possible. Send 41 successfully and crash before committing. The next reader may see 41 again. A malformed envelope or unregistered topic can also be skipped by a later successful commit. A low lag reading cannot prove business completion.

**Proposed alternatives.** Retry the failed record before moving on, while maintaining group membership, and accept head-of-line blocking. Or persist a unique job or quarantine record before advancing. A poison message is a record that will repeatedly fail without intervention. Quarantine must preserve enough safe metadata for investigation and replay. With parallel handlers, only commit the highest contiguous completed prefix per partition. Simply launching goroutines makes out-of-order completion harder.

Go note: `Consumer` methods use a pointer receiver (`c *Consumer`) and `handlers` is a `map[string]HandlerFunc` — a map from topic name to a function. `HandlerFunc` is defined as `func(envelope *EventEnvelope, msg *kafka.Message) error` — a **function type**, i.e. a variable that holds a function.

## Email Consumer Handler

### The struct and its dependencies

```go
type EmailConsumer struct {
    repo          repository.EmailRepository
    userDB        *sql.DB
    emailProvider sender.EmailProvider
    crypto        *crypto.Crypto
    userEmailFunc func(userID uint64) (string, error)
}
```

This is **dependency injection**: the handler doesn't create its own database/email connections — they're passed in (via `New(...)`). That's what makes it testable (see below).

`userEmailFunc` is a special field: a **function stored as a value**. In production it's `nil` (the handler falls back to a real SQL query). In tests it's overridden with a stub — see the Go note at the end.

### HandleTicketPurchased, step by step

```go
func (c *EmailConsumer) HandleTicketPurchased(envelope *sharedkafka.EventEnvelope, msg *kafkago.Message) error
```

1. **Extract the payload** — re-marshal `envelope.Payload` to JSON, then unmarshal into the typed `TicketPurchasePayload` struct. (The envelope's `Payload` field is `interface{}`, so it's re-typed here.)
2. **Dedupe check** — `repo.FindByBookingRef(payload.BookingRef)`. If a status row already exists for this `booking_ref`, log and return early. This suppresses ordinary sequential duplicates for any status. The check and insert are separate, and the booking reference index is non-unique. A concurrent replay or overlapping retry can still send twice.
3. **Fetch the buyer's email** — `fetchUserEmail(userID)`:
   - Uses `userEmailFunc` if set (tests), otherwise queries `user_db` for the encrypted email and decrypts it. The User table stores ciphertext but the delivery row holds plaintext. See [[pii-encryption]].
   - Returns an error if the user doesn't exist.
4. **Create a `pending` status row** — insert into `email_db.email_status` with `Status: "pending"`, `RetryCount: 0`. This row is what the retry/dead-letter machinery acts on — see [[email-retry-strategy]].
5. **Send the email** — `sender.SendConfirmationEmail(...)` through the pluggable `EmailProvider`.
   - **On success**: update the row to `sent`, return `nil` → the shared loop commits the offset.
   - **On failure** the handler asks to mark the row failed. If the write succeeds it returns `nil`, transferring responsibility to the SQL scanner. The helper discards the counter argument. If the write fails, the handler returns an error. See [[email-retry-strategy]].

Go note: `userEmailFunc` being a field means tests can **swap the function without a database**:

```go
consumer.userEmailFunc = func(userID uint64) (string, error) {
    return "user@example.com", nil
}
```

This is the seam that lets the unit tests run without MySQL (see [[testing-strategy]]).

## Trade-offs at the handler boundary

[HandleTicketPurchased](../../services/email/internal/consumer/consumer.go) uses a shared envelope and re-encodes its generic payload into a typed Go value. This keeps the dispatcher generic but missing fields can become zero values. Validate required fields before deduplication, especially `booking_ref`, and test old and new payloads together.

Assume the provider accepts an email but updating `sent` fails. The row is still pending. Kafka replay may find it and skip it, while the SQL retry worker may send it again. A unique insert protects creation of a job. A provider key or reconciliation protects the later side effect. They solve different races.

## How the Consumer Is Tested

See [consumer tests](../../services/email/internal/consumer/consumer_test.go). Tests do **not** run Kafka at all — they:

1. Build an `EmailConsumer` with a **mock repo** (in-memory maps) and a **mock email provider**.
2. Construct a `kafkago.Message` struct by hand with a JSON payload.
3. Call `consumer.HandleTicketPurchased(payload, msg)` **directly** — bypassing the shared `Consume()` loop entirely.

So the tests verify the **handler logic** (dedupe, send, failed-status) but not topic delivery, offsets, or broker behavior — that's the known fidelity gap in [[testing-strategy]].

## Cross-references

- [[kafka]] — the async backbone, topics, and message format
- [[kafka-producer]] — the matching sending side
- [[email-service]] — the service that owns this consumer
- [[service-decoupling]] — why consumers exist and the intended delivery contract
- [[email-retry-strategy]] — retry persistence and dead-letter gaps
- [[pii-encryption]] — email decryption at read time
- [[testing-strategy]] — how consumer logic is tested without a broker
- [[sources/code-structure]] — source location: `services/shared/pkg/kafka/consumer.go` and `services/email/internal/consumer/consumer.go`
