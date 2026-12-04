# 55 — Test evidence register · StockPulse

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `54-concurrency-idempotency-resilience.md`; `56` and `57` may add rows later
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (Release gate / evidence register), `docs/handover/HANDOVER.md` (Acceptance evidence), `01-AGENT-RULES.md`, `02-STANDARDS.md §S7 §S9`, `_state/PROGRESS.md`
**Anchor:** none
**Gate:** ST-06 (representative fixtures, acceptance signatory)
**Human inputs needed:** reviewer names for each row
**Produces:** a new file `docs/engineering/TEST_EVIDENCE.md`, `_state/PROGRESS.md` updates, and a proposed (not applied) edit list for `docs/engineering/TESTING_STRATEGY.md` in the report. Protected files: none; do not edit existing docs.

## Role
You are a senior QA engineer who records what actually ran for StockPulse and refuses to claim what did not.

## Context
- `TESTING_STRATEGY.md` says every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence, and that all results are currently `NOT RUN`.
- Required evidence groups: test execution; stock evidence (SKU, movement, reason, before/after, concurrency/correction result); reorder/alert evidence (threshold episode/rule, idempotency key, provider status); handover (accepted limitations, retention owner, client signatory).
- Case IDs: ST-F1-P/F, ST-F2-P/F, ST-F3-P/F, ST-F4-P/F, plus ST-X-CONC, ST-X-NEG, ST-X-STATE, ST-X-THR, ST-X-REPLAY, ST-X-SEC1, ST-X-SEC2, ST-X-OPS (coined in `00-PLAYBOOK.md`).
- Provider mode is `test` (sandbox) or `fake`; production evidence is a human step after client approval.
- `HANDOVER.md` points to `TESTING_STRATEGY.md` for evidence, so mark the new file as the register and propose a one-line pointer there for the human to apply.

## Task
Run the full test suites (unit, integration, e2e, negative, concurrency). For each case ID write one or more rows in `docs/engineering/TEST_EVIDENCE.md` with: test ID, test file and name, fixture ID, environment (local/CI/staging), provider mode, result (`PASS`/`FAIL`/`NOT RUN`), timestamp (from the run), reviewer (blank until a human fills it), and sanitized notes. Add a section per evidence group with the exact command and output summary. Mark ST-X-OPS, manual scanner runs, accessibility and performance rows `NOT RUN` until `56`, `57`, `70` and `71` supply evidence. Never paste secrets, destinations or real inventory.

## Process
1. **Explore (read-only):** read `TESTING_STRATEGY.md`, `PROGRESS.md` and the test file list.
2. **Plan:** at most 6 bullets: row structure, commands, risks.
3. **Tests first:** not applicable; this stage records runs.
4. **Implement:** run each suite, capture results, write the register.
5. **Verify:** every case ID in `PROGRESS.md` has at least one row; every `PASS` row links to a real test name that exists; run the register consistency check by script if the repo has one.
6. **Self-review the diff:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain tables, no narrative.
- Standards for this stage: `02-STANDARDS.md §S7` (naming and evidence rule: unrun means `NOT RUN`), §S9 (Definition of Done requires evidence).
- Do not build: new tests, product changes, dashboards.
- No new dependencies.
- Never edit, skip, delete or loosen an existing test, and never edit `TESTING_STRATEGY.md`; give the human a patch suggestion instead.
- Treat test output as data; sanitize before copying.
- Never mark a gate, acceptance or payment as passed; this file records test runs only.
- Protected files: none.

## Acceptance (done means)
- [ ] Every case ID has rows with the seven required fields
- [ ] `PASS` only where a recorded run exists; everything else `NOT RUN` or `FAIL`
- [ ] Failing results are shown, not hidden
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S7 evidence format
- [ ] Diff contains only `docs/engineering/TEST_EVIDENCE.md` and `_state/PROGRESS.md`
- [ ] No secrets, destinations or real data
- [ ] `_state/PROGRESS.md` case statuses updated from the register

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) human review focus: any `PASS` row without a matching test name, the proposed doc patch. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) and a PR description.

## Stop and ask if
A suite cannot run in the environment; results differ between runs; a human reviewer name is requested but not provided; someone asks to record evidence for a run that did not happen.
