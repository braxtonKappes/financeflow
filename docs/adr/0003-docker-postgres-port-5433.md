# ADR-0003: Docker PostgreSQL on host port 5433

- **Status:** Accepted
- **Date:** 2026-12-05
- **Deciders:** Braxton Kappes
- **Milestone:** Planning

## Context

A native PostgreSQL 16.15 cluster is running on the host at port 5432 and must remain untouched.
FinanceFlow needs a disposable, version-pinned database that matches CI.

## Options considered

### Option A — Use the native Postgres on 5432
- Pros: already running; no Docker needed.
- Cons: shared with other work; version drift vs CI; risk of polluting or damaging unrelated data.

### Option B — Docker Postgres on 5432, stop native server
- Pros: default port.
- Cons: interferes with existing setup — rejected by requirement.

### Option C — Docker Postgres 16 on host port 5433 → container 5432
- Pros: isolated, disposable, version-pinned, identical to the CI service container; native
  instance untouched.
- Cons: non-default port must be configured consistently.

## Decision

Run PostgreSQL 16 via Docker Compose, mapped to host port **5433**. The native server on 5432 is
not used or modified by FinanceFlow.

## Rationale

Isolation and dev/CI parity, with zero impact on the existing native installation.

## Consequences

- **Positive:** `docker compose down -v` gives a clean slate; same major version in dev and CI.
- **Negative / accepted tradeoffs:** connection strings must say 5433; risk of accidentally
  connecting to 5432.
- **Follow-ups:** `.env.example` uses port 5433; the M0 `/health` check and docs make the port
  explicit; volume deletion counts as a destructive command (ask first).

## Revisit when

Deploying to a managed database (M8) — production config will differ, dev stays on 5433.
