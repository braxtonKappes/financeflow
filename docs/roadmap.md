# FinanceFlow Roadmap

> Milestones are sequential within a phase. Each one ends in a demoable, tested state.
> Later milestones (M8+) are intentionally less detailed and will be refined before they start.
> Acceptance criteria are verified by running the stated checks — results are recorded in
> [progress.md](progress.md), never assumed.

## Vision

A financial intelligence platform across five domains, built on an auditable double-entry ledger:

| Domain | Milestones |
|---|---|
| 1. Financial Management | M0–M7 (foundation) |
| 2. Investment Intelligence | M9–M11 |
| 3. Risk Intelligence | M12–M13 |
| 4. Financial Data Infrastructure | M3, M10, M14–M15 |
| 5. AI/ML Intelligence | M16–M20 |
| Cloud delivery | M8 |

**Portfolio checkpoints:** M0–M4 is a credible full-stack project for remote backend/full-stack
applications. M0–M7 shows financial correctness and security depth. M8–M15 targets financial
software and data engineering roles. M16–M20 targets financial AI/ML roles.

## Non-goals (all phases)

Live trading, brokerage execution, money movement, real bank credentials or aggregator
integrations; microservices/Kubernetes; tax, legal or investment advice; regulatory compliance or
production-readiness claims; mobile apps; HA/multi-region. Datasets are synthetic or appropriately
licensed only.

---

## Phase 1 — Financial Management Foundation

### M0 — Foundations and developer experience

**Goal:** a reproducible repo where one command starts the stack and CI enforces quality.

**Scope:** `backend/` with uv project, FastAPI app factory, Pydantic Settings, `/health` endpoint
(checks DB connectivity); Docker Compose with Postgres 16 on host port 5433; ruff, mypy (strict on
`app/`), pytest; `.env.example`; GitHub Actions workflow; Makefile or task runner with documented
commands; `CLAUDE.md` Commands section filled in.

**Acceptance criteria:**
- [ ] `docker compose up -d db` starts Postgres reachable at `localhost:5433`; native 5432 untouched.
- [ ] `GET /health` returns 200 with `{"status":"ok","db":"ok"}` when DB is up and 503 with `db:"error"` when it is down (both cases tested).
- [ ] `uv run pytest` passes with ≥ 2 tests; `uv run ruff check` and `uv run mypy` report 0 errors.
- [ ] `uv.lock` committed; a fresh clone reaches green tests following README steps only.
- [ ] CI workflow runs lint + type-check + tests against a Postgres service container and passes on a PR.
- [ ] No secrets in the repo (`.env` gitignored, verified with `git check-ignore .env`).

**Learning objectives:** uv project/lockfile model; FastAPI app factory and dependency injection;
12-factor configuration; Docker networking and port mapping; health vs readiness checks; CI basics.

**Interview talking points:**
- "Why a modular monolith instead of microservices for a team of one" (ADR-0001).
- How lockfiles make builds reproducible and why that matters for supply-chain security.
- Why the health check verifies the DB rather than returning a static 200.

### M1 — Identity, sessions and CSRF

**Goal:** secure registration/login with cookie sessions and proven per-user data isolation.

**Scope:** `identity` module; users table (first Alembic migration); Argon2id hashing; session
cookies; CSRF token issuance and validation; logout; rate limiting on auth endpoints; auth ADR.

**Acceptance criteria:**
- [ ] Register, login, logout, `GET /me` work end-to-end via API tests.
- [ ] Passwords stored only as Argon2id hashes (test asserts no plaintext in DB row).
- [ ] Session cookie has `HttpOnly`, `SameSite=Lax`, and `Secure` outside local dev (tested).
- [ ] Any state-changing request without a valid CSRF token returns 403 (tested for POST/PUT/PATCH/DELETE).
- [ ] Request from a non-allowlisted `Origin` returns 403 (tested).
- [ ] An authenticated user cannot read/modify another user's resource — returns 404 (tested).
- [ ] Login rate limit: the (N+1)th failed attempt within the window returns 429 (N documented, tested).
- [ ] Migration upgrades and downgrades cleanly (tested in CI).
- [ ] ADR for session strategy accepted.

**Learning objectives:** password hashing vs encryption; session vs JWT tradeoffs; CSRF mechanics
and SameSite; IDOR; Alembic migration workflow.

**Interview talking points:**
- Why HttpOnly cookies + CSRF tokens instead of JWTs in localStorage (XSS vs CSRF tradeoff).
- Returning 404 vs 403 for other users' resources to avoid enumeration.
- How you tested authorization rather than just authentication.

### M2 — Double-entry ledger core

