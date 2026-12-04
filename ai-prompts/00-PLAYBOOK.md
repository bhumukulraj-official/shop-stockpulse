# 00 — Playbook · StockPulse (human guide)

This folder is a self-contained prompt suite. Feed the prompts to a coding agent one at a time, in order. Each prompt assumes an agent with no memory of the others; state lives in `ai-prompts/_state/`. Nothing here needs files outside this repo.

## 1. Product, stack, gates

- **Product:** StockPulse, a one-warehouse stock manager for a small retailer/Amazon seller: up to 500 SKUs, keyboard-wedge barcode scanning, atomic stock in/out with an immutable movement log, a reorder list and one deduplicated low-stock notification channel. Budget ₹31,000 (bounded pilot, `docs/product/SCOPE.md`).
- **Stack (per `docs/architecture/adr/ADR-001`, `ADR-002`, `docs/operations/DEPLOYMENT.md`):** one Next.js full-stack app + a bounded notification worker (`npm run worker`) + PostgreSQL. Prisma, Node.js and npm appear only as *proposed* commands; auth library, hosting and language settings are recorded in `_state/SPEC-LOCK.md`.
- **Gates (`docs/product/SCOPE.md`):** **M1** scope feasibility (F1 inputs, sample data, access, provider sandbox success) · **M2** reviewable pilot (F1–F4 and failure handling on staging) · **M3** handover (acceptance tests, repo/export, deploy instructions, restore evidence, named signatory acceptance).

## 2. Run order

Numeric order, with **one exception: `16` runs before any `20+` prompt** (it already does numerically; do not start `20` without it). F4 (`23`) builds the reorder list, episode logic and alert rows; `30` then adds the real provider client and delivery webhook; `35` adds the worker that sends them. Use a fresh chat for every prompt.

| # | Prompt | Mode | Attach | Artifact | Checkpoint for the human |
|---|---|---|---|---|---|
| 10 | discovery-spec-lock | Plan (read-only) | all docs, 01, 02 | `_state/SPEC-LOCK.md` | Answer the owner questions; approve every `ASSUMPTION` |
| 11 | plan | Plan | docs, SPEC-LOCK | `_state/PLAN.md` | Approve PLAN.md before any code |
| 12 | scaffold | Plan→Agent | PLAN | repo tooling, README, first commit | Do lint/format/typecheck/test commands run? |
| 13 | ci-guardrails | Agent | PLAN | CI, CODEOWNERS, PR template | Read workflow files; enable branch protection (human) |
| 14 | data-model | Agent | ADR-002, ARCHITECTURE | schema, migrations, seed | Review constraints and triggers line by line |
| 15 | auth-permissions | Agent | ADR-003 | auth, sessions, role/scope guards | Review denial tests |
| 16 | cross-cutting-foundations | Agent | ARCHITECTURE | logger, errors, health, headers, helpers | Check log redaction output |
| 20 | feature-F1 | Plan→Agent | PILOT_SPEC F1 | SKU catalog (golden example) | Review closely: it is the style anchor |
| 21 | feature-F2 | Plan→Agent | F2, 20's files | scanner input + lookup | Test with a real scanner if ST-06 is closed |
| 22 | feature-F3 | Plan→Agent | F3, ADR-004 | atomic movements + log + corrections | Review the transaction and trigger |
| 23 | feature-F4 | Plan→Agent | F4, ADR-004 | reorder list, episodes, alert rows | Review episode and idempotency logic |
| 30 | integration-notification-provider | Plan→Agent | INTEGRATION_CONTRACT | client, webhook, status mapping | Provider sandbox keys supplied by you |
| 35 | background-work | Plan→Agent | DEPLOYMENT, ADR-004 | worker, retry/backoff | Review the claim/lock query |
| 38 | ui-states-and-a11y | Agent | WCAG, screens | state/a11y hardening | Click through every screen |
| 39 | privacy-consent-retention | Plan→Agent | contract, S3 | consent record, data inventory | Counsel reviews notice/consent text |
| 50 | unit-test-gap-pass | Agent | coverage report | unit tests | Spot-check assertions |
| 51 | integration-tests | Agent | TESTING_STRATEGY | real-DB tests | Review fakes at provider boundary only |
| 52 | e2e-acceptance | Agent | case IDs | critical journeys | Run once with a real scanner or manual fallback |
| 53 | negative-security-privacy-tests | Fresh, from docs | docs only | denial/forgery/redaction tests | **Fresh chat mandatory; human review mandatory** |
| 54 | concurrency-idempotency-resilience | Agent | PILOT_SPEC, ADR-004 | race/replay tests | Check determinism |
| 55 | test-evidence-register | Agent | all tests | `docs/engineering/TEST_EVIDENCE.md` | Reviewer name/signature per row |
| 56 | accessibility-and-responsive-checks | Agent | S4 | axe + keyboard evidence | Do the keyboard pass yourself |
| 57 | performance-smoke | Agent | S12 | query plans, smoke numbers | Read the numbers |
| 60 | self-review-and-human-pass | Read then fix | diff | cleaned diff | Read every file |
| 61 | security-review | Read-only | docs, S1 | findings with file:line | Triage findings |
| 62 | independent-review | Read-only, **fresh** | docs, code | ranked findings | Triage findings |
| 63 | supply-chain-and-license-audit | Agent | lockfile | dependency/licence table | Approve licences for client handover |
| 70 | deployment-staging | Agent (staging only) | DEPLOYMENT | staging release record | Supply staging credentials yourself |
| 71 | backup-restore-runbook | Agent | DEPLOYMENT | runbook + recorded restore drill | Witness the drill |
| 72 | handover-docs | Agent | final code | handover pack | Read for facts |
| 73 | release-gate-audit | Read-only | evidence | M1–M3 pass/fail | Decide gates yourself |
| 90–93 | bugfix, change-request, resume-context, dependency-update | as needed | — | — | — |

