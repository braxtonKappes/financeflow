# FinanceFlow Architecture

> Status: **design document — no application code exists yet.** Sections marked _(planned)_
> describe intended design; they will be updated as milestones are implemented.

## 1. Goals and constraints

- **Financial correctness first:** balanced double-entry ledger, exact decimal money, immutable history.
- **Auditability:** every state change is attributable and reconstructable.
- **Security by default:** owner-scoped data access, hardened cookie auth with CSRF protection.
- **Data quality:** validation at ingestion boundaries, quarantine instead of silent drops.
- **Leakage-safe ML readiness:** bitemporal facts (`occurred_at` / `ingested_at`) from day one.
- **Learnability:** a single deployable app with clear module boundaries (see [ADR-0001](adr/0001-modular-monolith.md)).

### Non-goals

No live trading, brokerage execution, money movement, real bank credentials or aggregator
integrations; no microservices or Kubernetes; no tax/legal/investment advice; no regulatory
compliance claims; no production-readiness claims; no mobile app; no HA/multi-region.

## 2. System context

```
                    ┌──────────────────────────────┐
  Browser  ───────► │ React + TS + Vite + Tailwind │  (static assets)
                    └──────────────┬───────────────┘
                                   │ JSON over HTTPS, session cookie + CSRF token
                    ┌──────────────▼───────────────┐
                    │      FastAPI modular monolith │
                    │  (single process / container) │
                    └───┬──────────────────────┬───┘
                        │ SQLAlchemy 2          │ provider adapters (planned)
                ┌───────▼───────┐      ┌────────▼─────────────────────────┐
                │ PostgreSQL 16 │      │ Files (CSV/OFX), synthetic       │
                │ (Docker:5433) │      │ generators, licensed market data │
                └───────────────┘      └──────────────────────────────────┘
```

Later phases add a scheduler/orchestrator (Airflow, M14), an analytics modeling layer (dbt, M15)
and ML tracking/serving (MLflow, M16+). They attach to the same database and module services —
they do not become separately deployed business services.

## 3. Module map

| Module | Domain | Responsibility | Milestone |
|---|---|---|---|
| `identity` | Platform | Users, password hashing, sessions, CSRF tokens | M1 |
| `audit` | Platform | Append-only audit event log | M2 (core), M6 (complete) |
| `ledger` | Financial Mgmt | Chart of accounts, journal entries, posting, balances | M2 |
| `ingestion` | Data Infra | Import batches, provider adapters, parsing, validation, dedupe | M3 |
| `categorization` | Financial Mgmt | Rules engine → later ML classifier | M5 / M16 |
| `budgeting` | Financial Mgmt | Budgets, periods, budget-vs-actual | M5 |
| `reconciliation` | Financial Mgmt | Statement balances vs ledger balances | M5 |
| `reporting` | Financial Mgmt | Read-only aggregations: cash flow, trends | M6 |
| `portfolio` | Investment | Investment accounts, instruments, lots, holdings | M9 |
| `marketdata` | Investment / Data Infra | Price history, corporate actions, data quality | M10 |
| `performance` | Investment | Returns (TWR/MWR), allocation | M11 |
| `risk` | Risk | Volatility, drawdown, Sharpe, correlation, exposure, scenarios | M12–M13 |
| `ml` | AI/ML | Feature sets, model registry integration, inference, monitoring | M16–M19 |

### Module structure _(planned)_

```
backend/app/modules/<module>/
  domain/       pure types and rules (no I/O) — most unit tests live here
  service/      use cases; owns transactions; the module's public API
  repository/   SQLAlchemy queries; only this module touches its tables
  schemas/      Pydantic request/response models
  api.py        FastAPI router (thin: validate → call service → serialize)
```

**Boundary rule:** a module may import another module's `service` interface and domain types,
never its repository or ORM models. This keeps the option to extract a module later without
paying distributed-systems costs now.

## 4. Financial Management core: double-entry ledger

