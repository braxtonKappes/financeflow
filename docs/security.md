# FinanceFlow Security

> FinanceFlow is a portfolio/learning system using synthetic data. These controls show
> security-conscious design; they are **not** a claim of production readiness or compliance with
> any regulation or standard (PCI DSS, SOC 2, GLBA, GDPR, etc.).

## 1. Scope and assumptions

- Single web app (React SPA + FastAPI) with a PostgreSQL database.
- Users are individuals or small businesses managing **their own** data. Multi-user
  organizations with roles are out of scope until a milestone adds them.
- No real banking credentials, card numbers, brokerage connections or money movement exist in the
  system. Data is synthetic or appropriately licensed.

## 2. Assets

| Asset | Why it matters |
|---|---|
| User credentials (password hashes) | Account takeover |
| Session identifiers | Account takeover without a password |
| Financial records (ledger, imports, holdings) | Privacy; integrity of financial figures |
| Audit log | Non-repudiation; forensic reconstruction |
| Secrets (DB password, future provider API keys) | Lateral access to infrastructure/providers |
| ML models and training data (later) | Integrity of predictions; leakage of user data |

## 3. Trust boundaries

1. Browser ↔ API (untrusted client input, cross-site requests).
2. API ↔ PostgreSQL (app DB role with least privilege).
3. Ingestion: uploaded files and future provider responses are **untrusted input**.
4. CI/CD ↔ repository and dependency registries (supply chain).
5. Future: app ↔ cloud provider (IAM, network).

## 4. Authentication and session design _(planned, M1; details in ADR at M1)_

- Passwords hashed with **Argon2id** via a maintained library; never logged, never returned.
- Session id stored in a cookie: `HttpOnly`, `Secure` (outside localhost), `SameSite=Lax`,
  `Path=/`, bounded lifetime, rotated on login and privilege change, invalidated on logout.
- Server-side session record (or signed token with revocation strategy — decided in the M1 ADR).
- Login and registration rate-limited; generic error messages (no user enumeration).

## 5. CSRF protection

Cookie-based auth means the browser automatically attaches the session cookie to cross-site
requests, so state-changing endpoints must defend against **Cross-Site Request Forgery**.
Layered controls:

1. **No state changes on safe methods.** `GET`/`HEAD`/`OPTIONS` never mutate data.
2. **`SameSite=Lax` session cookie** blocks the cookie on most cross-site subrequests and POSTs.
3. **CSRF token (synchronizer or signed double-submit):** the server issues a token bound to the
   session; the SPA sends it in an `X-CSRF-Token` header on every `POST`/`PUT`/`PATCH`/`DELETE`;
   the server rejects missing or mismatched tokens with 403. Custom headers also force a CORS
   preflight for cross-origin callers.
4. **Origin / Referer verification** on state-changing requests against an allowlist.
5. **Strict CORS:** explicit origin allowlist, `allow_credentials` only for those origins, never `*`.
6. **Tests:** a state-changing request without a valid token or from a foreign origin returns 403.

## 6. Threat model (STRIDE)

| Category | Threat | Mitigations | Verified by |
|---|---|---|---|
| **Spoofing** | Credential stuffing, brute force | Argon2id, rate limiting, generic errors | Rate-limit and auth tests (M1/M7) |
| | Session hijacking | HttpOnly/Secure cookies, rotation, expiry, HTTPS | Cookie attribute tests (M1) |
| | **CSRF** (forged state-changing request) | See §5 | CSRF negative tests (M1) |
| **Tampering** | Editing or deleting posted ledger history | Immutability triggers, reversal-only corrections, least-privilege DB role | DB trigger tests (M2) |
| | Unbalanced/partial journal entry | Domain validation + deferred balance trigger + single transaction | Property & integration tests (M2) |
| | Malicious upload (CSV injection, malformed data) | Strict parsing, schema validation, quarantine, formula-char escaping on export | Fixture tests with hostile files (M3) |
| | SQL injection | SQLAlchemy parameterized queries only; no string-built SQL | Code review + tests |
| | XSS | React escaping, no `dangerouslySetInnerHTML`, CSP header | Header tests (M7) |
| **Repudiation** | "I didn't make that change" | Append-only audit log with actor, request id, before/after | Audit coverage tests (M6) |
| **Information disclosure** | IDOR (reading another user's data by id) | Owner-scoped queries in repositories, UUIDs, authorization tests | Cross-user tests on every resource (M1+) |
| | Secrets in repo or logs | `.env` gitignored, secret scanning in CI, log redaction | CI job (M0/M7) |
| | Verbose errors / stack traces | Generic error responses in non-dev environments | API tests (M7) |
| | Training-data leakage via ML outputs | Per-owner data scoping in features; no cross-user memorization features | ML review (M16+) |
| **Denial of service** | Huge or pathological uploads | Size and row limits, streaming parser, timeouts | Limit tests (M3/M7) |
| | Expensive report queries | Pagination, date-range limits, indexes | Query tests (M6) |
| **Elevation of privilege** | Mass assignment (`owner_id`, `is_admin` in body) | Separate Pydantic input models; server sets ownership | API tests (M1+) |
| | Supply chain compromise | Lockfiles (`uv.lock`, `package-lock.json`), `pip-audit`/`npm audit`, Dependabot, pinned Actions | CI (M0/M7) |

## 7. Data handling

- **Classification:** credentials and sessions = secret; financial records = confidential;
  synthetic reference data = internal.
- No real account or card numbers. If a field resembling one is ever imported, store only a masked
  suffix.
- Logs exclude passwords, tokens, cookies, full descriptions of financial records where avoidable.
- Backups/exports (later) are treated as confidential.

## 8. Secrets management

- Local: `.env` (gitignored) loaded by Pydantic Settings; `.env.example` documents keys without values.
- CI: GitHub Actions secrets; no secrets needed for tests (tests use ephemeral Docker Postgres).
- Cloud (M8): a managed secret store; IAM least privilege. **Any paid resource requires explicit
  approval before creation.**

## 9. Security non-goals

- No formal penetration test, compliance audit or certification.
- No HSM/KMS-backed field-level encryption in early phases (DB-at-rest encryption is a cloud
  default consideration for M8).
- No multi-tenant organization RBAC until a milestone introduces it.

## 10. Review cadence

- Update this document when a milestone adds a new trust boundary, data type or external provider.
- M7 includes a structured security review against this threat model, with findings tracked in
  `docs/progress.md`.