## 3. Traceability (case → prompts → level)

Cases `ST-F1…F4-P/F` come from `docs/engineering/TESTING_STRATEGY.md`. The `ST-X-*` IDs are **coined by this suite** for the unnumbered checks in that file's "Concurrency, correction and alert checks" and "Security and operational checks".

| Case | Proves | Owning prompts | Level |
|---|---|---|---|
| ST-F1-P | create valid SKU, projection visible, 500 limit holds | 14, 20, 52 | unit + integration + e2e |
| ST-F1-F | duplicate SKU/barcode, 501st, bad threshold; worker/anon/cross-warehouse denied | 14, 15, 20, 53 | unit + integration |
| ST-F2-P | wedge scan matches SKU and opens movement form | 21, 22, 52 | unit + e2e |
| ST-F2-F | unknown/ambiguous → no match, no movement; denials | 21, 53 | unit + integration |
| ST-F3-P | atomic in/out, before/after, immutable record | 22, 51, 52 | unit + integration + e2e |
| ST-F3-F | invalid qty/reason, negative stock, stale version; immutable; corrections linked; denials | 14, 22, 53, 54 | unit + integration |
| ST-F4-P | reorder list, one notification with provider status | 23, 30, 35, 52 | integration + e2e |
| ST-F4-F | empty list, provider failure, duplicates, worker/cross-warehouse denial | 23, 30, 35, 53, 54 | unit + integration |
| ST-X-CONC | concurrent in/out, no lost update | 22, 54 | integration |
| ST-X-NEG | negative boundary, quantity precision | 22, 50 | unit + integration |
| ST-X-STATE | every transition incl. correction, reset, provider failure | 22, 23, 50 | unit (property) |
| ST-X-THR | threshold equality, repeated crossing, restock reset | 23, 50 | unit + integration |
| ST-X-REPLAY | replayed alert requests/callbacks → one alert | 23, 30, 54 | integration |
| ST-X-SEC1 | anon/cross-warehouse reads denied; worker cannot create movements/change thresholds | 15, 53 | integration |
| ST-X-SEC2 | log immutable and attributable; no secrets/recipient data in logs/pages | 14, 16, 53 | integration |
| ST-X-OPS | staging smoke, restore drill, representative scan→movement→reorder→alert | 55, 70, 71, 73 | ops evidence |

