---
title: "Redis"
category: "entity"
tags: [infrastructure, cache, sessions]
source_count: 11
updated: 2026-12-18
---

# Redis

## Overview

**Redis is an in-memory data structure server.** A Go map lives inside one process. Redis lives behind a network address, so different processes can read and change the same keys. Memory explains where it works on data. Sharing, expiry and operations on [data types such as strings and sorted sets](https://redis.io/docs/latest/develop/data-types/) explain why it fits this project.

> **Why Redis here?** User issues a token and Ticket has to recognize it on the very next request. Both can reach the same Redis key. That gives us a shared logout decision and an idle timeout without sending every session read and refresh to the booking database. It costs us network calls and an availability dependency on every protected route. For a small single-process app I would start with a map or a SQL table.

## Responsibilities

Imagine a login handled by User A. The buyer immediately sends the token to Ticket B, then logs out through User C.

1. With independent maps, B has never seen A’s token. Copying the maps creates a second problem. When C deletes its copy, B may still allow purchases. A mutex only serializes goroutines sharing that mutex. Even sticky routing to A for login cannot make Ticket B share its memory.
2. With Redis, A sets one key and B looks it up. After C successfully deletes it, a subsequent read against that same server misses. An already authorized request can still finish.
3. With a central User API and a local map, B could call User on each request. That trades direct Redis access for an HTTP dependency and still leaves User replicas and restarts to solve.

This is **session state**, not a disposable copy of a session table. There is no fallback row to reload on a miss. Losing keys forces logins, while losing an inventory record could change who owns a paid ticket. Those consequences explain the different storage choices.

## Interfaces

| Call site | Commands and purpose | Failure observed by the caller |
|---|---|---|
| [Login and logout](../../services/user/internal/service/auth_service.go) | `SET` with a 24-hour lifetime, `DEL` for this token | A failed write prevents login. A failed deletion cannot confirm logout |
| [Shared authentication](../../services/shared/pkg/middleware/auth.go) | `GET`, then a separate `EXPIRE` on success | Missing key and read error both yield 401. Refresh errors are ignored |
| [Rate limiter](../../services/shared/pkg/middleware/ratelimit.go) | Remove old scores, count, then add a timestamp and expire the set | A failed first pipeline admits the request. The second result is ignored |

[Compose](../../docker-compose.yml) runs one Redis 7 container at `redis:6379` internally, exposed at `localhost:6380`. There is no configured replica, automatic failover or named Redis data volume here. A service restart and a Redis data loss are different incidents.

## Data Model

- `session:<opaque token>` holds a decimal user ID string. The [time to live](https://redis.io/docs/latest/commands/expire/) is a rolling inactivity limit. Each successful check normally generates a write as well as a read.
- `ratelimit:<RemoteAddr>` is a sorted set. Scores order timestamps so old entries can be discarded by time range. This spends memory per recent entry to avoid the sudden reset of a fixed counter at a minute boundary. See [[session-management]] for the race between counting and adding.

## Key Decisions

| Candidate | Strongest case for it | What changes for this system |
|---|---|---|
| In-process map with mutex | Cheapest local access, one binary, disposable sessions | Each instance needs cleanup. Cross-service validation and revocation require a shared authority |
| MySQL session table with an indexed token digest | Already deployed, durable, can revoke in the account transaction | Validate expiry in queries, clean up old rows, budget reads and sliding writes alongside inventory. A good simpler choice at low volume |
| Self-contained signed access token | Services verify locally during store outages | Revoked access can persist until expiry unless services consult shared state. Refresh and key rotation still need design |
| Redis | Shared mutable records with native expiry and sorted sets | Memory, monitoring, network latency and failure handling. A local lookup can easily be faster |

**Why remove Redis locks but keep Redis?** A worker holding a lease could pause, outlive the lease and resume after another buyer acquired it. Safe release needs ownership checks and stale writes need rejection at the resource. [[mysql]] already protects the exact units and the reservation in one transaction. Redis would add a second coordination step. The old lock design is history in [[log]].

**When to revisit.** At an illustrative 2,000 successful protected requests/s, the middleware alone issues roughly 2,000 reads and 2,000 refreshes/s. Measure command latency, timeouts, memory, evictions, login spikes and refresh failures separately. If writes dominate, compare refreshing near expiry against the extra logic and changed idle semantics. If outages dominate, compare failover with a simpler SQL store and test whether restored state can reintroduce revoked tokens. No throughput comparison was measured here.

### Does in-memory mean the data always disappears on restart?

Redis can [persist snapshots or an append-only file](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/). A snapshot captures a point in time. An append-only file records changes for replay. The recovery window and write overhead depend on the settings and surviving storage. Neither feature automatically gives another live server to fail over to. Compose does not define a session recovery target. Treat an outage, lost keys and restored stale keys as separate tests.

A session can be **expired** because the idle deadline passed, **revoked** through logout, or **evicted** under a configured memory policy. All can look like a missing key to this middleware. If users report unexpected logout, compare evictions, expirations, refresh errors and deployment events before lengthening the TTL. A longer TTL would increase memory use and could make eviction pressure worse.

### Could validation take one round trip?

For this string value, [GETEX](https://redis.io/docs/latest/commands/getex/) can retrieve the user ID and refresh expiry in one command. That would remove one network round trip and the gap between read and refresh. It would still be a write on every check and could make a refresh failure also fail authentication. Compare those semantics with today’s successful read followed by best-effort refresh. Neither approach cancels a request that passed authentication before logout.

## Cross-references

Follow a token from [[user-service]] through [[session-management]] to [[ticket-service]]. Compare this with [[reservation-unit-pool]] and rehearse the alternatives in [[interview-tradeoffs]].
