# Handover — StockPulse

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹31,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for SKU/barcode, atomic movements, reorder list and low-stock notification |
| Live/staging application and worker | Not deployed | HTTPS URL, warehouse operator access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Notification provider and credentials | Not configured | Client-owned channel/template/destination, test evidence and rotated secrets |
| Scanner/device configuration | Not configured | Keyboard-wedge/manual fallback, focus/terminator and device owner |
| Operational transfer | Not performed | Commands, worker/queue, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named warehouse operator/owner signatory and approval date |

## Product-specific artifacts to verify

- Up to 500 SKUs with approved SKU/barcode format/symbology/uniqueness and unknown-code handling.
- Keyboard-scanner focus/terminator and manual fallback evidence.
- Atomic in/out movements with immutable log, reasons/references/correction/reversal and negative-stock/quantity/concurrency guards.
- Reorder threshold semantics/units/restock reset and current reorder list.
- One low-stock notification with provider delivery/failure status and deduplication; retry evidence shows no duplicate alert and no stock change.
- Permission evidence: unauthorized users cannot adjust stock or access another warehouse; no marketplace/accounting sync claim.

## Open integration/compliance gates

- ST-01: SKU/barcode format, symbology, uniqueness and unknown-code handling — Client warehouse operator — **Open — blocker**.
- ST-02: movement reasons, references, correction/reversal and adjuster rights — Client warehouse operator — **Open — blocker**.
- ST-03: negative-stock rule, quantity precision and concurrent movement behavior — Client warehouse operator + Studio lead — **Open — blocker**.
- ST-04: reorder threshold semantics, units and restock reset — Client warehouse operator — **Open — blocker**.
- ST-05: notification channel/provider/template/destination, consent and deduplication — Client warehouse operator + provider — **Open — blocker**.
- ST-06: keyboard-scanner focus/terminator/manual fallback and representative fixtures/acceptance signatory — Client warehouse operator — **Open — blocker**.
- ST-07: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, SKU/movement/reorder/notification rule versions, synthetic fixtures, movement/alert samples and known limitations. Invite the client to its own hosting and notification provider rather than emailing passwords. Rotate temporary provider/session secrets and remove developer access only after the client verifies scanning, movements, reorder, notification and restore. Confirm SKU/barcode/movement/reorder/notification export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, provider test/live mode, SKU/movement/notification IDs, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed StockPulse one-warehouse stock/reorder pilot**. Do not call it built, marketplace-synced or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed inventory data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm SKU/barcode/movement/negative-stock/reorder/notification/scanner rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