## 4. Open-decision register

Run `10` first. The owner must answer before the gated prompts run (a labelled `ASSUMPTION` approved in `_state/SPEC-LOCK.md` also unblocks).

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| ST-01 | SKU/barcode format, symbology, uniqueness, unknown-code handling | Client operator | 14, 20, 21 |
| ST-02 | Movement reasons, references, correction/reversal, adjuster rights | Client operator | 15, 22 |
| ST-03 | Negative-stock rule, quantity precision, concurrent-movement behaviour | Client operator + Studio lead | 14, 22, 50, 54 |
| ST-04 | Threshold semantics, units, restock reset | Client operator | 14, 23, 50 |
| ST-05 | Channel, provider, template, destination, consent, deduplication | Client operator + provider | 23, 30, 35, 39 |
| ST-06 | Scanner focus/terminator/fallback, fixtures, acceptance signatory | Client operator | 21, 38, 52, 55, 56, 73 |
| ST-07 | Tax, revisions, warranty/support/cancellation/IP (commercial) | Studio lead + Client owner | 63, 72, 73, 91 |

## 5. Human-only tasks

Provider account, template approval and sandbox credentials · hosting and PostgreSQL provisioning · production credentials and DNS · scanner device setup and real scan fixtures · naming the acceptance signatory · legal review (section 10) · branch protection and reviewer assignment · production deploy and any live notification · client sign-off and payment confirmation (never infer money received from a screenshot).

## 6. Operating the agent safely

Run agents in a sandbox or dev container. No auto-accept for destructive commands. No production credentials, real inventory or real recipient data in any session. Keep `.env*` out of agent context (`.cursorignore`). Read every file in each diff before committing. Record the tool and model in the PR description (not in code).

## 7. Working rules

One stage per chat. Commit after each green stage. Use Plan mode for `10`, `11`, `91` and the review prompts. Run `53` and `62` in fresh chats. If an agent drifts, revert and refine the prompt instead of patching with follow-ups. Each agent updates `_state/PROGRESS.md`.

## 8. Skipped prompts

| Prompt | Reason |
|---|---|
| `32-payments` | No payments in the product; the studio's fee is outside the app (`docs/product/SCOPE.md`). |
| `33-files-and-storage` | No uploads, PDF or DOCX. Private export storage is "if used" in `DEPLOYMENT.md` with no export feature in F1–F4; `10` asks the owner and any export goes through `91`. |
| `34-llm-features` | No model calls anywhere in the docs. |
| `36-realtime-or-live-updates` | No realtime mechanism; movements are synchronous, alerts are polled/queued (`ARCHITECTURE.md`). |

## 9. Known doc gaps and standards conflicts

Gaps (full list with handling in `10-discovery-spec-lock.md`): `businessId` vs "warehouse" wording · threshold stored on both `SKU` and `ReorderRule` · where `low_stock_alerted` lives · "up to 500 SKUs" vs "500 active SKUs" · integer quantity vs open precision · env-var business rules and `STOCK_ADJUSTER_ROLES` vs one human role · no login method, operator provisioning or worker identity · retention days vs immutable log · provider webhook "where supported" · no consent entity · export storage "if used" · only 8 numbered cases · evidence-register location differs between docs.
Standards conflicts: login hardening, consent/withdrawal records and idempotency keys on movements go beyond the docs and are applied (baseline wins, flagged as assumptions); performance targets are checks, not sold SLAs.

## 10. Items for the client's counsel (not legal advice)

Whether and how DPDP duties apply to the recipient destination and operator account · notice and consent wording for the notification channel and withdrawal · provider terms and channel-specific registration or template rules · retention and backup schedule · breach-intimation process · tax, warranty, IP and licence terms (ST-07) · dependency licences against the handover terms.
