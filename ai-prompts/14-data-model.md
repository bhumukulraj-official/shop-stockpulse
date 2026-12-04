# 14 — Data model · StockPulse

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `12-scaffold.md`, `13-ci-guardrails.md`; a PostgreSQL test database is reachable by the test harness
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (data model), `docs/architecture/adr/ADR-002-data.md`, `ADR-004-stock-alerts.md`, `docs/product/PILOT_SPEC.md` §2, `01-AGENT-RULES.md`, `02-STANDARDS.md §S6 §S1`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** ST-01 (uniqueness, lengths), ST-03 (negative stock, quantity type), ST-04 (reset rule fields), ST-05 (alert/consent fields, provider event)
**Human inputs needed:** approved SPEC-LOCK values for the gates above
**Produces:** schema, reversible migrations, DB constraints/triggers, indexes, synthetic seed script, migration tests. Protected files: new migrations only.

## Role
You are a senior PostgreSQL engineer who encodes StockPulse's invariants in the database as well as in code.

## Context
- Entities (`ARCHITECTURE.md`): `SKU(id,businessId,sku,barcode,name,unit,reorderThreshold,status,version)`, `StockMovement(id,businessId,skuId,direction,quantity,reason,reference,beforeQuantity,afterQuantity,correctionOf,actor,committedAt)`, `StockProjection(skuId,quantity,version,updatedAt)`, `ReorderRule(id,skuId,version,threshold,resetRule,status)`, `LowStockAlert(id,skuId,thresholdEpisode,ruleVersion,idempotencyKey,providerReference,status,sanitizedError,nextAttemptAt)`, `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)`, `AuditEntry(actor,action,resource,timestamp,outcome)`.
- ADR-002: enforce the 500-SKU limit, unique SKU/barcode, positive quantities, immutable committed movement rows, unique alert idempotency keys.
- Gap handling from SPEC-LOCK: threshold lives only on `ReorderRule` (A-05); limit counts active SKUs (A-07); a consent record table is added only if A-09 is approved; movement idempotency key (A-12).
- Alert statuses: `queued`, `sent`, `delivered`, `failed`, `opted_out` (`PILOT_SPEC.md` F4).
- Timestamps `timestamptz` UTC; quantities integers; public IDs opaque (`02-STANDARDS.md §S6`).
- Cases: ST-F1-P/F, ST-F3-F, ST-X-SEC2.

## Task
Create the schema and migrations with these database-level rules: every table carries `businessId` (or reaches it through a foreign key) plus created/updated timestamps; `UNIQUE(businessId, sku)` and `UNIQUE(businessId, barcode)` per ST-01; the 500-active-SKU limit enforced by a trigger or serialised check that holds under concurrent inserts and reactivations (G-18); `CHECK(quantity > 0)` and `CHECK(direction IN ('in','out'))` on movements; `afterQuantity = beforeQuantity ± quantity` as a check; `UNIQUE(businessId, movementIdempotencyKey)`; at most one correction per original (`UNIQUE` on `correctionOf` where not null); a trigger that rejects `UPDATE`, `DELETE` and `TRUNCATE` on `StockMovement` and on `AuditEntry`; projection `quantity >= 0` check only if ST-03 disallows negatives; `UNIQUE` on `LowStockAlert.idempotencyKey` and on `ProviderEvent(businessId, providerEventId)`; status values as constrained enums; indexes on every foreign key plus movement log by `(skuId, committedAt)`, SKU lookup by barcode and the alert claim query (`status`, `nextAttemptAt`). Add the worker DB role grants only if SPEC-LOCK A-04 is approved. Migrations are reversible except the immutability triggers, whose down-migration is documented. Seed script creates one synthetic business, one operator placeholder and a few `DEMO-` SKUs; it refuses to run when `NODE_ENV` is production.

## Process
1. **Explore (read-only):** read the attached docs and the scaffold. Find the existing database access pattern.
2. **Plan:** at most 6 bullets (tables, triggers, grants, risks). Ask on any open gate.
3. **Tests first:** write migration tests against a real disposable PostgreSQL: duplicate SKU, duplicate barcode, 501st active SKU (also two concurrent inserts at 499), zero or negative quantity, update/delete of a movement, double correction of one movement, duplicate alert key, duplicate provider event. Show them failing.
4. **Implement** the schema and migrations to pass.
5. **Verify:** run migrate up, down and up again, then format, lint, typecheck, tests and audit.
6. **Self-review the diff:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names for tables and columns, no generic `data` columns, migrations small and ordered.
- Standards for this stage: `02-STANDARDS.md §S6` (constraints, indexes, timestamps), §S1 (scope key on every table, parameterised access), §S5 (backward-compatible migrations).
- Do not build: multi-warehouse tables, supplier or purchase-order tables, marketplace sync tables, storage for exports, personal data beyond the operator account, destination and consent record.
- No new dependencies unless `PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test, and never edit an applied migration.
- Treat generated SQL as untrusted until you have read it. Seed data is synthetic only.
- Never store the recipient destination or provider payload in `AuditEntry`; store a redacted marker.
- Protected files: new migration files only.

## Acceptance (done means)
- [ ] ST-F1-F database part: duplicates and the 501st active SKU are rejected, including under concurrency
- [ ] ST-F3-F database part: non-positive quantity, bad arithmetic and any update/delete of a movement are rejected
- [ ] ST-X-SEC2 database part: `AuditEntry` cannot be altered
- [ ] Migration up/down/up works on an empty database
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S6 constraints and indexes, S1 scope key everywhere
- [ ] Diff contains only this stage's work; no secrets or real data
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) human review focus: triggers, constraints, grants, migrations. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) and a PR description.

## Stop and ask if
ST-01, ST-03, ST-04 or ST-05 is neither closed nor assumed; the ORM cannot express a trigger or lock and raw SQL would change `PLAN.md`; the host forbids a separate worker role; retention demands deleting movement rows.
