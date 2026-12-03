# Product requirements — StockPulse

Status: proposed for client confirmation. Budget envelope: ₹31,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Small warehouses track stock in spreadsheets and discover low inventory after a stockout. The buyer is one warehouse operator; the buyer pays the studio **₹31,000** and pays notification-provider, hosting and message fees directly. Today the operator types SKU/barcode into a sheet, adjusts quantities and checks reorder levels manually. The job is to maintain up to 500 SKUs, accept keyboard-scanner barcode input, record atomic stock in/out with an immutable movement log, show a reorder list and send one low-stock notification channel. The buyer can show current stock, an auditable movement trail and a timely reorder list.

## Users and intended result

- **Warehouse operator:** the only human role. Manages SKUs, scans barcodes, records stock in/out/corrections, configures reorder thresholds and notification destination.
- **Worker/service:** computes stock projections/reorder list and sends approved low-stock notifications; cannot create movements, change SKUs/thresholds or correct the log.
- **Notification recipient:** receives the approved alert only; no app access.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Maintain up to 500 SKUs with unique SKU/barcode, units and reorder thresholds.
2. **F2:** Scan supported barcodes through keyboard-wedge input with approved focus/terminator and unknown-code handling.
3. **F3:** Record atomic stock in/out with positive quantities, before/after values and an immutable movement log; corrections are linked new entries.
4. **F4:** Show a reorder list and send one idempotent low-stock notification per SKU/threshold episode with provider status.

## Main user journey

The operator creates SKUs and scans a barcode. A validated in/out movement commits atomically with the stock projection and immutable log. Threshold evaluation updates the reorder list and sends one alert when the approved episode triggers. Corrections are new entries, provider status never changes stock and duplicate alerts are prevented.

Domain lifecycle proposal: `recorded → validated → committed → low_stock_alerted`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove the 500-SKU boundary, scanner behavior, concurrent in/out atomicity, negative-stock rule, immutable corrections and threshold/alert deduplication.
- Prove worker/anonymous cannot create movements or change thresholds and committed log rows cannot be edited/deleted.
- No Amazon/Flipkart sync, multiple warehouses, purchase accounting or hardware supply claim. Agree numeric targets using representative SKUs/movements before acceptance.

## Dependencies and launch constraints

- The client supplies barcode/SKU format, movement reasons/corrections, negative-stock rule, reorder threshold, notification provider/deduplication and scanner behavior (`PILOT_SPEC.md` §3).
- One warehouse, one operator, up to 500 SKUs, keyboard-wedge scanner input, one notification channel/template and one production environment.
- No Amazon/Flipkart inventory sync, multiple warehouses, purchase accounting or hardware supply.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged operator access, transactional stock/movement writes, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable scanner/stock screens. Baseline workload is one warehouse/500 SKUs, not an inventory network. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. ST-01 through ST-06 are unresolved build/acceptance blockers; ST-07 is a commercial gate.
