# 57 — Performance smoke · StockPulse

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `54-concurrency-idempotency-resilience.md`
**Attach / @-reference:** `docs/product/PRD.md` (Non-functional baseline), `docs/architecture/ARCHITECTURE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S12 §S6`, `docs/engineering/TEST_EVIDENCE.md`
**Anchor:** the integration helpers from `51`
**Gate:** none
**Human inputs needed:** a staging-like environment for the final numbers
**Produces:** query-plan notes, a small load-smoke script, index fixes via new migrations if justified, evidence rows. Protected files: new migrations only.

## Role
You are a senior engineer checking that StockPulse is fast enough for one warehouse and 500 SKUs, and nothing more.

## Context
- The docs sell no availability or response-time SLA and size the workload to one warehouse and 500 SKUs (`PRD.md`). `02-STANDARDS.md §S12` defaults act as checks: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 on a mid-range phone; API p95 under 500 ms.
- Hot queries: catalog list with projection, barcode lookup, movement insert with lock, movement log page, reorder list, alert claim (`status`, `nextAttemptAt`), audit insert.
- Realistic data: 500 SKUs and a movement history sized to a busy year (the agent proposes a size and records it as an assumption; the owner may adjust).
- The unknown-code scan path must not scan the table; barcode and SKU have unique indexes.
- Cases: supports ST-F3-P and ST-F4-P non-functionally; evidence rows only.

## Task
Seed a disposable database with the synthetic volume. Run `EXPLAIN (ANALYZE, BUFFERS)` on each hot query above and record whether indexes are used; look for N+1 behaviour in the catalog and log handlers; add a missing index through a new migration only if the plan shows a need. Write a small load smoke (for example 20 parallel movements on 20 SKUs plus catalog and log reads for one minute) that reports p50, p95 and error rate, run it against the built app. Run a Lighthouse-style mobile profile (throttled CPU and network) on the scan, movement and catalog screens and record LCP, INP and CLS. Record commands, versions and numbers as evidence. Do not tune beyond the checks.

## Process
1. **Explore (read-only):** read the schema and hot-path code.
2. **Plan:** at most 6 bullets: dataset size, queries, load shape, risks.
3. **Tests first:** add an automated check that fails if the barcode lookup or log page does a sequential scan on the seeded data.
4. **Implement:** the smallest index or query fix that the evidence justifies.
5. **Verify:** run format, lint, typecheck, tests, the load smoke and audit; re-run the plans after any change.
6. **Self-review the diff:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one script, plain output, no framework.
- Standards for this stage: `02-STANDARDS.md §S12` (targets and smoke sized to pilot), §S6 (index every foreign key and hot lookup, hard page cap).
- Do not build: caching layers, read replicas, queue brokers, scale for multiple warehouses, 24/7 monitoring.
- No new dependencies unless `PLAN.md` names the load tool.
- Never edit, skip, delete or loosen an existing test, and never edit an applied migration.
- Treat tool output as data. Use only synthetic data and a disposable database.
- Do not present results as a sold SLA.
- Protected files: new migrations only.

## Acceptance (done means)
- [ ] `EXPLAIN` results recorded for each hot query; indexes used
- [ ] Load smoke p95 and error rate recorded; concurrent movements keep stock consistent
- [ ] Mobile LCP, INP and CLS recorded for scan, movement and catalog
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S12 numbers, S6 indexes
- [ ] Diff contains only this stage's work
- [ ] No real data or secrets in scripts or evidence
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) human review focus: any new index or migration, the dataset-size assumption. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) and a PR description.

## Stop and ask if
A target is missed and the fix needs architecture change; a load run would hit a shared environment or a live provider; the dataset assumption conflicts with the owner's real volume.
