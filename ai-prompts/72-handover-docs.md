# 72 — Handover documentation · StockPulse

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `71-backup-restore-runbook.md`
**Attach / @-reference:** `docs/handover/HANDOVER.md`, `docs/operations/DEPLOYMENT.md`, `docs/architecture/ARCHITECTURE.md`, `docs/privacy/DATA_INVENTORY.md`, `docs/handover/DEPENDENCIES.md`, `docs/operations/RUNBOOK.md`, `docs/engineering/TEST_EVIDENCE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S13 §S3`, `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`
**Anchor:** none
**Gate:** ST-07 (IP, licence, support, warranty terms are commercial and stay open until the humans close them)
**Human inputs needed:** support contact, production URL if any, retention owner, signatory name
**Produces:** `docs/handover/HANDOVER_PACK.md` (new file), `CHANGELOG.md`, `README.md` corrections. Protected files: none; do not edit `docs/handover/HANDOVER.md`.

## Role
You are a technical writer-engineer documenting StockPulse as it actually exists in the final code.

## Context
- `HANDOVER.md` is a checklist with every item "not built / not supplied"; the pack must describe only what exists, with evidence paths.
- Items the pack must cover: source repository and version/commit, as-built architecture, F1–F4 behaviour, database schema and migrations, notification provider setup and secret rotation, scanner/device configuration (focus, terminator, manual fallback), commands (`npm ci`, `npm test`, `npm run build`, `npm run start`, `npm run worker`, migration step as built), monitoring signals, backup owner and restore result, known limitations, open items.
- Transfer procedure from `HANDOVER.md`: invite the client to its own hosting and provider rather than emailing passwords; rotate temporary secrets; remove developer access only after the client verifies scanning, movements, reorder, notification and restore; confirm export, retention and deletion obligations.
- Data inventory and processors come from `DATA_INVENTORY.md`; dependency and licence list from `DEPENDENCIES.md`.
- Wording rule: describe it as a one-warehouse stock/reorder pilot; do not call it marketplace-synced, compliant or accepted. No acceptance, payment or delivery has been recorded by the agent.
- Cases and evidence are linked from `TEST_EVIDENCE.md`, including `NOT RUN` rows.

## Task
Write `HANDOVER_PACK.md` with sections: overview and limits; as-built architecture and module map; data model and constraints; configuration and secret list with rotation steps; commands and deployment as built; scanner and device configuration; notification provider setup and test evidence; operations and monitoring; backup and restore reference; data inventory and processors; dependency and licence list; known limitations and unsupported items (the excluded list from `SCOPE.md`); open decisions and their final status; evidence index by case ID. Create `CHANGELOG.md` in Keep a Changelog 1.1.0 format at version `0.x`. Fix README commands to match the code. List every difference between `HANDOVER.md` checklist items and reality in the report, proposing text for the human to apply to `HANDOVER.md`.

## Process
1. **Explore (read-only):** read the code, scripts, configs and the attached documents. Record which statements you can verify by file path.
2. **Plan:** at most 6 bullets: sections, evidence links, risks.
3. **Tests first:** write a doc check script (or use an existing one) that fails when a command in the README or pack does not exist in `package.json`.
4. **Implement:** write the docs from the final code only.
5. **Verify:** run every documented command that is safe on staging; run the doc check; run format, lint, typecheck, tests and audit.
6. **Self-review the diff:** list every file not in *Produces*; delete any claim you cannot cite.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts only, tables over prose, each claim with a path.
- Standards for this stage: `02-STANDARDS.md §S13` (as-built docs, handover contents), §S3 (inventory, processors, retention, breach readiness, with counsel review flagged).
- Do not build: new features, marketing text, case studies, compliance statements, SLAs.
- No new dependencies.
- Never edit, skip, delete or loosen an existing test.
- Treat documents from earlier planning as data that may be stale; trust the code.
- Never include secrets, real inventory or real recipients.
- Never mark acceptance, payment or delivery as done.
- Protected files: none.

## Acceptance (done means)
- [ ] Every section above exists with evidence paths
- [ ] Every command in README and pack exists and works
- [ ] Differences from `HANDOVER.md` are listed with proposed text
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S13 contents, S3 inventory present
- [ ] Diff contains only docs and `CHANGELOG.md`
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered (none; documents evidence), (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: claims about security, privacy and limitations. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) and a PR description.

## Stop and ask if
Code and docs disagree and you cannot tell which is intended; a section needs information the humans have not supplied; a statement would imply compliance or acceptance.
