---
title: "Session Management"
category: "concept"
tags: [authentication, sessions, redis, security, tokens]
source_count: 8
updated: 2026-12-18
---

# Session Management

## Overview

A **bearer token** grants access to whoever presents it. **Opaque** means the token itself does not tell Ticket who the user is. The server looks up the token. Authentication establishes identity. Authorization still requires checking ownership of the requested resource.

## Rationale

User and Ticket are separate processes. A shared mapping gives both the same logout decision. An idle timeout reduces the lifetime of forgotten sessions without interrupting an active checkout. The trade is a network dependency even for a valid session. See [[redis]] for the map, database and signed token comparison.

## Implementation

```mermaid
sequenceDiagram
    participant C as Browser
    participant U as User
    participant R as Redis
    participant T as Ticket
    C->>U: Login
    U->>U: Check bcrypt and draw 32 random bytes
    U->>R: SET session:token 42 with 24h TTL
    U-->>C: token, user_id, expires_at
    C->>T: Bearer token and reservation ID
    T->>R: GET session:token
    R-->>T: "42"
    T->>R: EXPIRE session:token 86400
    T->>T: Load reservation for ID and user 42
    C->>U: Authenticated logout
    U->>R: DEL session:token
```

[Login](../../services/user/internal/service/auth_service.go) hex-encodes 32 cryptographically random bytes into 64 characters. The value is the user ID as text. Profile fields remain in MySQL. The [middleware](../../services/shared/pkg/middleware/auth.go) stores the retrieved ID in the request context. [ReservationStatus](../../services/ticket/internal/service/purchase_service.go) uses that owner ID in its lookup. Knowing a reservation UUID alone is insufficient.

**What does expiry mean?** Sign in Monday at 09:00. Login reports Tuesday at 09:00. Use the token Monday at 20:00 and a successful refresh moves expiry to Tuesday at 20:00. The original response is now stale. There is no maximum lifetime for an active session. A failed refresh can leave a shorter lifetime because the code ignores its result. An absolute cap would require recording issuance or an immutable deadline. See [OWASP session timeouts](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html).

**Logout race.** If Ticket has already read 42, logout can delete the key before Ticket refreshes it. Expiring a missing key cannot recreate it. Ticket can still finish the authorized request. Deleting one token also leaves other devices logged in. Account redaction only changes MySQL. A per-user session index or a checked account version would enable broader revocation but must remain consistent across login and deletion.

## Rate limits have a different failure policy

[User wiring](../../services/user/cmd/main.go) configures three registrations and five login attempts per minute. [The limiter](../../services/shared/pkg/middleware/ratelimit.go) uses `ratelimit:<RemoteAddr>` for both. A socket address usually includes a source port, and the key has no route. New connections can split one client across counters, while reused connections can mix the two operations.

1. Remove timestamps outside the window and count survivors. At the configured limit, return 429.
2. Otherwise add the current timestamp and set an expiry. Pipelining batches commands to reduce trips.
3. If two requests both observe count two under a limit of three, both can enter. Pipelining does not make the decision atomic. A server-side script can prune, count and admit together. A token bucket is a bounded-state alternative if controlled bursts are acceptable.

On Redis errors the limiter can let traffic through, while protected routes deny access with 401. That keeps the authentication boundary closed but makes an outage resemble bad credentials. Separate dependency failures in telemetry and consider 503 for unavailable validation. Limit by trusted client identity and operation, with account-aware controls where appropriate. This limiter does not govern reservation traffic.

## Alternatives and trade-offs

A signed JWT is a data format commonly used to carry verifiable claims. With local verification, services can continue during a session-store outage but a revoked token may work until expiry. Short access lifetimes bound that exposure at the cost of refresh traffic. A denylist restores shared reads. SQL sessions can share account lifecycle transactions. Either may be preferable if the availability or revocation requirement changes.

A useful test issues two tokens for one user, logs out one, then tries each on Ticket. Repeat after account redaction, Redis loss and an injected refresh error. Verify the expected differences before claiming global logout.

## Cross-references

[[user-service]] creates sessions. [[ticket-service]] consumes them. [[pii-encryption]] covers account data and [[testing-strategy]] explains test limits.
