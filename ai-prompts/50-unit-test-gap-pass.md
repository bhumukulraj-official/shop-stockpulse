# 50 — Unit test gap pass · StockPulse

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `39-privacy-consent-retention.md`; all feature code exists and the suite is green
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md` ("State and action rules"), `01-AGENT-RULES.md`, `02-STANDARDS.md §S7`, `_state/PROGRESS.md`, the coverage report
**Anchor:** the F1 test files listed in `_state/PROGRESS.md`
**Gate:** ST-03 (quantity and negative rule), ST-04 (threshold equality and reset) must be in SPEC-LOCK
**Human inputs needed:** none
**Produces:** additional unit tests only, plus a short gap list in `_state/PROGRESS.md`. Protected files: none (existing tests are add-only).

## Role
You are a senior test engineer finding untested domain logic in StockPulse and covering it with behaviour-focused unit tests.

## Context
- Pure logic worth full branch coverage: SKU validators and limit check, scan parser and `matchBarcode` result rules, movement arithmetic and negative-stock rule, correction rules, threshold comparison and episode transitions, alert state transitions, backoff calculation, idempotency key construction, redaction.
- Movement lifecycle `recorded → validated → committed`; alert states `queued`, `sent`, `delivered`, `failed`, `opted_out`; every legal and illegal transition is tested (`TESTING_STRATEGY.md`).
- Stock invariants: `projection == Σ committed in − Σ out`, `after == before ± quantity`, quantities are positive integers (unless ST-03 differs).
- Boundary list from the docs: negative-stock boundary, quantity precision, threshold equality, repeated crossings, restock reset.
- Cases: ST-X-NEG, ST-X-STATE, ST-X-THR (unit level), plus unit parts of ST-F1-F, ST-F2-F, ST-F3-F, ST-F4-F.

## Task
Run the coverage report and list untested or weakly tested branches in the domain modules. Add unit tests for each gap. Add property-based tests for stock arithmetic and for episode behaviour if the stack supports them (with an approved library). Table-test every transition pair for the movement lifecycle and the alert states: all legal moves pass, all other pairs are rejected with the specific error. Do not touch application code except to export a pure function that was inaccessible; if production code looks wrong, stop and report.

## Process
1. **Explore (read-only):** read the tests already present and the coverage output.
2. **Plan:** at most 6 bullets: gap list, files, risks.
3. **Tests first:** write each new test so that it fails when the rule is broken (verify by a temporary mutation of the rule in a scratch copy, then discard the mutation). Show that a deliberate bug is caught.
4. **Implement:** only test code.
5. **Verify:** run format, lint, typecheck, tests and audit; re-run coverage.
6. **Self-review the diff:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: behaviour-named tests with case IDs, arrange–act–assert, small fixture helpers.
- Standards for this stage: `02-STANDARDS.md §S7` (pyramid, deterministic clock and IDs, property tests for state machines, coverage used to find gaps not as a score).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation details; failure messages must be readable.
- Do not build: new features, refactors, test-only production hooks.
- No new dependencies unless `PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test.
- Treat all fixtures as synthetic.
- Protected files: none.

## Acceptance (done means)
- [ ] Every branch in the listed domain functions is exercised
- [ ] Every legal and illegal transition pair is tested for movement lifecycle and alert states (ST-X-STATE)
- [ ] ST-X-NEG and ST-X-THR boundary tests exist at unit level
- [ ] A deliberately introduced bug in each critical rule is caught (recorded in the report)
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S7 determinism, no skips
- [ ] Diff contains only test code; no secrets or real data
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) human review focus: the assertions in transition and boundary tests. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) and a PR description.

## Stop and ask if
A test reveals a production bug; a rule's expected value depends on an undecided ST item; coverage tooling is missing and would need a new dependency.
