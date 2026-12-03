# Testing and acceptance — StockPulse

Status: **cases defined; execution not yet recorded**. Use synthetic SKUs/barcodes, concurrent movement fixtures and notification test mode. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| ST-F1-P / ST-F1-F | SKU catalog | **Pass:** the operator creates a valid SKU/barcode/threshold and sees the stock projection; the 500-SKU limit holds. | **Fail:** duplicate SKU/barcode, the 501st active SKU or invalid threshold leaves the catalog unchanged; worker/anonymous cannot edit; cross-warehouse access is denied. |
| ST-F2-P / ST-F2-F | Keyboard scanner | **Pass:** a configured keyboard-wedge scan matches the correct SKU and opens the movement form with the approved terminator behavior. | **Fail:** unknown/ambiguous barcode shows no-match and creates no movement; worker/anonymous cannot scan into a movement; cross-warehouse SKUs are denied. |
| ST-F3-P / ST-F3-F | Atomic movements/log | **Pass:** valid in/out commits atomically with before/after quantities and an immutable movement record. | **Fail:** invalid quantity/reason, disallowed negative stock or stale version leaves stock unchanged; committed rows cannot be edited/deleted; corrections are linked new entries; worker/anonymous cannot create/alter. |
| ST-F4-P / ST-F4-F | Reorder/low-stock alert | **Pass:** a SKU at/below threshold appears on the reorder list and one approved notification is sent with provider status. | **Fail:** no low-stock SKU is a true empty list/no alert; provider failure leaves failed/retryable state; duplicate threshold crossings/retries create no duplicate alert; worker cannot change thresholds/destination; cross-warehouse access is denied. |

## Concurrency, correction and alert checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including correction/reversal, restock reset and provider failure.
- Run concurrent in/out movements on the same SKU and confirm no lost update and correct before/after values.
- Test negative-stock boundary, quantity precision, threshold equality, repeated crossings and restock reset.
- Replay alert requests and provider callbacks; confirm one alert per SKU/threshold episode.

## Security and operational checks

- Anonymous/cross-warehouse users cannot read SKUs, stock, movements or alerts; worker cannot create movements or change thresholds.
- Movement logs are immutable and attributable; provider secrets and recipient data are absent from logs/public pages.
- Staging smoke, backup restore and one representative SKU/scan/movement/reorder/alert verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, cross-warehouse access, stock-integrity, immutable-log or duplicate-alert defect is accepted. The warehouse operator approves F1–F4, barcode/movement/negative-stock/threshold/notification rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Stock evidence | SKU/movement/reason, before/after quantities and concurrency/correction result |
| Reorder/alert evidence | Threshold episode/rule, idempotency key and provider status |
| Handover | Accepted limitations, retention owner and client signatory |
