# Architecture Decision Records

An ADR captures one significant decision: its context, the options, the choice and its
consequences. ADRs are immutable once accepted — to change a decision, write a new ADR that
supersedes the old one. Copy [0000-template.md](0000-template.md) to start a new one.

| ADR | Title | Status | Milestone |
|---|---|---|---|
| [0001](0001-modular-monolith.md) | Modular monolith architecture | Accepted | Planning |
| [0002](0002-uv-python-tooling.md) | uv for Python dependency and environment management | Accepted | Planning |
| [0003](0003-docker-postgres-port-5433.md) | Docker PostgreSQL on host port 5433 | Accepted | Planning |
| [0004](0004-double-entry-ledger.md) | Double-entry ledger with atomic, immutable posting | Accepted | Planning |
| [0005](0005-provider-adapter-ingestion.md) | Provider-adapter ingestion pipeline | Accepted | Planning |
| 0006 | Money representation (Decimal vs integer minor units) | **Pending — Braxton decides** | M2 |
| 0007 | Session strategy (server-side sessions vs signed tokens) | **Pending — Braxton decides** | M1 |

Future decisions already anticipated by the roadmap: frontend API type generation (M4), cloud
compute target and IaC tool (M8), lot accounting method (M9), risk metric conventions (M12),
Airflow adoption (M14), dbt adoption (M15), ML experiment tracking (M16).
