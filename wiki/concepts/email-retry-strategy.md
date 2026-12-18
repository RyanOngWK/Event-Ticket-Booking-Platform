---
title: "Email Retry Strategy"
category: "concept"
tags: [email, retry, kafka, idempotency, dead-letter, reliability]
source_count: 8
updated: 2026-12-18
---

# Email Retry Strategy

## Overview

A retry is a fresh attempt at work that may already have happened. Backoff spaces attempts so a struggling dependency can recover. A dead letter is work set aside for inspection after policy says to stop. The code defines a delay schedule and a `dead` status. **Normal SQL-backed failures do not advance through that schedule.**

## Rationale

A temporary timeout can resolve without intervention. Immediately retrying every timeout during an outage multiplies demand. Waiting forever on one bad address delays unrelated bookings. Recording work in SQL allows a separate worker to revisit it while the consumer continues. It also creates a new obligation to claim work safely and persist enough information to reproduce it.

## Implementation

Trace [the consumer](../../services/email/internal/consumer/consumer.go), [the retry worker](../../services/email/internal/sender/retry.go) and [UpdateStatus](../../services/email/internal/repository/email_repo_mysql.go) together.

| Time in an illustrative failing-provider run | What the code does | Persisted result |
|---|---|---|
| 12:00 | Create pending row at count 0, initial send fails. Helper receives 1 but forwards only status | `failed`, count 0, last attempt 12:00 |
| About 12:00:30 | Scanner fetches pending and failed rows, sees delay at index 0 is one minute | Too early |
| At or after 12:01 | Retry sends generic subject and body to the plaintext `recipient_hash`. Failure computes 1 again | `failed`, count 0, new attempt time |
| Next eligible scan | Reloads count 0 | Same first delay again |

The loop sleeps 30 seconds between passes. `last_attempt_at` **is** updated. A pending row with a null timestamp is immediately eligible, so the scanner can race the first send. The delay array is 1m, 5m, 15m, 1h, 4h. The worker checks for count five, but the helpers drop the new count. There is no 24-hour cutoff, durable attempt history or Kafka dead-letter topic. The default [LogProvider](../../services/email/internal/sender/sender.go) returns success, so this failure needs a test double.

## Trade-offs and proposed correction

1. **Define the budget.** For example, one initial send plus five retries. Store completed retries separately from total attempts. The first failure schedules delay index zero. Merely persisting the consumer’s proposed count of one would skip the first delay. Bound maximum age, classify permanent errors and add randomized jitter to prevent synchronized retries.
2. **Persist before acknowledging.** Insert one job per booking and notification type under a unique key. Preserve a safe way to rebuild the original confirmation. A generic resend without the reference does not meet that requirement. Commit the Kafka offset only after a durable handoff or durable quarantine.
3. **Claim due rows.** Index the due time, lease a small batch transactionally, commit, then send outside the lock. Persist status, count, last attempt, next deadline and sanitized error together, checking lease ownership. Reclaim abandoned leases. The current unbounded scan has no such claim.
4. **Handle ambiguous success.** A provider may accept a message before the worker crashes. A unique job row prevents two jobs but cannot undo that external send. Reuse a provider idempotency key if supported or reconcile an unknown outcome before resending. A dead row needs an owner and controlled replay.
5. **Prove the policy.** Reload from real MySQL after every failure with a controlled clock. Check each delay, terminal behavior, two competing workers and a crash after provider acceptance. Alert on oldest due work, duplicate attempts and terminal failures. Kafka lag alone misses work already handed to SQL.

## Alternatives

Retrying inline is simple for a very short transient error but blocks the only purchase partition. Retry topics separate delayed work from the main stream but require scheduling, routing and a replay policy. SQL already exists and makes pending work queryable. Its cost is polling and coordinated claims. Keep this separate from [[kafka-producer]] retries, which handle publication before Email sees the record.

## Cross-references

[[email-service]] owns the worker. [[kafka-consumer]] explains the handoff, [[pii-encryption]] the address exposure and [[testing-strategy]] the evidence gap.