**Goal:** a ledger that cannot store unbalanced, partial or edited history.

**Scope:** `ledger` + core `audit` modules; Money value object; chart of accounts (account types,
normal balances, per-user default chart incl. Suspense); journal entries and lines; atomic posting
service; reversals; derived balances; DB constraints and triggers; money-representation ADR-0006.

**Acceptance criteria:**
- [ ] ADR-0006 (money representation) accepted with Braxton's decision and rationale.
- [ ] Money type: float construction rejected; mixed-currency add raises; rounding mode explicit — covered by Hypothesis property tests (e.g. `a + b − b == a`).
- [ ] Posting an entry with < 2 lines, non-positive amounts, or debits ≠ credits (per currency) is rejected by the domain layer **and** by the DB (deferred trigger test that bypasses the service).
- [ ] Failure mid-posting leaves zero rows behind (test injects a failure after the header insert).
- [ ] UPDATE/DELETE on posted lines is rejected by the DB (tested).
- [ ] Reversal produces an entry whose lines net the original to zero; both remain queryable.
- [ ] Repeating a post with the same idempotency key returns the original entry, creates no new rows.
- [ ] Trial balance (Σ debits = Σ credits across the ledger) holds after a randomized property test posting ≥ 1,000 generated entries.
- [ ] Every posting writes an audit event in the same transaction.

**Learning objectives:** double-entry accounting; normal balances; value objects; Decimal
semantics; DB transactions and isolation; deferred constraint triggers; property-based testing.

**Interview talking points:**
- How you guaranteed atomic posting at two layers (application + database).
- Why corrections are reversals and how that gives you an audit trail for free.
- The money representation decision and its tradeoffs (Decimal vs integer minor units).

### M3 — Ingestion pipeline and synthetic data

**Goal:** import transaction files safely and idempotently through a provider-adapter interface.

**Scope:** `ingestion` module; `ProviderAdapter` protocol; CSV adapter; seeded synthetic transaction
generator (as an adapter); import batches; validation, normalization, dedupe; quarantine;
posting to ledger (uncategorized → Suspense); upload limits.

**Acceptance criteria:**
- [ ] Same seed produces byte-identical synthetic output (tested).
- [ ] Importing the same file twice: second batch reports 0 new rows, ledger row count unchanged (tested).
- [ ] Overlapping files (e.g. two monthly exports sharing days) create no duplicate entries (tested).
- [ ] Invalid rows (bad date, non-numeric amount, unknown currency, missing fields) are quarantined with a reason; valid rows in the same file still import (tested with a hostile fixture).
- [ ] Batch record reports read/valid/quarantined/duplicate/posted counts that sum correctly.
- [ ] Files above the size/row limit are rejected with 413 before full parsing (tested).
- [ ] Adding a second adapter requires no changes to pipeline code (demonstrated by the synthetic adapter).
- [ ] Every imported fact stores `occurred_at`/effective date and `ingested_at`.

**Learning objectives:** idempotency patterns; data validation and quarantine; adapter/strategy
pattern with `Protocol`; streaming file parsing; deterministic synthetic data.

**Interview talking points:**
- How you made imports idempotent at file and row level, and the fingerprint's collision tradeoffs.
- Why quarantine beats failing the whole file or silently dropping rows.
- How the adapter design lets a licensed provider be added without touching the pipeline.

### M4 — Frontend v1

**Goal:** a usable SPA for auth, accounts, transactions and imports.

**Scope:** Vite + React + TypeScript (strict) + Tailwind; typed `fetch` client with CSRF header and
credentialed requests; login/register; accounts list with balances; paginated transactions; CSV
upload with batch result; error and loading states; Vitest + Testing Library; frontend CI job.

**Acceptance criteria:**
- [ ] `npm run build`, `npm run lint`, `npm run typecheck`, `npm test` all pass in CI.
- [ ] API client is typed end-to-end (types generated from or checked against the OpenAPI schema).
- [ ] No Axios in `package.json`; all HTTP via `fetch` wrapper that sends `X-CSRF-Token` on mutations.
- [ ] Money displayed via a single formatting utility (no float arithmetic in the UI; tested).
- [ ] Component tests cover login failure, empty states and import result rendering.
- [ ] A manual demo script in README walks register → import synthetic CSV → see balances.

**Learning objectives:** typed API contracts; fetch with credentials and CORS; React state and data
fetching patterns; accessible forms; frontend testing.

**Interview talking points:**
- Keeping the frontend contract in sync with the backend via OpenAPI.
- Why money is formatted, never computed, on the client.
- How CSRF tokens flow between SPA and API.

### M5 — Categorization, budgets and reconciliation

