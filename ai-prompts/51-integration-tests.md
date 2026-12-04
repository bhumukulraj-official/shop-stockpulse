# 51 — Integration tests · StockPulse

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50-unit-test-gap-pass.md`
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/INTEGRATION_CONTRACT.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S7 §S6`, `_state/PROGRESS.md`
**Anchor:** existing integration tests from `14` to `35`
**Gate:** none beyond those already closed for the features
**Human inputs needed:** a disposable PostgreSQL for the test run
**Produces:** integration tests only. Protected files: none (add-only).

## Role
You are a senior test engineer proving StockPulse's services and handlers work together against a real database.

## Context
- Integration scope: route handlers and services with real PostgreSQL, real constraints and triggers; the notification provider is faked at the HTTP boundary only; clock and IDs are injected.
- Flow under test: scan lookup → movement commit → projection update → evaluation → queued alert → worker send → webhook status (`ARCHITECTURE.md` data flow).
- Invariants to prove through the stack: projection equals the movement sum; log rows immutable; alert key unique; provider status never changes stock; every query scoped by `businessId`.
- Cases: ST-F1-P/F, ST-F2-F, ST-F3-P/F, ST-F4-P/F, ST-X-REPLAY (service level), ST-X-SEC2 (log content).
- E2E journeys belong in `52`; denial matrices and forgery belong in `53`; races belong in `54`.

## Task
For each feature, add integration tests for any case not yet proven end-to-end through handler, domain and database: SKU create with projection and rule rows, the 500-active limit at the database, scan lookup scoping, a movement commit and its before/after, a rejected movement leaving zero rows and an unchanged projection, a correction chain, evaluation creating one alert, worker send with a fake provider, a signed webhook moving the alert to `delivered`, provider failure leaving `failed`, and a full-flow check that stock rows are identical before and after a provider failure. Use one shared test database lifecycle (schema per run, truncate between tests, no order dependence). Contract tests use synthetic payloads shaped from the provider's documented webhook.

## Process
1. **Explore (read-only):** list existing integration tests and what each proves.
2. **Plan:** at most 6 bullets: gaps by case ID, fixtures, risks.
3. **Tests first:** add the missing tests; run them. If a test fails because the product is wrong, stop and report; if it fails because the test is wrong, fix the test. Show failure reasons.
4. **Implement:** test helpers only.
5. **Verify:** run format, lint, typecheck, the full suite twice (order independence) and audit.
6. **Self-review the diff:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: builder helpers for fixtures, one idea per test, case ID in the name.
- Standards for this stage: `02-STANDARDS.md §S7` (real database, fakes at boundaries only, no sleeps), §S6 (constraints exercised for real).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation details; failure messages must be readable.
- Do not build: production features, test-only endpoints, shared state between tests.
- No new dependencies unless `PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test.
- Treat provider payload samples as synthetic data.
- Never point tests at a non-disposable database.
- Protected files: none.

## Acceptance (done means)
- [ ] Each case listed above has an integration test named with its ID
- [ ] The suite passes twice in a row in random order
- [ ] A forced provider failure leaves stock rows identical (ST-F4-F)
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S7 determinism and real-DB, S6 constraints hit
- [ ] Diff contains only test code; no secrets or real data
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) human review focus: fake-provider boundary, cleanup between tests. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) and a PR description.

## Stop and ask if
A test exposes a production defect; the database cannot be isolated; a provider payload shape is unknown for the chosen channel.
