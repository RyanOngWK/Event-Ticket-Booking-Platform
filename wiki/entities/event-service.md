---
title: "Event Service"
category: "entity"
tags: [service, catalog, public, pagination]
source_count: 9
updated: 2026-12-18
---

# Event Service

## Overview

The Event Service (`:8082`) provides a public, read-only catalog of upcoming events. No authentication is required for browsing. Available inventory is calculated from the event's reservation-unit rows in MySQL.

## Responsibilities

- List upcoming events with pagination (default page 1, 10 per page, maximum 100)
- Single event detail with description, capacity, and available-unit count
- Sold-out indicator in API responses
- Six sample events are provisioned separately by [the seeder](../../scripts/seed/seed_events.go) via `make seed`

## Interfaces

### REST API

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/api/v1/events` | — | List events. Query: `?page=1&per_page=20`. Returns nested `pagination` object. |
| `GET` | `/api/v1/events/{id}` | — | Event detail with `remaining_count` |

### Internal (consumed by other services)

| Consumer | Data Needed | Access Method |
|----------|-------------|---------------|
| [[ticket-service]] | event date, price, currency and display details | Direct read from `event_db.events` (shared MySQL) — tagged `TODO(v2)`. Ticket Service claims units from `event_db.reservation_units` in its transaction. |

## Data Model

Database: `event_db`. Table: `events`.

| Column | Type | Notes |
|--------|------|-------|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `name` | VARCHAR(255) | |
| `description` | TEXT | |
| `date` | DATETIME | Must be in the future for active events |
| `venue` | VARCHAR(255) | |
| `total_capacity` | INT UNSIGNED | > 0 |
| `remaining_count` | INT UNSIGNED | Legacy migration value; API count is calculated from available rows in `reservation_units` |
| `price_cents`, `currency` | BIGINT UNSIGNED, CHAR(3) | Used to price checkout |
| `created_at` | TIMESTAMP | |
| `updated_at` | TIMESTAMP | ON UPDATE |

Indexes: `date`; `reservation_units(event_id, status, id)` supports available-count reads and unit claims.

See [current DDL](../../scripts/db/init.sql) and [historical model](../../specs/001-event-ticket-booking/data-model.md).

## Key Decisions

**Why a separate read surface?** Visitors can browse without a Redis session. The read side can tolerate a stale seat count. The write side cannot allocate on that basis. A public catalog can therefore evolve towards caching or read replicas without weakening the purchase invariant. Today both paths still compete for the same MySQL server.

**What does sold out mean?** [FindUpcoming](../../services/event/internal/repository/event_repo_mysql.go) first counts future events, then fetches a page ordered by date with a correlated count of available units per event. That is two SQL calls with possible per-event work inside the second. The total and page can drift between calls. Detail uses an ID filter, so it can return a past event. Ticket checks the date separately.

A visitor sees one unit. Someone else reserves it before checkout, so the visitor gets 409. Conversely a list can show zero because an expired hold has yet to be reclaimed. A new request may release that hold and succeed. The count reports stored availability, never eligibility for a particular buyer.

**Where does the response differ from storage?** The [list mapper](../../services/event/internal/service/event_service.go) sets `sold_out` from a zero count. Although SQL fetches prices, it does not populate `PriceCents` or `Currency` in the [list item](../../services/event/internal/model/event.go), so the response can show zero and an empty currency. Detail carries the fetched fields. Test list and detail against the same priced event. The checkout total comes from a fresh database read.

**Why offset pagination?** Page numbers and total counts are straightforward for a small seed set. Deep offsets increase scan work and equal dates lack a stable tie-breaker. If depth or churn grows, use a cursor on `(date, id)` with a matching sort and index. That improves sequential navigation but makes jumping to arbitrary page numbers harder.

**When to cache?** Measure catalog query latency, rows examined and booking latency under mixed load. Cache stable descriptions first. A short-lived count or asynchronously maintained projection saves aggregation cost but introduces staleness. A purchase-only stream misses holds and releases. Keep allocation in [[ticket-service]] and expose conflicts cleanly.

## Cross-references

- [[reservation-unit-pool]] — source of the available count returned by catalog endpoints

- [[ticket-service]] — consumer of event data for purchase validation
- [[mysql]] — event_db schema
- [[trade-offs]] — deferred features (search, filtering, admin CRUD)
- [[testing-strategy]] — integration tests for event listing and detail
- [[sources/specs]] — traceability to spec requirements
- [[sources/code-structure]] — source location: `services/event/`