**Goal:** turn raw transactions into categorized, budgeted, reconciled data.

**Scope:** rules engine (description/amount/account matchers, priority order); recategorization via
ledger entries out of Suspense; budgets per category per period; budget-vs-actual; statement
reconciliation and period locking.

**Acceptance criteria:**
- [ ] Rules apply deterministically by priority; conflicting rules resolved per documented order (tested).
- [ ] Recategorization creates new ledger entries; original import entry is never modified (tested).
- [ ] Budget-vs-actual for a fixture month matches a hand-calculated expected table exactly.
- [ ] Reconciliation: matching statement balance marks lines reconciled; mismatch records the exact difference (tested).
- [ ] Posting into a locked period is rejected (tested).

**Learning objectives:** rules engines; period-based reporting; reconciliation concepts; locking.

**Interview talking points:**
- Why categorization is modeled as ledger movements out of Suspense.
- How reconciliation and period locks protect reported numbers.
- Rules today as the labeled-data source for the ML classifier later (M16).

### M6 — Reporting, cash flow and full audit

**Goal:** trustworthy analytics and complete auditability.

**Scope:** `reporting` module (cash flow by period, spending by category, income vs expense trend,
net worth over time); dashboard pages; audit coverage for every write; structured JSON logging with
request ids; audit log viewer.

**Acceptance criteria:**
- [ ] Each report endpoint has a fixture test whose expected numbers were computed independently.
- [ ] Net worth at any date equals Σ asset − Σ liability balances from the ledger (property-tested).
- [ ] Every state-changing endpoint produces an audit event (meta-test enumerates routes and asserts coverage).
- [ ] App DB role cannot UPDATE/DELETE `audit_events` (tested).
- [ ] Every log line is JSON with a request id; a test asserts no password/token/cookie values appear in logs.
- [ ] Report endpoints paginate or bound date ranges; query plans for the main reports use indexes (EXPLAIN output recorded).

**Learning objectives:** aggregation SQL and window functions; read models; audit design;
structured logging; query planning and indexing.

**Interview talking points:**
- How you proved report correctness rather than eyeballing charts.
- Designing an append-only audit log and protecting it with DB privileges.
- Reading an EXPLAIN plan and choosing an index.

### M7 — Hardening and security review

**Goal:** close gaps against the threat model and measure quality honestly.

**Scope:** security review against [security.md](security.md); security headers/CSP; error
handling policy; `pip-audit`, `npm audit`, secret scanning and Dependabot in CI; coverage
reporting; load sanity check of key endpoints; docs refresh.

**Acceptance criteria:**
- [ ] Each STRIDE row in security.md has a linked test or a documented accepted risk.
- [ ] CI fails on known high/critical vulnerable dependencies and on detected secrets.
- [ ] Security headers (CSP, X-Content-Type-Options, Referrer-Policy, frame-ancestors) asserted by tests.
- [ ] Non-dev error responses contain no stack traces (tested).
- [ ] Coverage reported from an actual CI run and recorded in progress.md (no target number invented in advance; set after first measurement).
- [ ] README updated with architecture diagram, demo steps and honest limitations section.

**Learning objectives:** threat-model-driven testing; dependency risk; web security headers;
measuring rather than asserting quality.

**Interview talking points:**
- Walking through your threat model and how each threat maps to a test.
- How CI enforces supply-chain hygiene.
- Known limitations and what you'd do before real users.

---

## Phase 2 — Cloud delivery

### M8 — AWS deployment _(requires explicit approval for any paid resource)_

**Goal:** deploy the monolith to a small, cost-capped AWS environment with infrastructure as code.

**Scope (to refine):** container image build and registry; one compute target (e.g. ECS Fargate or
App Runner — decided by ADR); managed Postgres; secrets manager; HTTPS; budget alarm; IaC
(Terraform or CDK — decided by ADR); deploy from CI.

**Acceptance criteria:**
- [ ] AWS Budget alarm configured **before** other resources; monthly cost cap documented.
- [ ] Environment created and destroyed entirely from IaC (demonstrated teardown).
- [ ] No long-lived AWS keys in CI (OIDC federation).
- [ ] DB not publicly reachable; secrets only from secret store.
- [ ] Health check passes over HTTPS after a CI deploy.

**Learning objectives:** IaC; IAM least privilege; networking basics (VPC, security groups);
container deployment; cost management.

**Interview talking points:** OIDC vs static keys; why IaC; how you capped cost; teardown discipline.

---

## Phase 3 — Investment Intelligence (record-keeping and analytics only)

### M9 — Portfolios, instruments and holdings