### 4.1 Concepts

- **Ledger account** — a node in the chart of accounts with a **type**: `ASSET`, `LIABILITY`,
  `EQUITY`, `INCOME`, `EXPENSE`. Types determine the *normal balance*: assets and expenses are
  debit-normal; liabilities, equity and income are credit-normal.
- **Journal entry** — one business event (e.g. "Coffee, $4.50"). Has an effective date, a
  description, a source (manual, import batch, reversal, system) and a status.
- **Journal line** — one side of an entry: ledger account, direction (debit/credit), amount,
  currency. An entry has **at least two** lines.
- **Fundamental invariant:** for every journal entry and every currency,
  `Σ debit amounts = Σ credit amounts`. Consequently the whole ledger always satisfies
  `Assets = Liabilities + Equity + (Income − Expenses)`.

User-facing "accounts" (Checking, Credit Card, Brokerage cash) are ledger accounts of type
ASSET or LIABILITY. Categories (Groceries, Salary) are EXPENSE or INCOME accounts.
Uncategorized imported activity posts to a per-user **Suspense** account until categorized.

### 4.2 Examples

| Event | Debit | Credit |
|---|---|---|
| Buy coffee with debit card, $4.50 | Expense:Dining 4.50 | Asset:Checking 4.50 |
| Paycheck deposited, $2,000 | Asset:Checking 2,000 | Income:Salary 2,000 |
| Pay credit card bill, $300 | Liability:CreditCard 300 | Asset:Checking 300 |
| Split purchase: $60 groceries + $15 household | Expense:Groceries 60, Expense:Household 15 | Asset:Checking 75 |

### 4.3 Atomic posting _(planned, M2)_

Posting is a single service call that executes inside **one database transaction**:

1. Validate in the domain layer: ≥ 2 lines, positive amounts, one currency per line, debits = credits
   per currency, all accounts belong to the same owner and are open.
2. Insert the entry header and all lines.
3. Insert the audit event.
4. Commit. Any failure rolls back everything — no partial entries can exist.

Defense in depth at the database level:

- `CHECK (amount > 0)` on lines; direction stored as an enum.
- A **deferred constraint trigger** (`DEFERRABLE INITIALLY DEFERRED`) verifies balance per entry per
  currency at commit time, so a buggy code path still cannot commit an unbalanced entry.
- A trigger rejects `UPDATE`/`DELETE` on lines of posted entries.
- Idempotency key (unique per owner) on entry creation so client retries do not double-post.

### 4.4 Corrections and reversals

Posted entries are never edited. To correct, post a **reversing entry** (same lines, swapped
directions, `reversal_of` pointing at the original), then post the corrected entry. Recategorizing
an imported transaction moves it out of Suspense via a new entry. History is fully reconstructable.

### 4.5 Balances

Balances are derived from lines (`Σ debits − Σ credits`, sign-adjusted by normal balance).
Materialized balance snapshots may be added later for performance — only with a test proving they
equal the derived values.

### 4.6 Reconciliation _(planned, M5)_

A reconciliation compares an external statement (closing balance as of a date) with the ledger
balance for that account and date, marks matched lines as reconciled, and records any difference.
Reconciled periods can be locked against back-dated postings.

## 5. Data rules

| Concern | Rule |
|---|---|
| Money | Exact decimal; never float. Representation chosen in ADR-0006 (pending, M2) |
| Currency | ISO-4217 code on every amount; mixed-currency math raises |
| Time | `timestamptz` in UTC for instants; `date` for business dates |
| Bitemporality | Facts keep `occurred_at`/effective date **and** `ingested_at`/`created_at` |
| Identity | UUID primary keys (no enumerable sequential IDs in URLs) |
| Ownership | Every owned row has `owner_id`; every query filters by it |
| Deletion | Financial records are never hard-deleted; reversals or soft states instead |
| Migrations | Alembic only; every migration has a tested downgrade |

