# ADR-0002: uv for Python dependency and environment management

- **Status:** Accepted
- **Date:** 2026-12-05
- **Deciders:** Braxton Kappes
- **Milestone:** Planning

## Context

The backend needs isolated virtual environments, reproducible locked dependencies for local dev
and CI, and a Python version pin. The host has system Python 3.12.3 and pip 24.0; neither uv nor
poetry is installed (verified 2026-12-05).

## Options considered

### Option A — venv + pip + pip-tools
- Pros: nothing new to install; ubiquitous.
- Cons: several tools to coordinate; slower; manual lock workflow.

### Option B — Poetry
- Pros: mature; lockfile; `pyproject.toml` based.
- Cons: slower resolver; its own conventions; less momentum in new projects.

### Option C — uv
- Pros: single fast tool for venvs, Python versions, locking (`uv.lock`) and running commands;
  standards-based `pyproject.toml`; widely adopted in current industry projects; easy in CI.
- Cons: newer tool; one-time install required.

## Decision

Use uv for environments, dependency resolution, locking and command execution.

## Rationale

Reproducible lockfile plus speed, with one tool to learn; aligns with current industry practice.

## Consequences

- **Positive:** `uv sync` reproduces the environment; `uv run` avoids activating venvs manually.
- **Negative / accepted tradeoffs:** reviewers unfamiliar with uv need a README note.
- **Follow-ups:** install uv in M0 (requires approval — it is a tool install); commit `uv.lock`;
  record the verified uv version in progress.md; use the official uv setup action in CI.

## Revisit when

uv becomes unmaintained or a deployment target cannot support it.
