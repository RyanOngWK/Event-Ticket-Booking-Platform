---
title: "Email Service"
category: "entity"
tags: [service, async, kafka-consumer, email, retry, idempotency]
source_count: 8
updated: 2026-12-18
---

# Email Service

## Overview

Email is the worker that turns a purchase fact into a confirmation. It runs on host port 8084 with `GET /health` and no public send endpoint. The current provider prints a message locally. A `sent` row means the provider returned success, which here means **logged**. It does not demonstrate delivery to an inbox.

## Responsibilities

1. [Startup](../../services/email/cmd/main.go) subscribes group `email-service` to `ticket.purchased`, starts a consumer goroutine and launches a separate retry loop.
2. [HandleTicketPurchased](../../services/email/internal/consumer/consumer.go) decodes the payload and checks for any existing booking reference. If found, it returns success even for a pending or failed row. The independent scanner owns those rows.
3. For a new reference it fetches `user_db.users.email_enc`, decrypts it, inserts a pending delivery record and calls the provider with booking details.
4. Success updates the record to `sent`. A send failure that is recorded as `failed` also returns success to the consumer loop. Kafka progress and successful sending mean different things.

## Interfaces

The [provider interface](../../services/email/internal/sender/sender.go) exposes `Send(to string, subject string, body string) error`. A fake can test message formatting. A production adapter also needs timeouts, a stable operation ID, provider result tracking and handling for bounces. The existing signature does not model those explicitly.

## Data Model

Compare [email_status](../../scripts/db/init.sql) and [the SQL repository](../../services/email/internal/repository/email_repo_mysql.go).

| Field | What it really contains | Risk |
|---|---|---|
| `booking_ref` | Indexed, non-unique purchase reference | Concurrent checks can both insert. One logical confirmation needs an atomic unique claim |
| `ticket_id` | Handler assigns `payload.event_id`, the catalog ID | Two buyers of one concert share that value. The event lacks a ticket ID. Add one explicitly or join on booking reference |
| `user_id` | Identifier for lookup | No cross-schema foreign key enforces it |
| `recipient_hash` | Decrypted address in a 64-character field | Plaintext persists and long addresses can exceed the column. Logs also include recipient and content |
| `status`, `last_attempt_at`, `retry_count` | Status and attempt time change. Counter remains at its inserted value | Backoff and dead-letter policy are incomplete. See [[email-retry-strategy]] |

## Key Decisions

**Why keep Email separate?** A slow provider should increase notification delay while a verified purchase can still commit. A worker inside Ticket polling a SQL jobs table would be simpler for one notification. The separate service makes consumer ownership and future independent subscriptions visible, at the cost of deployment, offset management and another place that can read PII.

**Why look up the recipient?** The purchase event avoids distributing an address through retained Kafka records. Email instead needs direct database access and the profile key. If a buyer changes or redacts the profile before processing, resolution can change or fail. A User API could restrict access but introduces an availability dependency. An encrypted snapshot would preserve the checkout-time address but creates a second copy that needs retention controls.

**How would I debug a missing email?** Trace the booking reference through ticket, outbox publication, group progress and delivery row. A missing row suggests publication, decoding or user lookup problems. A pending row suggests a crash or slow provider. For a sent row inspect provider evidence. The static health response can stay green after the consumer exits.

## Cross-references

[[ticket-service]] → [[kafka-producer]] → [[kafka]] → [[kafka-consumer]]. See [[pii-encryption]], [[user-service]], [[mysql]] and [[service-decoupling]] for ownership and failure boundaries.
