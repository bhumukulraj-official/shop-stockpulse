# PROGRESS · StockPulse

Build agents update this file at the end of each stage. Statuses: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`. Case status: `NOT RUN`, `PASS`, `FAIL`.

## Prompts

| Prompt | Status |
|---|---|
| 10-discovery-spec-lock | NOT STARTED |
| 11-plan | NOT STARTED |
| 12-scaffold | NOT STARTED |
| 13-ci-guardrails | NOT STARTED |
| 14-data-model | NOT STARTED |
| 15-auth-permissions | NOT STARTED |
| 16-cross-cutting-foundations | NOT STARTED |
| 20-feature-F1 | NOT STARTED |
| 21-feature-F2 | NOT STARTED |
| 22-feature-F3 | NOT STARTED |
| 23-feature-F4 | NOT STARTED |
| 30-integration-notification-provider | NOT STARTED |
| 35-background-work | NOT STARTED |
| 38-ui-states-and-a11y | NOT STARTED |
| 39-privacy-consent-retention | NOT STARTED |
| 50-unit-test-gap-pass | NOT STARTED |
| 51-integration-tests | NOT STARTED |
| 52-e2e-acceptance | NOT STARTED |
| 53-negative-security-privacy-tests | NOT STARTED |
| 54-concurrency-idempotency-resilience | NOT STARTED |
| 55-test-evidence-register | NOT STARTED |
| 56-accessibility-and-responsive-checks | NOT STARTED |
| 57-performance-smoke | NOT STARTED |
| 60-self-review-and-human-pass | NOT STARTED |
| 61-security-review | NOT STARTED |
| 62-independent-review | NOT STARTED |
| 63-supply-chain-and-license-audit | NOT STARTED |
| 70-deployment-staging | NOT STARTED |
| 71-backup-restore-runbook | NOT STARTED |
| 72-handover-docs | NOT STARTED |
| 73-release-gate-audit | NOT STARTED |

Skipped: 32, 33, 34, 36 (reasons in `00-PLAYBOOK.md`). Utilities 90–93 are run on demand and are not tracked here.

## Acceptance cases

`ST-F*` IDs come from `docs/engineering/TESTING_STRATEGY.md`. `ST-X-*` IDs are coined by this suite for the unnumbered checks in that file.

| Case | Owning prompts | Level | Status |
|---|---|---|---|
| ST-F1-P | 14, 20, 52 | unit + integration + e2e | NOT RUN |
| ST-F1-F | 14, 15, 20, 53 | unit + integration | NOT RUN |
| ST-F2-P | 21, 22, 52 | unit + e2e | NOT RUN |
| ST-F2-F | 21, 53 | unit + integration | NOT RUN |
| ST-F3-P | 22, 51, 52 | unit + integration + e2e | NOT RUN |
| ST-F3-F | 14, 22, 53, 54 | unit + integration | NOT RUN |
| ST-F4-P | 23, 30, 35, 52 | integration + e2e | NOT RUN |
| ST-F4-F | 23, 30, 35, 53, 54 | unit + integration | NOT RUN |
| ST-X-CONC | 22, 54 | integration | NOT RUN |
| ST-X-NEG | 22, 50 | unit + integration | NOT RUN |
| ST-X-STATE | 22, 23, 50 | unit (property) | NOT RUN |
| ST-X-THR | 23, 50 | unit + integration | NOT RUN |
| ST-X-REPLAY | 23, 30, 54 | integration | NOT RUN |
| ST-X-SEC1 | 15, 53 | integration | NOT RUN |
| ST-X-SEC2 | 14, 16, 53 | integration | NOT RUN |
| ST-X-OPS | 55, 70, 71, 73 | ops evidence | NOT RUN |

## Decisions and deviations

(empty — add one line per approved assumption, deviation or ADR, with date and approver)
