# FinanceFlow Progress

## Current status

- **Phase:** Planning complete — awaiting documentation review.
- **Current milestone:** M0 (not started).
- **Application code:** none.
- **Tests:** none yet.
- **Git:** repository initialized on `main`; **no commits** (initial commit pending Braxton's review).

## Milestone tracker

| Milestone | Status | Notes |
|---|---|---|
| Planning & docs | ✅ Drafted — in review | Session 01 |
| M0 Foundations | ⏳ Not started | Next |
| M1 Identity, sessions, CSRF | ⏳ Not started | ADR-0007 pending |
| M2 Double-entry ledger | ⏳ Not started | ADR-0006 pending |
| M3 Ingestion | ⏳ Not started | |
| M4 Frontend v1 | ⏳ Not started | |
| M5 Categorization, budgets, reconciliation | ⏳ Not started | |
| M6 Reporting & audit | ⏳ Not started | |
| M7 Hardening | ⏳ Not started | |
| M8–M20 | ⏳ Future | See roadmap |

## Verified environment (2026-12-05)

| Tool | Version | Notes |
|---|---|---|
| OS | WSL2 Ubuntu, kernel 6.18.58.1-microsoft-standard-WSL2 | |
| Python | 3.12.3 (system) | pip 24.0 |
| uv | **not installed** | Install in M0 (needs approval) |
| Node / npm | v22.17.0 / 10.9.2 | |
| Docker / Compose | 28.0.4 / v2.34.0-desktop.1 | WSL integration now working |
| PostgreSQL (native) | 16.15 on port 5432 | Leave untouched (ADR-0003) |
| git | 2.43.0 | identity configured |
| gh, aws CLI | not installed | Needed later (CI convenience / M8) |

## Open issues and blockers

1. **Docs review** — Braxton to review all documentation before the initial commit.
2. **uv not installed** — required at the start of M0; installation needs approval.
3. **ADR-0006 (money representation)** — decision due at the start of M2.
4. **ADR-0007 (session strategy)** — decision due at the start of M1.
5. **No GitHub remote** — intentionally deferred; needed before CI can run (M0).

## Session log

### Session 01 — 2026-12-05/06 — Planning and documentation

- **Done:** inspected the empty project directory and verified tool versions; proposed the roadmap,
  architecture, milestones, risks and threat model; Braxton approved with scope expansion to five
  domains; initialized git (`main`, no commits); wrote foundational docs and ADRs 0001–0005.
- **Decisions:** modular monolith (ADR-0001), uv (ADR-0002), Docker Postgres on 5433 (ADR-0003),
  double-entry atomic immutable ledger (ADR-0004), provider-adapter ingestion (ADR-0005).
- **Changed files:** `.gitignore`, `CLAUDE.md`, `README.md`, `docs/roadmap.md`,
  `docs/architecture.md`, `docs/security.md`, `docs/progress.md`, `docs/adr/README.md`,
  `docs/adr/0000-template.md` … `0005-provider-adapter-ingestion.md`.
- **Tests:** none (no code).
- **Suggested commit message:** `docs: add project plan, architecture, security model and ADRs`
- **Next exercise:** M0 — Prompt 01 (repo foundations), after docs review.
