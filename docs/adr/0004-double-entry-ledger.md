# ADR-0004: Double-entry ledger with atomic, immutable posting

- **Status:** Accepted
- **Date:** 2026-12-05
- **Deciders:** Braxton Kappes
- **Milestone:** Planning (implemented in M2)

## Context

FinanceFlow's credibility depends on financial figures that are provably consistent and auditable.
A single-entry "transactions table with a signed amount" is simple but cannot express transfers,
splits or liabilities cleanly, and it offers no built-in integrity check.

## Options considered

### Option A — Single-entry transactions table
- Pros: simplest schema and queries.
- Cons: no balancing invariant; transfers double-counted or special-cased; edits destroy history.

### Option B — Double-entry, mutable entries
- Pros: balancing invariant.
- Cons: in-place edits lose audit history and can silently break past reports.

### Option C — Double-entry, atomic and immutable posting with reversals
- Pros: balancing invariant; full history; corrections are visible; standard accounting practice.
- Cons: more tables and concepts; recategorization creates additional entries.

## Decision

Model all financial activity as journal entries of ≥ 2 journal lines over a typed chart of
accounts (asset, liability, equity, income, expense). Each entry must balance (Σ debits = Σ
credits per currency). An entry and its lines are posted atomically in one DB transaction, and
posted entries are immutable — corrections use reversing entries.

## Rationale

It is the standard model in accounting systems, provides a machine-checkable invariant, and gives
auditability by construction — strong signals for financial engineering roles.

## Consequences

- **Positive:** trial balance always holds; transfers and splits are natural; history is complete.
- **Negative / accepted tradeoffs:** more complex schema; balances are derived (snapshots only
  with equivalence tests).
- **Follow-ups (M2):** domain validation; deferred constraint trigger enforcing balance per entry
  per currency; trigger blocking UPDATE/DELETE on posted lines; idempotency key on posting; audit
  event written in the same transaction; Hypothesis property tests on trial balance.

## Revisit when

Multi-entity consolidation or accrual accounting features require additional ledger dimensions.
