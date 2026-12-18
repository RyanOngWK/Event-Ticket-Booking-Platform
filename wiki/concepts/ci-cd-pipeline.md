---
title: "CI/CD Pipeline"
category: "concept"
tags: [ci-cd, github-actions, docker, deployment, automation]
source_count: 3
updated: 2026-12-18
---

# CI/CD Pipeline

## Overview

The CI pipeline runs on every push to `main` and every pull request against `main`. It validates code quality, invokes three Go test jobs, and builds Docker images. Only main pushes publish them to GitHub Container Registry (GHCR). The pipeline uses GitHub Actions with a matrix strategy for parallel execution.

## Rationale

Continuous integration checks whether a change builds and passes tests. Publishing a container creates a deployable artifact. Continuous deployment would additionally roll it out and verify the running version. [This workflow](../../.github/workflows/ci.yml) stops at publication.

**Can a broken commit publish?** Yes. The Docker matrix has no `needs` dependency on the build or test jobs. A main-branch image can reach GHCR while a test fails. Parallel work buys shorter feedback but leaves a release risk. Build once, test that image, then promote its digest after all gates pass. An alternative is gating the whole Docker job, which delays build feedback.

## Pipeline Jobs

```mermaid
flowchart TD
    PUSH["push to main / PR against main"] --> BUILD["build-and-vet<br/>go build + go vet"]
    PUSH --> UNIT["unit<br/>go test ./services/..."]
    PUSH --> INT["integration<br/>go test -tags=integration"]
    PUSH --> E2E["e2e<br/>go test -tags=e2e"]
    PUSH --> DOCKER["docker<br/>matrix: user, event, ticket, email"]

    DOCKER --> D_LOGIN["docker/login-action<br/>ghcr.io via GITHUB_TOKEN"]
    D_LOGIN --> D_BUILD["docker/build-push-action<br/>build-args: SERVICE_NAME"]
    D_BUILD -->|"ref=main"| D_PUSH["push to GHCR<br/>:{sha} + :latest"]
    D_BUILD -->|"ref=PR"| D_SKIP["build only (no push)"]
```

## Docker Build & Push

| Aspect | Detail |
|--------|--------|
| **Registry** | GitHub Container Registry (`ghcr.io`) |
| **Auth** | Built-in `GITHUB_TOKEN` — no secrets needed |
| **Image path** | `ghcr.io/ryanongwk/event-ticket-booking-platform/{service}` |
| **Tags** | Commit SHA and `latest` are tags. A digest identifies exact content |
| **Build context** | Root of repo — copies `go.mod`, `go.sum`, `services/shared/`, `services/{SERVICE_NAME}/` |
| **Dockerfile** | `docker/Dockerfile` (multi-stage, parameterized by `SERVICE_NAME` arg) |
| **Caching** | GitHub Actions cache (`type=gha`) — workflow declares both import and export |
| **Concurrency** | `cancel-in-progress: true` — rapid pushes cancel earlier workflow runs |

### PR vs Main Behavior

| Trigger | Build? | Push to GHCR? |
|---------|:------:|:-------------:|
| PR opened/updated against `main` | Yes | No (validates Dockerfile without polluting registry) |
| Push to `main` | Yes | Yes (pushes both tags) |

## Registry Layout

CI produces 4 images per main push:

```
ghcr.io/ryanongwk/event-ticket-booking-platform/
├── user:{sha}     user:latest
├── event:{sha}    event:latest
├── ticket:{sha}   ticket:latest
└── email:{sha}    email:latest
```

`docker-compose.yml` references these images alongside its `build:` blocks — `make up` requests a local build, `docker compose pull` fetches pre-built CI images.

## Current Gaps

- No Docker image scanning (Trivy/Grype)
- No deployment step — CI builds images but does not deploy
- No `golangci-lint` or `govulncheck` linting/security scan jobs
- No code coverage reporting or threshold enforcement
- No K8s manifests for production deployment

## Implementation and trade-offs

The [Dockerfile](../../docker/Dockerfile) takes `SERVICE_NAME`, compiles that service with shared packages and CGO, and copies the binary into Debian slim with CA certificates and wget. The Kafka client uses native code. A common base reduces build variation but pulls the same runtime choices into every image. A smaller image or pure Go client is worth evaluating against compatibility tests, image size and build time.

[Compose](../../docker-compose.yml) provides convenient process wiring. A green HTTP health response does not establish that a consumer loop is running, a schema is current or a webhook can settle. A cluster scheduler can restart a process but cannot repair a bad offset or migrate data automatically.

The Go jobs run `go build ./...`, `go vet ./...`, ordinary service tests, tests with `integration` enabled and the `e2e` package with its tag. CI provisions no MySQL, Redis or Kafka services. See [[testing-strategy]] for skips and stubs.

**What would I gate first?** Require a fresh schema and an upgrade test, a last-unit race, duplicate webhook settlement and a broker round trip before promotion. Validate older application versions against additive schema changes before rollback. Record the four image digests together to avoid mixed versions from partial pushes.

## Cross-references

- [[testing-strategy]] — test pyramid and practices
- [[constitution]] — CI gates (pre-commit lint, PR tests, deployment approval)
- [[trade-offs]] — Kubernetes and monitoring deferred beyond v1
- [[sources/config-files]] — CI workflow file location
- [[overview]] — system architecture context
