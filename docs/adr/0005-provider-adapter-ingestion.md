# ADR-0005: Provider-adapter ingestion pipeline

- **Status:** Accepted
- **Date:** 2026-12-05
- **Deciders:** Braxton Kappes
- **Milestone:** Planning (implemented in M3, extended in M10)

## Context

Data will arrive from CSV/OFX files, synthetic generators and, later, licensed market data
providers. Each source differs in format, but all need the same validation, normalization,
idempotency, quarantine and audit handling. No real banking integrations are permitted.

## Options considered

### Option A — One bespoke importer per source
- Pros: quick for the first source.
- Cons: validation and dedupe logic duplicated; inconsistent quality guarantees.

### Option B — Adapter interface feeding a shared pipeline
- Pros: sources differ only in `fetch`/parse; quality guarantees implemented once; new providers
  added without touching the pipeline; easy to test with fake adapters.
- Cons: up-front abstraction design.

## Decision

Define a `ProviderAdapter` Protocol (provider name, version, license id, `fetch(params) ->
Iterable[RawRecord]`). All sources — including synthetic generators — implement it and feed one
pipeline: raw → validate → normalize → dedupe → stage → post/load, with quarantine for invalid rows
and an import batch record for every run.

## Rationale

Centralizes data-quality and idempotency guarantees, and makes "add a licensed provider later" a
contained change — a strong integration-engineering story.

## Consequences

- **Positive:** consistent DQ; testable with fakes; provider credentials isolated to adapters.
- **Negative / accepted tradeoffs:** abstraction must be kept small to avoid speculative design.
- **Follow-ups:** M3 implements the CSV and synthetic adapters only; `docs/data-sources.md`
  records license info when the first external dataset is introduced (M10).

## Revisit when

A provider requires streaming/push semantics that the pull-based `fetch` cannot model.
