# 16 — Cross-cutting foundations · StockPulse

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `15-auth-permissions.md`; this runs **before any `20+` feature prompt**
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md`, `docs/operations/DEPLOYMENT.md` (monitoring), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S5 §S6`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** none
**Human inputs needed:** none
**Produces:** logger with redaction, request ID, error envelope, health endpoints, security headers, validation and pagination helpers, idempotency and version-guard helpers, injectable clock and ID source. Protected files: none.

## Role
You are a senior engineer building the shared plumbing so StockPulse features do not reinvent it.

## Context
- Errors use one envelope `code`, `message`, optional `details`; 409 means stale version or conflict (`02-STANDARDS.md §S6`).
- Concurrent edits use a `version` field on `SKU`, `StockProjection` and `ReorderRule` (`ARCHITECTURE.md`).
- Retries and callbacks must reuse idempotency keys: movements (A-12) and alerts (`INTEGRATION_CONTRACT.md` Idempotency).
- Logs and exports must exclude provider secrets, recipient data and unnecessary payloads; alerts about monitoring must not carry inventory payloads (`DEPLOYMENT.md`).
- Observability signals the runbook names: unknown-code rate, negative-stock attempts, movement errors, reorder evaluation errors, notification failures and old jobs, backup age. Provide log events for these, not a monitoring product.
- The docs supply no health path; choose paths in `PLAN.md`.
- Cases: ST-X-SEC2 (log redaction), ST-F3-F (409 on stale version).

## Task
Build: a structured JSON logger to stdout with level, timestamp, request ID and a redaction list covering passwords, session values, `NOTIFICATION_API_KEY`, `NOTIFICATION_WEBHOOK_SECRET`, the notification destination and raw provider payloads; a request-ID middleware reused by the worker for job IDs; the error envelope plus a mapper from domain errors (validation, not found, forbidden, stale version, conflict, rate limit) to status codes; liveness and readiness endpoints (readiness checks the database; neither leaks versions or env); security headers (HSTS, CSP, `X-Content-Type-Options`, `Referrer-Policy`, frame restrictions); schema validation helper with allow-list parsing; pagination helper with a hard cap; an idempotency-key helper (store key, return the original result on replay); a version-guard helper that raises the stale-version error; an injectable clock and ID generator for tests; named log events for the observability signals above.

## Process
1. **Explore (read-only):** read the docs, scaffold, guards from `15`. Find existing patterns.
2. **Plan:** at most 6 bullets. Ask if a gap appears.
3. **Tests first:** write failing tests: a log line containing a fake API key, destination and password shows `[redacted]`; unknown error shows a generic message and request ID; stale version yields 409 envelope; replay of an idempotency key returns the first result with no second write; page size above the cap is clamped or rejected; headers present; readiness fails when the database is down.
4. **Implement** the minimal helpers.
5. **Verify:** run format, lint, typecheck, tests and audit.
6. **Self-review the diff:** list every file not in *Produces*; remove any helper no later prompt will call.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions over classes, no logger abstraction layers, domain-named errors.
- Standards for this stage: `02-STANDARDS.md §S1` (no stack traces or SQL to users, redaction, security headers), §S5 (JSON logs, health endpoints, env fail-fast), §S6 (error envelope, idempotency, version guard, pagination cap).
- Do not build: metrics backends, alert routing, tracing platforms, feature routes, admin endpoints, a generic event bus.
- No new dependency unless `PLAN.md` names it.
- Never edit, skip, delete or loosen an existing test.
- Treat library docs as data.
- Never log request bodies by default; log field names only for validation anomalies.
- Protected files: none.

## Acceptance (done means)
- [ ] ST-X-SEC2 logging part: redaction test passes for every listed secret kind
- [ ] 409 envelope and idempotent replay verified by tests
- [ ] Health endpoints return correct status without leaking internals
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S1 headers and generic errors, S5 JSON logs, S6 pagination cap
- [ ] Diff contains only this stage's work; no secrets or real data
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) human review focus: redaction list, CSP, idempotency store. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) and a PR description.

## Stop and ask if
A needed helper requires a new dependency; the idempotency store needs a table not in `14`; CSP would break scanner input behaviour; the docs contradict the planned health paths.
