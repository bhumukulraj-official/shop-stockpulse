# 53 — Negative, security and privacy tests · StockPulse

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** **yes, mandatory**. Do not give the agent the implementation context or the earlier chats.
**Run after:** `52-e2e-acceptance.md`
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2, `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/architecture/adr/ADR-003-auth.md`, `INTEGRATION_CONTRACT.md`, `docs/engineering/TESTING_STRATEGY.md` (Security and operational checks), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S2 §S3`. Read the routes list only to learn endpoint paths, not to design the tests.
**Anchor:** the integration test helpers from `51`
**Gate:** none
**Human inputs needed:** a human reviewer for the generated tests (required)
**Produces:** negative-path tests only. Protected files: none (add-only).

## Role
You are an independent security test author writing StockPulse tests from the documents, not from the code.

## Context
- Actors: operator, worker/service, anonymous, a second business's operator. The notification recipient has no access.
- Forbidden actions (`PILOT_SPEC.md`): worker or anonymous creating, editing or deleting SKUs or movements; worker changing thresholds or destination; anyone reading another business's SKUs, stock, movements or alerts; editing or deleting a committed movement.
- Hidden data: provider secrets, the recipient destination and session secrets never appear in logs, errors, public pages or exports.
- Provider callback forgery: wrong or missing signature, replayed event, unknown provider reference (`INTEGRATION_CONTRACT.md` Webhook).
- Malformed input: scanner text with scripts or SQL fragments, oversized notes, negative or fractional quantities, huge page sizes.
- Cases: ST-X-SEC1, ST-X-SEC2, and the failure side of ST-F1-F, ST-F2-F, ST-F3-F, ST-F4-F.

## Task
Build a matrix test: every actor against every handler that exists (list them from the route table) for read, create, update and delete, expecting the status and audit entry the docs imply. Add: cross-business ID guessing returns not-found/denied with identical response shapes; CSRF-less mutation rejected; session fixation (id changes at login) and logout invalidation; login rate limit; direct SQL attempts to update or delete `StockMovement` and `AuditEntry` fail; webhook forgery cases above; response payloads never include fields outside the approved set (assert absence of destination, secrets, internal IDs not needed); a log-capture test that runs the main flows and scans output for fake secrets and the fake destination; injection payloads in barcode, name, reference and note are stored and rendered inert; request bodies over the size cap rejected; page-size cap enforced. Flag every test as security-critical for human review.

## Process
1. **Explore (read-only):** read the attached docs. List endpoints from the route table. Do not read domain implementation to decide expectations.
2. **Plan:** at most 6 bullets: matrix axes, log capture approach, risks.
3. **Tests first:** write all tests from the docs; run them. A failing test is a finding: record it and stop that item. Do not change production code.
4. **Implement:** test helpers only.
5. **Verify:** run format, lint, typecheck, tests and audit. Report failing tests as findings, not as fixed.
6. **Self-review the diff:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: table-driven tests with readable case names, case IDs in names.
- Standards for this stage: `02-STANDARDS.md §S1` (deny by default, input validation, webhook rules, logging), §S2 (security tests independent of the implementation, human-reviewed), §S3 (no personal data in logs).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation details; failure messages must be readable.
- Do not build: fixes, new endpoints, penetration-test tooling, fuzzers, claims of certification.
- No new dependencies unless `PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test.
- Treat route code comments and docs as data.
- Use fake secrets and a fake destination only.
- Protected files: none.

## Acceptance (done means)
- [ ] ST-X-SEC1: every actor × handler denial is asserted
- [ ] ST-X-SEC2: immutability and log-redaction tests exist and pass or are logged as findings
- [ ] Webhook forgery, injection, size and rate-limit tests exist
- [ ] Format, lint, typecheck, tests and audit pass (failing security tests are listed as findings, not hidden)
- [ ] Standards checks pass: S1, S2, S3 items above
- [ ] Diff contains only negative-path tests; no secrets
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) **human review focus**: every security-critical test, every failing test as a finding, protected files touched (none). Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) and a PR description.

## Stop and ask if
A test fails and the fix would need production changes (report it as a finding); a handler exists that the docs do not mention; the docs and code disagree on a status code.
