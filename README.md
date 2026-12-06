# FinanceFlow

A financial intelligence platform built as a learning and portfolio project, with an auditable
**double-entry ledger** at its core. It is a Python/FastAPI modular monolith with a React/TypeScript
frontend.

> **Status: planning stage.** No application code exists yet. This repository currently holds the
> design documents. FinanceFlow uses **synthetic data only**. It is not production software, gives
> no financial advice, and makes no regulatory compliance claims.

## What it will do

| Domain | Capabilities (planned) |
|---|---|
| Financial Management | Accounts, double-entry ledger, transaction import, categorization, budgets, reconciliation, cash flow |
| Investment Intelligence | Portfolios, holdings, asset allocation, historical market data, performance (record-keeping only) |
| Risk Intelligence | Volatility, drawdown, Sharpe ratio, correlation, exposure, scenario analysis |
| Financial Data Infrastructure | Provider-adapter ingestion, data quality checks, scheduled pipelines, analytics modeling |
| AI/ML Intelligence | Transaction classification, anomaly detection, cash-flow forecasting, model versioning and monitoring |

## Engineering principles

- **Financial correctness:** exact decimal money, balanced journal entries, atomic posting, immutable history.
- **Security:** cookie sessions with CSRF protection, owner-scoped data access, threat-model-driven tests.
- **Auditability:** append-only audit log for every write.
- **Data quality:** validation, quarantine and idempotent ingestion.
- **Leakage-safe ML:** point-in-time features, chronological splits, versioned datasets and models.

## Tech stack

Python 3.12 · FastAPI · SQLAlchemy 2 · Alembic · PostgreSQL 16 · pytest · uv ·
React · TypeScript · Vite · Tailwind · Docker · GitHub Actions.
Later, only when a milestone needs them: AWS, Airflow, dbt, scikit-learn, MLflow, PyTorch.

## Documentation

- [Roadmap and milestones](docs/roadmap.md)
- [Architecture](docs/architecture.md)
- [Security and threat model](docs/security.md)
- [Architecture decision records](docs/adr/README.md)
- [Progress log](docs/progress.md)

## Getting started

_Setup instructions will be added in milestone M0._

## Non-goals

No live trading, brokerage execution, money movement, real banking credentials or aggregator
integrations. No microservices.
