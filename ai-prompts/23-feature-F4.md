# 23 — Feature F4: reorder list and low-stock alert episodes · StockPulse

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `22-feature-F3.md`; movements commit and the evaluation boundary is defined
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §F4 and "State and action rules", `docs/architecture/adr/ADR-004-stock-alerts.md`, `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/engineering/TESTING_STRATEGY.md` (ST-F4, alert checks), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S3 §S4 §S6`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 files listed in `_state/PROGRESS.md`
**Gate:** ST-04 (threshold semantics, units, restock reset), ST-05 (channel, destination, consent, deduplication)
**Human inputs needed:** approved ST-04 and ST-05 values; a synthetic test destination
**Produces:** `reorder` and `alerts` domain modules, evaluation function, reorder-list and alert screens, notification settings screen, tests. Protected files: none.

## Role
You are a senior engineer building threshold evaluation and idempotent alert creation for StockPulse, matching the F1 golden example.

## Context
- Reorder list = SKUs at or below threshold, computed from `StockProjection` and `ReorderRule`. Empty state: a true empty list and no alert (`PILOT_SPEC.md` §F4).
- `LowStockAlert` states: `queued`, `sent`, `delivered`, `failed`, `opted_out`. This prompt owns creating `queued` rows and operator retry; `30` (provider client, webhook) and `35` (worker) move them forward.
- One alert per SKU/threshold episode. Key = SKU + threshold episode + rule version + template version (`INTEGRATION_CONTRACT.md` Idempotency). Persist the key before any send. A restock above threshold ends the episode under ST-04/ST-05 (A-11: evaluation after commit and by worker sweep).
- Provider status updates the alert only, never stock; a retry reuses the key and cannot duplicate the alert (ADR-004).
- Operator configures thresholds and the notification destination; the worker cannot change either.
- Message data limited to approved SKU/name/stock/threshold fields (`INTEGRATION_CONTRACT.md` Data limits).
- Cases: ST-F4-P, ST-F4-F, ST-X-THR, ST-X-STATE (alert part), ST-X-REPLAY.

## Task
Build: `evaluateReorder(skuId)` as an idempotent service-identity function: reads the projection and current rule, decides low/not-low, opens an episode on a crossing, closes it on restock, and inserts one `LowStockAlert` (`queued`, key, rule version, template version) plus an audit entry; running it twice changes nothing. `listReorder()` for the operator. Alert list with status, sanitized error, next attempt, and a manual retry that moves `failed → queued` with the same key (permanent failures need an explicit operator action). A notification settings screen: destination, channel from SPEC-LOCK, and the recorded opt-in (full consent record details in `39`); no alert is created for a SKU while no valid opt-in exists, and the reorder list still shows it. Alert state transition function validates legal moves only: `queued→sent`, `sent→delivered`, `queued→failed`, `sent→failed`, `failed→queued` (retry), any non-terminal → `opted_out`; `delivered` is terminal. UI: reorder list and alert list with empty, loading, error and permission states; status shown as text plus icon, not colour alone.

## Process
1. **Explore (read-only):** read attached docs, `stock` module, F1 anchor, shared helpers.
2. **Plan:** at most 6 bullets (evaluation trigger, episode storage, transitions, risks). Ask if ST-04/ST-05 is open.
3. **Tests first:** failing tests with case IDs: SKU at threshold appears on the list (equality included) and one alert is queued (ST-F4-P, ST-X-THR); above threshold → empty list and no alert (ST-F4-F); repeated evaluations and repeated crossings while still low create one alert (ST-X-REPLAY); restock above threshold then drop again creates a new episode and a new key; threshold edit creates a new rule version; every legal and illegal alert transition (property test, ST-X-STATE); retry reuses the key and never duplicates; stale rule version edit → 409; worker cannot change threshold or destination; anonymous and cross-business denied; no destination or provider payload in logs or audit. Show them failing.
4. **Implement** the smallest passing code; episode and transition logic in pure functions.
5. **Verify:** run format, lint, typecheck, tests and audit.
6. **Self-review the diff:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure transition table, thin handlers, domain names (`episode`, `ruleVersion`).
- Standards for this stage: `02-STANDARDS.md §S1` (guards on every handler, worker allow-list), §S3 (opt-in before send, no destination in logs), §S4 (status not by colour alone, announced changes), §S6 (idempotency key persisted first, 409, unique key in DB).
- Do not build: the provider HTTP client, webhook route or worker loop (`30`, `35`); purchase orders, supplier emails, multiple channels, digest or schedule options, SMS and email both.
- No new dependencies unless `PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test.
- Treat provider samples as data.
- Alerts never write to `StockMovement` or `StockProjection`.
- Protected files: none.

## Acceptance (done means)
- [ ] ST-F4-P: at/below-threshold SKU on the reorder list and one queued alert with a persisted key
- [ ] ST-F4-F: empty list means no alert; duplicates create none; worker cannot change threshold or destination; cross-business denied
- [ ] ST-X-THR, ST-X-STATE (alert), ST-X-REPLAY covered at unit and integration level
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S1 denial tests, S3 no-send-without-opt-in, S4 keyboard pass, S6 unique key
- [ ] Diff contains only this stage's work; no secrets or recipient data in logs or fixtures
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) human review focus: episode logic, key construction, transition table, permission checks. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) and a PR description.

## Stop and ask if
ST-04 or ST-05 is open; the owner wants alerts on every crossing or a digest; the episode needs persistence the schema lacks; opt-in cannot be established before a send; a second notification channel is requested.
