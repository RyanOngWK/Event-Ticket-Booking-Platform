# Email Service User Contact API Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make Email Service obtain recipient email addresses through User Service so it no longer connects to or decrypts data from `user_db`.

**Architecture:** Add a private User Service endpoint, `GET /internal/users/{id}/email`, protected by a shared random service credential sent in `X-Service-Key`. Email Service calls that endpoint from its `ticket.purchased` handler; User Service performs the database lookup and decryption. Keep the Kafka event unchanged and retain Email Service ownership of sending and delivery status.

**Tech Stack:** Go, Gorilla Mux, `net/http`, MySQL, Kafka, Docker Compose.

**Spec:** This implements the user-approved design in this conversation. Existing references: `wiki/entities/user-service.md`, `wiki/entities/email-service.md`, and `specs/001-event-ticket-booking/contracts/user-service.md`.

## Global Constraints

- Email addresses remain encrypted at rest in `user_db`; only User Service reads/decrypts them.
- The shared service credential must be supplied through environment configuration, never hard-coded or committed as a real secret.
- Keep `ticket.purchased` unchanged; it already carries `user_id` and booking details.
- Preserve existing registration, login, profile, and email delivery behavior.

## Review Focus

- Missing, malformed, or incorrect `X-Service-Key` must not disclose whether a user exists; test unauthorized responses.
- A valid service credential with a nonexistent user ID must return a clear not-found response; test 404 behavior.
- User Service database/decryption errors must not leak PII or internal details; test generic server-error behavior.
- Email Service must time out on an unresponsive User Service and report a retryable handler error; test timeout/error mapping.
- A failed contact lookup must not be followed by a later message commit that skips the failed Kafka event; test the consumer offset/error path.
- An anonymized or missing account must not block the Kafka stream forever; test a permanent not-found response that skips delivery and acknowledges the event.

---

## File Map

- Modify `services/user/internal/handler/handler.go`: private email endpoint and service-key verification.
- Modify `services/user/cmd/main.go`: configure and register the protected endpoint.
- Modify `services/user/internal/service/auth_service.go` only if a dedicated email lookup method is needed to avoid returning full profile data internally.
- Add User Service handler tests for authorization, valid lookup, missing users, and repository errors.
- Add `services/email/internal/client/user_service_client.go`: bounded-time HTTP client for User Service contact lookup.
- Add client tests covering URL/request construction, credentials, success, non-2xx, malformed response, and timeout.
- Modify `services/email/internal/consumer/consumer.go` and its tests: replace direct DB/decryption lookup with the client interface.
- Modify `services/email/cmd/main.go`: remove `USER_DB_DSN`, User DB connection, and Email Service crypto initialization; configure the HTTP client.
- Modify `services/shared/pkg/kafka/consumer.go` and tests only as needed to ensure a failed handler cannot be skipped by committing a later offset.
- Modify `docker-compose.yml` and `.env.example`: wire the service URL/key, remove Email Service's user DB DSN, and make Email depend on healthy User Service.
- Update `wiki/entities/user-service.md`, `wiki/entities/email-service.md`, `wiki/sources/config-files.md`, `wiki/sources/code-structure.md`, `wiki/index.md`, and append an implementation entry to `wiki/log.md`.

### Task 1: Add the protected User Service email endpoint

**Files:**
- Modify: `services/user/internal/handler/handler.go`
- Modify: `services/user/cmd/main.go`
- Modify: `services/user/internal/service/auth_service.go` if the email lookup needs a narrow method
- Test: `services/user/internal/handler/handler_test.go` or the existing handler integration tests

**Interfaces:**
- Produces: `GET /internal/users/{id}/email`, header `X-Service-Key: <shared secret>`, success JSON `{"email":"..."}`.
- Response codes: `200` for a valid ID, `400` for malformed ID, `401` for absent/incorrect service key, `404` for unknown or anonymized user, and generic `500` for repository/decryption failure.
- The endpoint returns only the email address, not the full user profile.

- [ ] Write handler tests for missing/wrong key, valid key and user, malformed ID, missing user, and repository error.
- [ ] Run `go test ./services/user/internal/handler ./services/user/internal/service` and confirm the new behavior fails before implementation.
- [ ] Add a dedicated handler method and constant-time service-key comparison; read the expected key from `EMAIL_SERVICE_API_KEY` and fail startup when it is unset.
- [ ] Register the endpoint outside the end-user session middleware, protected only by the service credential; keep it on the internal Docker network.
- [ ] Add or adapt the AuthService lookup to return only the decrypted email needed by the endpoint.
- [ ] Run `go test ./services/user/internal/handler ./services/user/internal/service` and confirm all cases pass.

### Task 2: Add Email Service's User Service client

**Files:**
- Create: `services/email/internal/client/user_service_client.go`
- Create: `services/email/internal/client/user_service_client_test.go`

**Interfaces:**
- Produces: `type UserContactClient interface { GetEmail(ctx context.Context, userID uint64) (string, error) }`.
- HTTP implementation sends `GET {baseURL}/internal/users/{id}/email` with `X-Service-Key` and a finite request timeout.
- Treat `404` as permanent contact unavailability; treat other non-2xx, invalid JSON, empty email, network errors, and timeouts as retryable errors. Do not include the credential or response body in errors/logs.

