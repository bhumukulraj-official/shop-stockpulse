# 39 — Privacy, consent and retention · StockPulse

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `30-integration-notification-provider.md`, `35-background-work.md`
**Attach / @-reference:** `docs/architecture/INTEGRATION_CONTRACT.md` (Consent, Data limits), `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/operations/DEPLOYMENT.md` (retention, backups), `docs/handover/HANDOVER.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S3 §S1`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 files in `_state/PROGRESS.md`
**Gate:** ST-05 (consent), A-08 (retention), A-09 (consent record, if not approved the consent logic stays inside notification settings)
**Human inputs needed:** the client's notice text and grievance contact; owner-approved retention and backup values (`STOCK_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`); counsel review of consent wording
**Produces:** consent record handling, notice and withdrawal UI, retention job for recipient data and sanitized errors, data inventory draft. Protected files: new migration only if A-09 is approved.

## Role
You are a senior engineer adding the technical privacy hooks StockPulse needs for its recipient destination and operator account.

## Context
- Personal data here: operator login, the notification recipient's destination (phone, email or chat ID per ST-05), the actor on movements/audit. Stock quantities are business data (`02-STANDARDS.md §S3`).
- Contract: send only to the approved destination; opt-out suppresses future sends and is recorded; messages carry only approved SKU/name/stock/threshold fields; logs and exports exclude provider secrets and unnecessary data.
- `opted_out` exists as an alert state, but no consent entity exists in the data model (G-10); A-09 proposes one.
- Committed movements and audit entries are immutable and are not deleted in the pilot (A-08). Erasure and retention apply to recipient data and sanitized provider errors.
- The retention and backup schedule is a client written agreement; do not invent values (`DEPLOYMENT.md`).
- Compliance claims are out of scope; build hooks and flag legal review.
- Cases: ST-F4-F (opt-out and consent), ST-X-SEC2 (no recipient data in logs).

## Task
Build: a consent record per destination (who, purpose "low-stock alerts", channel, notice and template version, opted-in-at, withdrawn-at) created only by an explicit unticked-by-default action; a plain-language notice screen shown before opt-in that itemises the data, the purpose, how to withdraw and the grievance contact; a one-step withdrawal that stops sends and records the time; a remove-destination action that erases the stored destination while keeping a minimal tombstone (timestamp and consent version); a retention job that clears expired sanitized errors and withdrawn destinations by the approved schedule; a data-inventory draft file `docs/privacy/DATA_INVENTORY.md` listing each data item, purpose, storage, access, retention and processor (host, database host, notification provider). The redaction of the destination in logs and audit entries must hold for every new code path.

## Process
1. **Explore (read-only):** read the attached docs, F4 settings code and the logger redaction.
2. **Plan:** at most 6 bullets (tables, notice flow, job, risks). Stop if A-09 or retention is unapproved.
3. **Tests first:** failing tests: no send without a valid opt-in; opt-in requires an explicit action; withdrawal stops the next send and an already queued alert becomes `opted_out`; remove-destination erases the value and keeps a tombstone; retention job deletes only eligible rows and never touches `StockMovement` or `AuditEntry`; logs, audit and error responses contain no destination; the inventory file lists every personal field in the schema (a test compares column names).
4. **Implement** the smallest passing code.
5. **Verify:** run format, lint, typecheck, tests and audit.
6. **Self-review the diff:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain notice copy, short functions, no consent-management framework.
- Standards for this stage: `02-STANDARDS.md §S3` (notice, consent, withdrawal as easy as consent, retention, inventory), §S1 (no personal data in logs, access control on settings), §S4 (labelled opt-in control, no pre-ticked box).
- Do not build: marketing messages, multiple recipients, a rights-request portal, cookie banners, analytics, tracking, children's data handling.
- No new dependencies unless `PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test, and never delete or alter movement or audit rows.
- Treat legal text as the client's, not yours: use placeholders marked `[CLIENT TO CONFIRM]` and claim no compliance.
- Use synthetic destinations only.
- Protected files: only a new migration, and only with A-09 approved.

## Acceptance (done means)
- [ ] ST-F4-F consent part: no opt-in, no send; withdrawal suppresses and records `opted_out`
- [ ] ST-X-SEC2 recipient part: destination absent from logs, audit and errors
- [ ] Retention job tests prove stock and audit rows are untouched
- [ ] `docs/privacy/DATA_INVENTORY.md` matches the schema
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S3 notice, consent, withdrawal, retention, inventory
- [ ] Diff contains only this stage's work; no real personal data
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) human review focus: notice and consent copy, retention job queries, tombstone contents. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) and a PR description.

## Stop and ask if
Retention values are missing; counsel has not reviewed the consent wording; the chosen channel stores identifiers the inventory cannot describe; any rule would delete or alter a movement or audit row.
