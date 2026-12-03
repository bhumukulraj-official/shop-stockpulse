# Architecture — StockPulse

Status: proposed minimal design for the ₹31,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with a bounded low-stock notification worker.** Modules: operator identity/SKU catalog → keyboard-wedge barcode match → atomic stock movement/immutable log → stock projection/reorder evaluation → low-stock alert/provider status → audit. Every mutation passes server-side validation and warehouse-scope authorization. No marketplace sync, multi-warehouse, purchase accounting or scanner-hardware service exists.

Data flow: barcode/SKU → validated in/out movement → one transaction updates stock projection and appends immutable before/after log → threshold evaluation → idempotent alert. Movements are synchronous/transactional; notifications are queued/retryable. Provider failure leaves retryable state and never false success or stock changes.

## Conceptual data model and access

- `SKU(id,businessId,sku,barcode,name,unit,reorderThreshold,status,version)` — Operator read/write; Worker read. Unique SKU and barcode; maximum 500 active SKUs.
- `StockMovement(id,businessId,skuId,direction,quantity,reason,reference,beforeQuantity,afterQuantity,correctionOf,actor,committedAt)` — Operator read/create/correct via new entry; Worker read. Committed rows are immutable.
- `StockProjection(skuId,quantity,version,updatedAt)` — Operator/Worker read; service update in the same transaction as movement.
- `ReorderRule(id,skuId,version,threshold,resetRule,status)` — Operator read/write; Worker read.
- `LowStockAlert(id,skuId,thresholdEpisode,ruleVersion,idempotencyKey,providerReference,status,sanitizedError,nextAttemptAt)` — Operator read/retry; Worker create/update. Unique idempotency key.
- `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)` — Worker create; unique provider event ID.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact recipient/provider secrets.

All entities carry stable IDs, business scope and created/updated timestamps. Stock and movement append commit atomically with row locks/version guards. Corrections are linked new entries. Exact constraints/retention are implemented after ST-01 to ST-06 close.

## State flow and invariants

`recorded → validated → committed → low_stock_alerted`

- Movement creation: `recorded`; validation checks SKU/quantity/reason/negative-stock rule; successful transaction: `validated → committed` with immutable before/after values.
- Corrections are new reversing/adjusting movements linked to the original under ST-02; committed movements are never edited/deleted.
- Stock projection is the transactional result of committed movements. Concurrent in/out uses a lock/version guard and cannot lose an update.
- After commit, threshold evaluation runs. Crossing into low stock creates `low_stock_alerted` and one queued alert under ST-05; restocking resets the episode under ST-05.
- Provider status updates the alert only, not stock. Retry reuses the same idempotency key and cannot duplicate alerts.

Reject invalid transitions and stale versions. A failed movement/alert leaves the prior state unchanged and visible for retry.

## Security and privacy model

- Single-warehouse scope. Every SKU, movement, projection and alert query checks warehouse ownership; anonymous access is denied.
- Use one maintained operator auth mechanism with secure sessions. Worker may compute projections/reorder/send alerts but cannot create movements, change SKUs/thresholds or correct the log.
- Validate SKU/barcode, quantity/reason, negative-stock rule and threshold versions; parameterize database access. Use transactions for stock and movement writes.
- Record audit for SKU, movement, correction, threshold, alert and denied attempts. Keep provider/recipient secrets out of logs/public pages.
- Use synthetic SKUs/provider test mode until production approval. Agree retention/backup and offboarding before live inventory.

## Product-specific safety / design decisions

- Keyboard-wedge scanner input is text with approved focus/terminator behavior; no hardware service is required.
- Stock and immutable movement append commit atomically; concurrent updates cannot be lost.
- Committed movements are never edited/deleted; corrections are linked new entries.
- Low-stock alerts are one per SKU/threshold episode and never change stock.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