- [ ] Write client tests for success, header/path, non-2xx, malformed/empty response, network failure, and timeout.
- [ ] Run `go test ./services/email/internal/client` and confirm the tests fail before implementation.
- [ ] Implement the HTTP client with an injectable `http.Client` for deterministic tests and a bounded default timeout.
- [ ] Run `go test ./services/email/internal/client` and confirm all cases pass.

### Task 3: Rewire Email Service to call User Service

**Files:**
- Modify: `services/email/internal/consumer/consumer.go`
- Modify: `services/email/internal/consumer/consumer_test.go`
- Modify: `services/email/cmd/main.go`

**Interfaces:**
- Consumes: `UserContactClient.GetEmail(ctx, userID)` from Task 2.
- `EmailConsumer` receives the client through its constructor; remove `userDB`, crypto, and `userEmailFunc` fields once the client is injected.

- [ ] Update consumer tests to inject a fake `UserContactClient`; cover successful lookup, transient lookup failure with no send, permanent 404 skip/ack behavior, and duplicate booking behavior.
- [ ] Run `go test ./services/email/internal/consumer` and confirm the refactor tests fail before implementation.
- [ ] Replace `fetchUserEmail` database/decryption code with the injected client call using the handler request context.
- [ ] Remove the User DB connection and encryption-key/crypto setup from Email Service startup; construct the client from `USER_SERVICE_URL` and `EMAIL_SERVICE_API_KEY`, failing startup for missing configuration.
- [ ] Run `go test ./services/email/internal/consumer ./services/email/internal/client` and confirm all cases pass.

### Task 4: Retry failed Kafka messages without advancing their offsets

**Files:**
- Modify: `services/shared/pkg/kafka/consumer.go` only if its current failure path can commit past the failed message
- Test: shared Kafka consumer tests (add focused tests if no test file exists)

**Interfaces:**
- Consumes: handler errors from Task 3.
- Guarantee: after a handler error, retry that same message with capped exponential backoff; do not read or commit later messages until the handler succeeds. This keeps transient User Service outages from silently skipping a purchase event.

- [ ] Extract an injectable message-processing/retry unit and test that a handler failure is retried, later messages are not handled during retries, and the offset is committed only after success.
- [ ] Run `go test ./services/shared/pkg/kafka` and confirm the regression test fails against current behavior.
- [ ] Change the consumer loop to retry the same message after handler errors, with a capped exponential delay and log entry; commit only after success.
- [ ] Run `go test ./services/shared/pkg/kafka` and confirm later offsets are not processed or committed while the earlier handler is failing.

### Task 5: Wire local configuration and service ordering

**Files:**
- Modify: `docker-compose.yml`
- Modify: `.env.example`

- [ ] Add `EMAIL_SERVICE_API_KEY` as a placeholder in `.env.example`; document generating a high-entropy random value without placing a real secret in the repository.
- [ ] Configure User Service with `EMAIL_SERVICE_API_KEY` and Email Service with `USER_SERVICE_URL=http://user-service:8080` plus the same key.
- [ ] Remove `USER_DB_DSN` from Email Service and add a healthy User Service dependency so local startup reflects the new runtime call.
- [ ] Inspect the Compose diff and verify Email Service has no `USER_DB_DSN`; User Service remains responsible for email lookup.

### Task 6: Update the project wiki

**Files:**
- Modify: `wiki/entities/user-service.md`
- Modify: `wiki/entities/email-service.md`
- Modify: `wiki/sources/config-files.md`
- Modify: `wiki/sources/code-structure.md`
- Modify: `wiki/index.md`
- Modify: `wiki/log.md`

- [ ] Document the private service-key-protected email endpoint and its response in the User Service page.
- [ ] Document Email Service's HTTP dependency, timeout/retry behavior, and removal of direct `user_db`/crypto access in its page.
- [ ] Update the source maps/index summaries and append a dated implementation entry to `wiki/log.md`.
- [ ] Review links and cross-references among User Service, Email Service, MySQL, and the source maps.

### Task 7: Integration verification

**Files:**
- Test: User and Email Service packages plus Compose configuration

- [ ] Run `go test ./services/user/... ./services/email/... ./services/shared/pkg/kafka/...`.
- [ ] Run `docker compose config` and confirm both services receive matching key configuration and Email Service has no `USER_DB_DSN` or encryption key dependency.
- [ ] Run the local stack and verify one purchase confirmation succeeds through Email Service → User Service, then verify an invalid service key and User Service outage produce no email send, leave the offset uncommitted, and resume delivery after the service/key issue is corrected.

**Known trade-off:** While a User Service lookup keeps failing, Email Service will pause processing subsequent messages in that consumer loop. The capped delay prevents a hot retry loop; a durable retry topic/dead-letter workflow is a later improvement if isolating poison messages becomes a requirement.

**Permanent missing contact:** User Service returns 404 for an unknown or anonymized account. Email Service acknowledges that purchase event without sending email, so a deleted account cannot permanently block later purchase notifications.