**Goal:** model investment accounts and holdings with ledger-consistent cash flows.

**Scope (to refine):** instruments (ticker, type, currency); investment accounts; user-entered or
synthetic historical trades (record only — no execution); tax lots (FIFO by default, method as ADR);
holdings derived from trades; cash legs posted to the ledger.

**Acceptance criteria:**
- [ ] Holdings derived from trades equal an independent fixture calculation.
- [ ] Every trade's cash leg produces a balanced ledger entry (tested).
- [ ] Lot assignment for sells follows the documented method on fixture cases incl. partial lots.
- [ ] No code path contacts a broker or execution venue (architecture test on imports/network).

**Learning objectives:** securities data model; lot accounting; integrating a sub-ledger with a GL.

**Interview talking points:** cost basis methods; keeping investment and cash ledgers consistent.

### M10 — Market data ingestion

**Goal:** licensed or synthetic historical price data loaded through the provider-adapter pipeline.

**Scope (to refine):** `marketdata` module; synthetic price generator (e.g. geometric Brownian motion,
seeded); one licensed/public-domain dataset adapter with license recorded in `docs/data-sources.md`;
corporate action adjustments; data-quality checks; scheduled load as a simple CLI job.

**Acceptance criteria:**
- [ ] Every price row records source, license id and `ingested_at`.
- [ ] DQ checks flag gaps, duplicates, stale and non-positive prices; flagged rows reported per run.
- [ ] Re-running a load for the same date range is idempotent (tested).
- [ ] Split adjustment produces correct adjusted series on a fixture.
- [ ] License terms for any external dataset reviewed and documented before first load.

**Learning objectives:** time-series data modeling; data quality; licensing awareness; idempotent loads.

**Interview talking points:** handling corporate actions; data-quality gates; why license review matters.

### M11 — Portfolio performance and allocation

**Goal:** correct, explainable portfolio returns and allocation views.

**Scope (to refine):** daily valuation; time-weighted and money-weighted returns; allocation by asset
class/currency; benchmark comparison against a synthetic or licensed index.

**Acceptance criteria:**
- [ ] TWR and MWR (IRR) match hand-computed fixtures including mid-period contributions.
- [ ] Valuation on any date uses only prices on or before that date (tested — no look-ahead).
- [ ] Allocation percentages sum to 100% within documented rounding (tested).

**Learning objectives:** return methodologies; valuation; avoiding look-ahead in analytics.

**Interview talking points:** TWR vs MWR and when each is appropriate; look-ahead bias.

---

## Phase 4 — Risk Intelligence

### M12 — Risk metrics

**Goal:** core portfolio risk analytics with documented conventions.

**Scope (to refine):** volatility (annualized), max drawdown, Sharpe and Sortino ratios, beta,
correlation matrix, exposure by asset class/currency/sector; conventions documented (return type,
annualization factor, risk-free source).

**Acceptance criteria:**
- [ ] Each metric matches a hand-computed or reference-library value on fixed fixtures within a stated tolerance.
- [ ] Conventions documented in an ADR and shown in API responses.
- [ ] Metrics on insufficient data return an explicit "insufficient data" result, not a number (tested).

**Learning objectives:** return statistics; numerical stability; NumPy/pandas vectorization.

**Interview talking points:** why Sharpe depends on conventions; drawdown computation; correlation pitfalls.

### M13 — Scenario analysis and stress testing

**Goal:** "what if" analysis on current holdings.

**Scope (to refine):** user-defined shocks (e.g. equities −20%, FX moves); historical-style scenarios
from synthetic/licensed data; parametric and historical VaR as educational metrics with caveats.

**Acceptance criteria:**
- [ ] Scenario P&L matches fixture calculations exactly for linear shocks.
- [ ] VaR outputs labeled with method, confidence level, horizon and data window.
- [ ] UI and API state clearly that outputs are educational, not investment advice.

**Learning objectives:** scenario modeling; VaR methods and limitations.

**Interview talking points:** limits of VaR; communicating model assumptions.

---

## Phase 5 — Financial Data Infrastructure

### M14 — Orchestration with Airflow

**Goal:** replace ad-hoc scheduled jobs with orchestrated, observable pipelines — once justified.

**Entry condition:** ≥ 3 scheduled jobs with dependencies exist (e.g. market data load → DQ → valuation → risk).

**Scope (to refine):** Airflow in Docker Compose (local); DAGs calling module services/CLIs;
retries, backfills, SLAs; DQ gates that halt downstream tasks.

**Acceptance criteria:**
- [ ] ADR documents why Airflow now (and alternatives considered).
- [ ] Backfill of a historical range is idempotent (re-run produces identical results).
- [ ] A failed DQ task blocks downstream tasks (demonstrated).

