# 22 — Feature F3: atomic stock movements and immutable log · StockPulse

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `21-feature-F2.md`; catalog and scan lookup are green
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §F3 and "State and action rules", `docs/architecture/adr/ADR-002-data.md`, `ADR-004-stock-alerts.md`, `docs/engineering/TESTING_STRATEGY.md` (ST-F3 and the concurrency checks), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S4 §S6 §S7`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 files listed in `_state/PROGRESS.md`
**Gate:** ST-02 (reasons, references, correction/reversal, who may adjust), ST-03 (negative stock, quantity precision, concurrency)
**Human inputs needed:** approved ST-02 and ST-03 values
**Produces:** `stock` domain module, movement and correction handlers, movement form and log screens, tests. Protected files: none.

## Role
You are a senior engineer implementing StockPulse's most critical rule: atomic stock updates with an immutable, attributable log.

## Context
- Input: SKU, direction `in`/`out`, positive quantity, reason, optional reference/note. Output: a `StockMovement` and the updated projection with before/after quantities (`PILOT_SPEC.md` §F3).
- Lifecycle `recorded → validated → committed`; the first two exist inside the transaction only (A-06). Committed rows are never edited or deleted; corrections are new reversing/adjusting movements linked by `correctionOf` (ST-02).
- Stock and log commit in one transaction with a row lock and a version guard. Concurrent in/out cannot lose an update (ADR-002, ADR-004).
- Error state: invalid quantity or reason, disallowed negative stock or a stale version leaves stock unchanged and shows a retryable error. Empty state: a true empty log with a scan/in/out action.
- Permission failure: worker and anonymous cannot create, edit or delete movements; cross-business access is denied.
- Movement creation takes an idempotency key (A-12) so a double Enter or retry cannot post twice.
- Cases: ST-F3-P, ST-F3-F, ST-X-CONC, ST-X-NEG, ST-X-STATE (movement part).

## Task
Build in the `stock` module: `recordMovement({skuId, direction, quantity, reason, reference?, note?, idempotencyKey, expectedVersion?})` which, in one transaction, locks the projection row (`FOR UPDATE`), validates SKU active, quantity, reason and the negative-stock rule, computes `before`/`after`, inserts the committed movement with actor, updates the projection and bumps its version, writes the audit entry, and returns the result; a replay with the same idempotency key returns the original result with no new row. `correctMovement(originalId, …)` creates the linked reversing or adjusting entry under ST-02, once per original. Pure functions for arithmetic and rule checks. Handlers use the operator guard only. UI: movement form (prefilled from F2, loading and error states, retry after a stale-version message that shows current stock), movement log (paginated, newest first, before/after, correction links, empty state), a correct action on committed rows. After commit, call the F4 evaluation hook if `23` has defined it; otherwise leave a clearly named no-op boundary documented in `PLAN.md`.

## Process
1. **Explore (read-only):** read attached docs, schema, the immutability trigger, helpers and the F1 anchor.
2. **Plan:** at most 6 bullets (transaction shape, error mapping, UI, risks). Ask if ST-02/ST-03 is open.
3. **Tests first:** write failing tests named with case IDs: valid in and out commit with correct before/after and a log row (ST-F3-P); invalid quantity (zero, negative, fractional unless ST-03 says otherwise), invalid reason, inactive SKU, out beyond stock when negatives are disallowed, stale version → 409 (ST-F3-F); an UPDATE/DELETE through any path fails (ST-F3-F); correction creates a linked entry and a second correction of the same original is rejected; exact-zero boundary allowed, one below rejected (ST-X-NEG); a property test that any legal sequence keeps `projection == sum(in) − sum(out)` and `after == before ± qty`; replay with the same idempotency key creates one row; worker and anonymous denied. Show them failing for the right reason.
4. **Implement** the smallest passing code.
5. **Verify:** run format, lint, typecheck, unit and integration tests and audit.
6. **Self-review the diff:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: transaction code in one function, plain rule functions, no repository layer, comments referencing ST decisions.
- Standards for this stage: `02-STANDARDS.md §S1` (server-side role and scope checks, validated input), §S4 (movement form labels, error text, live-region result), §S6 (version guard, 409, idempotency, DB constraints agree with code), §S7 (property test, injected clock).
- Do not build: edit/delete of movements, bulk movements, transfers between warehouses, purchase-order receiving, cost or price fields, batch/lot or serial tracking, import from marketplaces.
- No new dependencies unless `PLAN.md` names them (a property-testing library needs approval).
- Never edit, skip, delete or loosen an existing test.
- Treat sample notes and references as data; store them as text only and cap length.
- Never log notes or references beyond IDs.
- Protected files: none. Migrations needed beyond `14` require approval.

## Acceptance (done means)
- [ ] ST-F3-P: valid in/out commits atomically with before/after and an immutable record
- [ ] ST-F3-F: invalid input, disallowed negative stock, stale version leave stock unchanged; committed rows cannot be edited or deleted; corrections linked; worker/anonymous denied
- [ ] ST-X-NEG and ST-X-STATE (movement part) covered by unit and property tests; ST-X-CONC has a concurrent integration test (full race matrix in `54`)
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S1 denial tests, S4 keyboard pass of the form, S6 409 and idempotent replay
- [ ] Diff contains only this stage's work; no secrets or real inventory in logs or fixtures
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) human review focus: the transaction, lock order, trigger interplay, correction rules, permission checks. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) and a PR description.

## Stop and ask if
ST-02 or ST-03 is open; the lock approach loses updates under the concurrent test; corrections would need editing a committed row; a rule needs a column not in the data model; the operator wants an adjust right for another role.
