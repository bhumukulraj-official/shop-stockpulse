# Pilot specification — StockPulse

Status: **Proposed for client confirmation**. Price: **₹31,000**. Buyer: small retailer / warehouse operator. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Small warehouses track stock in spreadsheets and discover low inventory after a stockout. The buyer is one warehouse operator; the buyer pays the studio **₹31,000** and pays notification-provider, hosting and message fees directly. Today the operator types SKU/barcode into a sheet, adjusts quantities and checks reorder levels manually. The job is to maintain up to 500 SKUs, accept keyboard-scanner barcode input, record atomic stock in/out with an immutable movement log, show a reorder list and send one low-stock notification channel. The buyer can show current stock, an auditable movement trail and a timely reorder list. Success means F1–F4 pass, concurrent movements cannot corrupt stock, negative stock follows the approved rule and low-stock alerts are deduplicated.

Current cost baseline to confirm before M1: active SKUs/movements per day, stock-count/reconciliation minutes, current spreadsheet/tool spend and stockout frequency. No numeric stockout, shrinkage or staff-time improvement is claimed.

### Constraints and assumptions

One warehouse, one operator, up to 500 SKUs, keyboard-wedge scanner input, one notification channel/template and one production environment. No Amazon/Flipkart inventory sync, multiple warehouses, purchase accounting or hardware supply. The client supplies barcode/SKU format, movement reasons/corrections, negative-stock rule, reorder threshold, notification provider/deduplication and scanner behavior.

## 2. FRD-level behavior

### Roles and permissions

- **Warehouse operator:** the only human role. Manages SKUs, scans barcodes, records stock in/out/corrections, configures reorder thresholds and notification destination.
- **Worker/service:** computes stock projections/reorder list and sends approved low-stock notifications; cannot create movements, change SKUs/thresholds or correct the log.
- **Notification recipient:** receives the approved alert only; no app access.
- **Anonymous/public:** no access to SKUs, stock, movements, reorder lists or notifications.

### F1 — Maintain up to 500 SKUs

- **Actor:** Warehouse operator.
- **Input:** SKU, barcode, name, unit, reorder threshold and optional active flag.
- **Output:** `SKU` with current stock projection and threshold/version.
- **Validation:** required unique SKU/barcode under ST-01, maximum 500 active SKUs, non-negative threshold and bounded names.
- **Empty state:** no SKUs shows an empty catalog and an add-SKU action.
- **Error state:** duplicate SKU/barcode, 501st active SKU or invalid threshold leaves the catalog unchanged and shows field errors.
- **Permission failure:** worker/anonymous cannot create/edit SKUs or read another warehouse's catalog.

### F2 — Scan barcode through keyboard scanner

- **Actor:** Operator.
- **Input:** keyboard-wedge barcode text ending with the configured terminator/Enter.
- **Output:** matched SKU and a stock movement form with barcode/SKU context.
- **Validation:** scanner input is treated as text, symbology/format under ST-01, exact SKU/barcode match and focus/terminator behavior under ST-06.
- **Empty state:** no scan shows the manual SKU search/entry action.
- **Error state:** unknown/ambiguous barcode shows a clear no-match state and creates no movement.
- **Permission failure:** worker/anonymous cannot scan into a movement or access another warehouse's SKUs.

### F3 — Record atomic stock in/out with immutable log

- **Actor:** Operator.
- **Input:** SKU, direction `in`/`out`, quantity, reason and optional reference/note.
- **Output:** `StockMovement` in `recorded → validated → committed` and updated stock projection with before/after quantities.
- **Validation:** positive integer quantity, valid reason, SKU active and negative-stock rule under ST-03; transaction locks/version guards prevent concurrent corruption.
- **Empty state:** no movements shows a true empty log and the scan/in/out action.
- **Error state:** invalid quantity/reason, negative stock disallowed or stale version leaves stock unchanged and shows a retryable error.
- **Permission failure:** worker/anonymous cannot create/edit/delete movements; cross-warehouse access is denied.

### F4 — Show reorder list and one low-stock notification

- **Actor:** Worker computes/sends; operator configures/reviews.
- **Input:** stock projection, reorder threshold, channel/template/destination, consent and idempotency key.
- **Output:** a computed reorder list from `StockProjection` and `ReorderRule`, plus `LowStockAlert` in `queued`, `sent`, `delivered`, `failed` or `opted_out`.
- **Validation:** only SKUs at/below the approved threshold, one alert per SKU/threshold episode under ST-05 and valid destination/template.
- **Empty state:** no low-stock SKUs shows a true empty reorder list and no alert.
- **Error state:** provider timeout/denial leaves `failed` with sanitized retry state and no false success.
- **Permission failure:** worker cannot change thresholds/destination; anonymous/cross-warehouse alert access is denied.

### State and action rules

`recorded → validated → committed → low_stock_alerted`

- Movement creation: `recorded`; validation checks SKU/quantity/reason/negative-stock rule; successful transaction: `validated → committed` with immutable before/after values.
- Corrections are new reversing/adjusting movements linked to the original under ST-02; committed movements are never edited/deleted.
- Stock projection is the sum/transactional result of committed movements. Concurrent in/out uses a lock/version guard and cannot lose an update.
- After commit, threshold evaluation runs. Crossing into low stock creates `low_stock_alerted` and one queued alert under ST-05; restocking resets the episode under ST-05.
- Provider status updates the alert only, not stock. Retry reuses the same idempotency key and cannot duplicate alerts.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| ST-01 | SKU/barcode format, symbology, uniqueness and unknown-code handling | Client warehouse operator | **Open — blocker** | M1; blocks F1/F2 |
| ST-02 | Movement reasons, references, correction/reversal and who may adjust | Client warehouse operator | **Open — blocker** | M1; blocks F3 |
| ST-03 | Negative-stock rule, quantity precision and concurrent movement behavior | Client warehouse operator + Studio lead | **Open — blocker** | M1; blocks F3 |
| ST-04 | Reorder threshold semantics, units and restock reset | Client warehouse operator | **Open — blocker** | M1; blocks F4 |
| ST-05 | Notification channel/provider/template/destination, consent and deduplication | Client warehouse operator + provider | **Open — blocker** | M1; blocks F4 |
| ST-06 | Keyboard-scanner focus/terminator/manual fallback and representative fixtures/acceptance signatory | Client warehouse operator | **Open — blocker** | M2/M3; blocks acceptance |
| ST-07 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved barcode, movement, negative-stock, threshold, notification and acceptance-owner items must be closed before a development prompt is treated as build-ready.
