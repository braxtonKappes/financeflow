# ADR-0001: Modular monolith architecture

- **Status:** Accepted
- **Date:** 2026-12-05
- **Deciders:** Braxton Kappes
- **Milestone:** Planning

## Context

FinanceFlow has one developer, a long multi-domain roadmap and strong correctness requirements
(atomic double-entry posting across ledger, audit and ingestion). It is also a learning and
portfolio project, so the architecture should show sound boundaries without operational overhead
that teaches little and slows delivery.

## Options considered

### Option A — Microservices
- Pros: independent deployment and scaling; looks "modern."
- Cons: distributed transactions would break atomic posting or need sagas; network, observability
  and deployment overhead out of proportion to one developer; harder local dev.

### Option B — Unstructured monolith
- Pros: fastest start.
- Cons: boundaries erode; domains entangle; difficult to reason about or extract later.

### Option C — Modular monolith
- Pros: one process and one DB transaction boundary (atomic posting is easy); explicit module
  boundaries; simple deploy; modules can be extracted later if real need appears.
- Cons: requires discipline to keep boundaries (no cross-module table access); single scaling unit.

## Decision

Build a modular monolith: one FastAPI application and one PostgreSQL database, organized into
domain modules that interact only through service interfaces.

## Rationale

Correctness needs a single transaction boundary; team size and learning goals favor operational
simplicity; clear modules still demonstrate system design skill.

## Consequences

- **Positive:** atomic cross-module writes; simple local dev, CI and deployment.
- **Negative / accepted tradeoffs:** boundary discipline is enforced by convention and review
  (later possibly by an import-linter check), not by the network.
- **Follow-ups:** document module boundaries in architecture.md; consider `import-linter` in M7.

## Revisit when

Multiple teams own modules, a module has a materially different scaling/availability profile, or
a workload (e.g. heavy ML training) must run on different infrastructure — then extract that piece
specifically.
