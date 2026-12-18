---
title: "Project Constitution"
category: "concept"
tags: [governance, principles, security, concurrency, decoupling, tdd]
source_count: 4
updated: 2026-12-18
---

# Project Constitution

## Overview

The constitution records requirements that reviewers are expected to enforce. A requirement is a design constraint. Demonstrating compliance takes separate evidence from the code, tests and release process.

**Source**: [constitution.md](../../.specify/memory/constitution.md)

**Version**: 1.1.0 | **Ratified**: 2025-07-14; amended 2026-11-16

## The Four Principles

### I. Security-First (NON-NEGOTIABLE)
- PII encrypted at rest using AES-256-GCM (see [[pii-encryption]])
- Encryption keys NOT in source code or config files
- Plaintext PII NEVER in logs, errors, or analytics
- Services handling PII require security review before deployment

### II. Concurrency Management
- Ticket availability managed by transactional row claims from [[reservation-unit-pool]]
- MySQL is the single source of truth for ticket availability

### III. Service Decoupling
- Async messaging (Kafka) for all non-blocking operations (see [[service-decoupling]])
- Synchronous HTTP ONLY for immediate consistency requirements
- All async messages MUST be idempotent with correlation IDs

### IV. Test-Driven Development (NON-NEGOTIABLE)
- Unit AND integration tests before deployment (see [[testing-strategy]])
- TDD: Red → Green → Refactor
- 80% minimum code coverage on core business logic
- All tests must pass in CI before merge

## Technical Constraints

- **Encryption**: AES-256-GCM column-level or application-level
- **Message Broker**: Apache Kafka, topics follow `<domain>.<event>` naming
- **Inventory Concurrency**: MySQL reservation-unit rows and transactional row locking
- **Containerization**: Docker, with Kubernetes or Compose for local orchestration

## Development Gates

1. **Pre-Commit**: Lint + format + unit tests for changed services
2. **Pull Request**: Unit + integration tests, CI pass, security scan
3. **Code Review**: At least one approval, must verify constitution compliance
4. **Deployment**: No deployment without passing CI, staging validation before production

## Rationale and implementation review

| Principle | Why require it? | What to challenge in the implementation |
|---|---|---|
| Security | Limit exposure if profile storage leaks | [[user-service]] encrypts fields, but [[email-service]] persists a plaintext recipient and logs it. A shared environment key falls short of the required managed custody |
| Concurrency | Only one owner may claim a unit | [[ticket-service]] commits temporary holds first. Final sale, ticket and outbox commit together at settlement. A request can still lose temporarily to locked rows |
| Decoupling | A notification outage should delay mail without cancelling a sale | Kafka is mandated. The [consumer](../../services/shared/pkg/kafka/consumer.go) can advance past failures. Correlation IDs alone do not supply idempotency |
| TDD | Protect behavior through change | [[ci-cd-pipeline]] runs tests, but the workflow lacks the coverage report, threshold and security scan described by policy. Test-first development cannot be inferred from a passing run |

## Alternatives and trade-offs

A principle describes the outcome, while a technical constraint can narrow the implementation. A SQL job table could isolate email latency, yet replacing Kafka would require amending the broker constraint. Likewise a conditional decrement can prevent negative stock, while version 1.1.0 requires individual unit claims. Explain both the engineering alternative and the project rule.

The benefit of written policy is a shared review standard. The maintenance cost is drift. For example the original [research](../../specs/001-event-ticket-booking/research.md) describes an older concurrency choice. Resolve contradictions using current requirements for intent and current code for behavior. See [[sources/specs]].

## Governance

Amendments require:
1. Clear rationale
2. Impact assessment on existing services
3. Migration plan if affecting running systems
4. Project lead/architecture owner approval

## Cross-references

- [[pii-encryption]] — Principle I implementation
- [[reservation-unit-pool]] — Principle II implementation
- [[service-decoupling]] — Principle III implementation
- [[testing-strategy]] — Principle IV implementation
- [[trade-offs]] — v1 scope decisions made within constitutional constraints
- [[overview]] — how the constitution shapes the system architecture