## 6. Ingestion and provider adapters _(planned, M3 / M10)_

All external or file-based data enters through one pipeline:

```
Provider adapter ──► raw records ──► validate ──► normalize ──► dedupe ──► stage ──► post/load
  (CSV, OFX,         (stored with     (schema,      (canonical    (fingerprint +   (ledger
   synthetic,         batch id, file   types,        model,        unique key)      entries or
   market data)       hash)            ranges)       currency)                       price rows)
                                │
                                └── invalid rows ──► quarantine (row, reason, batch)
```

- **Adapter interface** (a Python `Protocol`): `fetch(params) -> Iterable[RawRecord]` plus metadata
  (provider name, version, license id). New providers (e.g. a licensed market data API) implement the
  protocol; the pipeline does not change. Credentials for future providers come from environment or
  secret storage, never the database or repo.
- **Import batch** records: provider, source file hash, row counts (read/valid/quarantined/duplicate/
  posted), status, timestamps, actor.
- **Idempotency:** file-level (SHA-256 of content) and row-level (deterministic fingerprint of
  account + date + amount + normalized description + provider reference, unique per owner).
- **Synthetic generators** are adapters too: seeded, deterministic, documented distributions.

## 7. Investment and Risk domains _(planned, M9–M13)_

- **Record-keeping only.** Trades are user-entered or synthetic historical records; nothing is sent
  to any broker.
- Instruments, investment accounts, tax lots, holdings derived from transactions; cash legs post
  to the ledger so investment activity stays balanced.
- Market data: daily OHLCV/close prices with source and license metadata, adjusted for corporate
  actions; data-quality checks (gaps, stale prices, outliers, non-positive prices).
- Risk metrics computed from price/return series with explicit, documented conventions
  (annualization factor, risk-free rate source, return type). Every metric is unit-tested against
  hand-computed fixtures.

## 8. Data Infrastructure and AI/ML _(planned, M14–M20)_

- Start with simple scheduled CLI jobs; adopt **Airflow** only when multiple dependent scheduled
  pipelines exist (M14). Adopt **dbt** when there is an analytics layer worth modeling (M15).
- **Leakage-safe ML:**
  - Features are computed **as of** a cutoff using `ingested_at <= cutoff` and `occurred_at <= cutoff`.
  - Train/validation/test splits are **chronological** (walk-forward for forecasting).
  - Labels live in a separate table with their own timestamps.
  - Dataset snapshots and model artifacts are versioned (MLflow from M16); every prediction stores
    the model version and feature-set version.
  - Every model is compared against a documented simple baseline; results are reported only from
    actual runs.
- **scikit-learn** first; **PyTorch** only if a milestone shows a baseline-beating need (M20).

## 9. Cross-cutting concerns

- **Auth & security:** see [security.md](security.md).
- **Audit:** append-only `audit_events` (actor, action, entity, before/after JSON, request id,
  timestamp); the app's DB role cannot UPDATE/DELETE it.
- **Observability:** structured JSON logs with request ids (M6); no secrets or full account numbers
  in logs.
- **Configuration:** 12-factor env vars via Pydantic Settings; `.env.example` committed, `.env` never.
- **Testing pyramid:** pure domain unit tests (incl. Hypothesis property tests for money and
  posting) → repository/integration tests against real Postgres in Docker → API tests → a few
  end-to-end flows. No mocking of the database for integration tests.
- **CI:** GitHub Actions running lint, type-check, tests (with a Postgres service), dependency audit.

## 10. Local development topology _(planned, M0)_

| Component | Where | Port |
|---|---|---|
| PostgreSQL 16 | Docker Compose | host **5433** → container 5432 ([ADR-0003](adr/0003-docker-postgres-port-5433.md)) |
| FastAPI | host via `uv run` (or container) | 8000 |
| Vite dev server | host | 5173 |
| Native Postgres | untouched | 5432 (not used by FinanceFlow) |
