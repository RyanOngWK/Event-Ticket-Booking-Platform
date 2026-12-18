---
title: "Testing Strategy"
category: "concept"
tags: [testing, tdd, unit-tests, integration-tests, e2e, coverage]
source_count: 9
updated: 2026-12-18
---

# Testing Strategy

## Overview

A test is useful evidence only for the parts it runs. This repository mixes fast isolated checks, tagged router tests and a manual burst against real stores. Start with the invariant and identify which dependency must be real to test it.

## Implementation and evidence

| Entry point from [Makefile](../../Makefile) | What runs | What it cannot establish |
|---|---|---|
| `make test-unit` | Default Go tests across services, including crypto, middleware, service logic and mock providers | [Some untagged purchase tests](../../services/ticket/internal/service/purchase_service_test.go) attempt local MySQL and can skip on open or ping failure. Inspect verbose output and verify the driver is registered by the test binary |
| `make test-integration` | Adds integration-tagged files. [Ticket tests](../../services/ticket/tests/integration/integration_test.go) use a router, embedded miniredis and stub handlers for auth and health | No actual last-unit SQL race in those handlers. Enabling the tag also runs ordinary eligible tests |
| `make test-e2e` | [TestE2ERegisterLoginBrowse](../../services/e2e/e2e_test.go) uses an in-process router and stubs | No deployed four-service checkout, webhook, Kafka offset or delivery test |
| `make simulate-reservations` | [Local load generator](../../services/ticket/cmd/loadsim/main.go) runs real HTTP handler, middleware, Redis with synthetic keys, MySQL and a fake gateway | No Stripe network, settlement, relay or consumer. Requires a disposable configured database and Redis. Writes temporary data |

## Rationale and alternatives

A fake provider reliably forces timeouts. It cannot tell you which columns survived a restart. [Email consumer tests](../../services/email/internal/consumer/consumer_test.go) call the handler directly and bypass the broker loop. A mock retaining a Go pointer can even appear to remember a counter never persisted by SQL. Use a real reload for persistence, two real connections for locking and a real broker for offset progression. A full environment on every assertion would cost startup time and make failures harder to localize.

## What the burst actually measured

The 2026-11-16 simulation entry in [[log]] records **10,000 quantity-one requests, 500 holds, 9,500 conflicts and zero 5xx or transport errors**. The run took 9.429 seconds. Median latency was 5.316 seconds, p95 was 9.088 seconds and p99 was 9.352 seconds. Up to 1,000 client connections and 100 MySQL connections were allowed. The recorded latency includes waiting on the client.

The generator compares pending reservations with reserved rows, checks capacity and ensures successful responses do not exceed pending holds. This makes sense for quantity one. A two-ticket hold needs a different assertion. Counts can also match with incorrect owner links. About 1,061 requests/s across this burst includes rejected requests. Dividing 500 by 9.429 gives roughly 53 successful holds/s averaged over the run. Neither figure estimates sustainable paid sales/s.

## Trade-offs and next tests

| Proposed experiment | Assertion that would catch a real defect |
|---|---|
| Race two SQL connections for the last unit, then roll back the winner | At most one current owner, subsequent retry can succeed. Multi-unit requests allocate all or none |
| Race owner status expiry against two matching success webhooks | Either one ticket, correct sold quantity and one outbox row, or release and recoverable refund work. Never both ownership outcomes |
| Fail the outbox insert after selling units | No committed sold transition or ticket. External payment still needs recovery |
| Crash relay after broker acceptance and replay | Same event ID survives. One unique delivery job should result after hardening |
| Fail offset 41, succeed at 42, restart | Account for both records or durable quarantine. Current loop can skip 41 |
| Force repeated provider errors with fresh SQL reads | Counter advances, deadlines increase and terminal state persists. Current repository fails that expectation |
| Kill Redis between authentication and expiry refresh | Compare current request result with next request and distinguish missing key from outage |
| Load a hot event alongside quiet events | Compare per-route latency, SQL wait time, queue depth, conflicts and paid completions. Separate contention from genuine stock exhaustion |

These are proposed regression tests. The [[constitution]] asks for TDD and 80% core coverage. The [workflow](../../.github/workflows/ci.yml) does not measure that threshold. For high confidence, keep the fast checks, add a required real-dependency lane that fails on missing prerequisites and run the Go race detector separately for in-process races. It cannot detect a database isolation error.

## Cross-references

[[reservation-unit-pool]], [[ticket-service]], [[user-service]], [[event-service]], [[email-service]], [[ci-cd-pipeline]] and [[sources/code-structure]].
