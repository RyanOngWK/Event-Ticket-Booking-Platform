---
title: "User Service"
category: "entity"
tags: [service, authentication, pii, encryption, sessions]
source_count: 8
updated: 2026-12-18
---

# User Service

## Overview

The User Service (`:8081`) owns identity, authentication, and PII management. It is the sole source of truth for user accounts. Registration encrypts name and email with AES-256-GCM before writing the user row. [[email-service]] handles a separate plaintext copy.

## Responsibilities

- User registration (configured for three attempts per minute per address key)
- Login / logout (session token creation and invalidation)
- Profile retrieval (`GET /api/v1/users/me`)
- Account redaction with retained ID and booking history
- PII encryption/decryption at the application layer

## Interfaces

### REST API

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `POST` | `/api/v1/users/register` | — | Create account |
| `POST` | `/api/v1/users/login` | — | Authenticate, returns session token |
| `POST` | `/api/v1/users/logout` | Bearer | Invalidate current session |
| `POST` | `/api/v1/users/delete` | Bearer | Redact profile fields, retain tickets and active sessions |
| `GET` | `/api/v1/users/me` | Bearer | Return authenticated profile |

### Kafka

After inserting a user, registration waits for the [publisher](../../services/user/internal/publisher/publisher.go) to send `user.created` with user ID and email digest. A failure is logged and the account remains created. A crash before publishing leaves no durable retry record. There is no subscriber today. Use an outbox if onboarding ever depends on it.

## Data Model

Database: `user_db`. Table: `users`.

| Column | Type | Notes |
|--------|------|-------|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `name_enc` | VARBINARY(512) | AES-256-GCM encrypted |
| `email_enc` | VARBINARY(512) | AES-256-GCM encrypted |
| `email_hash` | VARCHAR(64) | SHA-256 hash, UNIQUE, for duplicate detection |
| `password_hash` | VARCHAR(255) | bcrypt cost factor 12 |
| `created_at` | TIMESTAMP | |
| `updated_at` | TIMESTAMP | ON UPDATE |

See [current DDL](../../scripts/db/init.sql) and [historical model](../../specs/001-event-ticket-booking/data-model.md).

## Key Decisions

**Why separate identity?** Ticket needs a trusted ID and an ownership check, while Event needs neither. Centralizing password verification keeps credential handling out of the booking service. Shared Redis access avoids an HTTP round trip to User on each purchase, at the cost of coupling services to the key format and trusting readers with session data. An identity provider could take on credential recovery and multifactor authentication. It would add an external trust boundary and account mapping.

**What happens during registration?** [AuthService](../../services/user/internal/service/auth_service.go) validates input, hashes the supplied email, checks for an existing digest, hashes the password with bcrypt cost 12, encrypts name and email, then inserts. A pre-check gives a friendly 409 for an existing address. Two concurrent requests can both pass it. The unique SQL constraint then prevents the duplicate, but a losing insert is wrapped as a generic error and the [handler](../../services/user/internal/handler/handler.go) can return 500. Map that specific constraint failure to a deliberate API response. Login also maps dependency errors to 401.

**What does delete actually do?** [Anonymize](../../services/user/internal/repository/mysql_repo.go) overwrites encrypted fields with raw `[REDACTED]` bytes and replaces the digest with random hex. Password hash, user ID, existing sessions, tickets and prior email records remain. Reading a redacted profile can silently omit fields because decryption errors are discarded. Email lookup can fail decryption. This is partial redaction. A complete workflow needs an account state, session revocation, handling for queued mail and a retention decision for linked records.

**How would I validate the boundary?** Race identical registrations, check that one row exists and classify both HTTP outcomes. Then log in twice, delete the account and test both tokens against Ticket. For Redis and password costs, track authentication latency, CPU and dependency errors separately.

## Cross-references

- [[session-management]] — how authentication tokens work
- [[pii-encryption]] — encryption strategy for PII fields
- [[redis]] — session store
- [[mysql]] — user_db schema
- [[kafka]] — `user.created` topic
- [[kafka-producer]] — code walkthrough of the `UserEventPublisher`
- [[constitution]] — Principle I (Security-First)
- [[event-service]] — companion public-facing service
- [[sources/specs]] — traceability to spec requirements
- [[sources/code-structure]] — source location: `services/user/`
