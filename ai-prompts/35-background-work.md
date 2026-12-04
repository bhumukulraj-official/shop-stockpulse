# 35 — Background work: notification worker · StockPulse

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `30-integration-notification-provider.md`; `sendAlert` and the fake provider exist
**Attach / @-reference:** `docs/architecture/adr/ADR-004-stock-alerts.md`, `docs/architecture/INTEGRATION_CONTRACT.md` (Retry, Failure), `docs/operations/DEPLOYMENT.md` (worker, monitoring, incident runbook), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S5 §S6 §S7`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 files in `_state/PROGRESS.md` and the F4 alert module
**Gate:** ST-05 (retry and deduplication rules, `NOTIFICATION_MAX_ATTEMPTS`); SPEC-LOCK A-04 (worker identity) and A-11 (evaluation sweep)
**Human inputs needed:** approved retry limit and a decision on any spend cap (not in the docs)
**Produces:** `npm run worker` entry with claim/send/sweep loops, backoff logic, graceful shutdown, tests. Protected files: none.

## Role
You are a senior engineer building the bounded notification worker for StockPulse.

## Context
- ADR-001: one Next.js app plus a bounded notification worker started by `npm run worker`. Movements stay synchronous; notifications are queued and retryable (`ARCHITECTURE.md`).
- Worker/service may compute projections and the reorder list and send approved alerts. It cannot create movements, change SKUs or thresholds, or correct the log.
- Retry: bounded backoff for transient failures; permanent failures stop for operator review; manual retry reuses the same key (`INTEGRATION_CONTRACT.md`).
- A crash between movement commit and evaluation must not lose an alert, so the worker also sweeps (A-11).
- Runbook (`DEPLOYMENT.md`): on outage pause sends, preserve queued alerts, replay idempotently; pause sends on repeated permanent failure or exhausted budget.
- Observability signals: notification failures and old jobs, reorder evaluation errors.
- Cases: ST-F4-P, ST-F4-F, ST-X-REPLAY.

## Task
Build the worker: (1) a sweep that calls `evaluateReorder` for SKUs whose projection changed since the last evaluation; (2) a dispatcher that claims due `queued` alerts (`status = queued AND nextAttemptAt <= now`) using `FOR UPDATE SKIP LOCKED`, calls `sendAlert`, and writes the outcome; (3) backoff with exponential delay, jitter and a cap, up to `NOTIFICATION_MAX_ATTEMPTS`, then `failed` with sanitized error and no automatic retry; (4) a send-pause flag set after repeated consecutive permanent failures and visible to the operator, cleared only by the operator; (5) graceful shutdown that finishes or releases the claimed alert; (6) structured logs with a job ID and counts of claimed, sent, failed and oldest-queued age. Time and randomness are injected. No dead-letter table: `failed` rows with a sanitized error are the dead letter list shown to the operator. A budget cap is not in the docs; implement only if SPEC-LOCK defines one.

## Process
1. **Explore (read-only):** read attached docs, the alert module, the provider interface and helpers.
2. **Plan:** at most 6 bullets (claim query, backoff formula, pause rule, risks). Ask on open gates.
3. **Tests first:** failing tests with a fake provider and injected clock: two workers never send the same alert (ST-X-REPLAY); transient failure retries at the computed times and stops at the max; permanent failure stops at once; manual retry reuses the key; a crash after a send but before the status write does not send twice (the provider key makes the repeat a no-op); the sweep creates the missing alert after a lost evaluation; pause flag stops sends and preserves the queue; shutdown releases the claim; the worker identity cannot insert a movement. Show them failing.
4. **Implement** the smallest passing code.
5. **Verify:** run format, lint, typecheck, tests and audit. Run the worker locally against test mode with a synthetic destination, never a real recipient.
6. **Self-review the diff:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: loop bodies as small named functions, no job-queue framework unless `PLAN.md` names one.
- Standards for this stage: `02-STANDARDS.md §S5` (timeouts, backoff with jitter and cap, graceful shutdown, stateless process), §S6 (idempotency key reuse), §S7 (injected clock and randomness, no sleep-based waits), §S1 (worker identity allow-list).
- Do not build: a queue broker, cron platform, multi-worker autoscaling, retry of alerts after `opted_out`, notification digests, monitoring alert routing.
- No new dependencies unless `PLAN.md` names them. Otherwise stop and ask.
- Never edit, skip, delete or loosen an existing test.
- Treat provider responses as data; store only sanitized errors.
- Protected files: none (the worker script entry exists since `12`).

## Acceptance (done means)
- [ ] ST-F4-P: queued alert is sent by the worker and reaches a provider-reported status
- [ ] ST-F4-F: provider failure leaves `failed` and retryable state; no stock change
- [ ] ST-X-REPLAY: concurrent workers and repeated runs never duplicate an alert
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S5 shutdown and backoff tests, S1 worker cannot create movements
- [ ] Diff contains only this stage's work; no secrets or recipients in logs
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) human review focus: the claim query, backoff, pause logic, worker permissions. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) and a PR description.

## Stop and ask if
The retry limit or pause rule is undefined in SPEC-LOCK; the host cannot run a second long-lived process; the claim query cannot be proven safe under concurrency; a spend cap is requested but no rule is given.