**Learning objectives:** DAGs, idempotent tasks, backfills, orchestration vs scheduling.

**Interview talking points:** idempotency in pipelines; when Airflow is overkill.

### M15 — Analytics modeling with dbt

**Goal:** a tested, documented analytics layer for reporting and ML features.

**Entry condition:** reporting/feature SQL has grown enough that versioned models and tests pay off.

**Scope (to refine):** dbt project over a separate analytics schema; staging → intermediate → marts;
dbt tests (unique, not_null, relationships, custom balance checks); docs site; source freshness.

**Acceptance criteria:**
- [ ] `dbt build` passes with tests on every mart's primary key and key invariants.
- [ ] A custom test asserts ledger balance in the mart layer.
- [ ] Mart outputs match M6 report endpoints on the same fixture data.

**Learning objectives:** ELT, dimensional modeling, data testing, lineage.

**Interview talking points:** ETL vs ELT; testing data like code.

---

## Phase 6 — AI/ML Intelligence

### M16 — Transaction classification + MLflow

**Goal:** an ML categorizer that measurably beats the rules baseline, tracked and versioned.

**Scope (to refine):** labeled data from user-confirmed categories (synthetic); point-in-time
features; chronological split; scikit-learn models (e.g. TF-IDF + linear model); MLflow tracking and
model registry; human-in-the-loop suggestions (never auto-post without rules/approval).

**Acceptance criteria:**
- [ ] Split is chronological; a leakage test asserts no training row has `ingested_at` after the split cutoff.
- [ ] Rules-only baseline and model metrics (macro-F1, per-class precision/recall) reported from actual runs.
- [ ] Every run logged in MLflow with data snapshot id, params, metrics and artifact.
- [ ] Each stored prediction references model and feature-set versions.

**Learning objectives:** text features; class imbalance; leakage; experiment tracking.

**Interview talking points:** how you prevented leakage; why compare to a baseline; human-in-the-loop design.

### M17 — Anomaly detection

**Goal:** flag unusual transactions with explanations.

**Scope (to refine):** synthetic data with injected, labeled anomalies; statistical baseline (z-score
per category/merchant) then Isolation Forest; explanation fields; alert review workflow.

**Acceptance criteria:**
- [ ] Precision/recall on injected anomalies reported from actual runs vs statistical baseline.
- [ ] Features use only history available before each transaction (tested).
- [ ] Each alert includes a human-readable reason.

**Learning objectives:** unsupervised detection; evaluation with injected labels; explainability.

**Interview talking points:** evaluating unsupervised models; alert fatigue tradeoffs.

### M18 — Cash-flow forecasting

**Goal:** forecast account cash flows with honest uncertainty.

**Scope (to refine):** seasonal-naive and moving-average baselines; a statistical or gradient-boosted
model; walk-forward backtesting; prediction intervals.

**Acceptance criteria:**
- [ ] Walk-forward backtest; MAE/MAPE vs naive baselines reported from actual runs.
- [ ] Interval coverage measured (e.g. % of actuals inside 80% interval) and reported.
- [ ] Forecast never uses data after its as-of date (tested).

**Learning objectives:** time-series forecasting; backtesting; uncertainty quantification.

**Interview talking points:** walk-forward validation; why beating seasonal-naive is hard.

### M19 — Model serving, versioning and monitoring

**Goal:** operate models inside the monolith responsibly.

**Scope (to refine):** in-process inference via `ml` module service loading registered models;
shadow/canary by version; input/prediction logging; drift monitoring (feature distributions, PSI);
rollback.

**Acceptance criteria:**
- [ ] Switching model versions is a config/registry change with no code deploy; rollback demonstrated.
- [ ] Drift report computed on a scheduled job with thresholds documented.
- [ ] Inference latency measured and reported from actual runs (no invented targets).

**Learning objectives:** MLOps fundamentals; monitoring; safe rollout.

**Interview talking points:** serving inside a monolith vs separate service; drift detection.

### M20 — Advanced risk modeling with PyTorch _(optional)_

**Goal:** explore deep learning only where it is justified.

**Entry condition:** a documented problem where M12–M18 approaches leave measurable headroom.

**Acceptance criteria:**
- [ ] ADR justifies PyTorch over simpler models with evidence from prior milestones.
- [ ] Model beats the best simpler baseline on a chronological holdout, reported from actual runs — or the result is documented honestly as negative.

**Learning objectives:** PyTorch training loops; sequence models; rigorous comparison.

**Interview talking points:** when deep learning is (and isn't) worth it in finance.
