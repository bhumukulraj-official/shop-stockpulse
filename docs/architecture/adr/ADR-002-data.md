# ADR-002 — PostgreSQL with atomic movements and immutable log

- **Status:** Accepted
- **Context:** Concurrent stock in/out must not lose updates, committed movements must not be edited, and low-stock alerts must not duplicate.
- **Decision:** Use PostgreSQL for `SKU`, `StockMovement`, `StockProjection`, `ReorderRule`, `LowStockAlert`, `ProviderEvent` and `AuditEntry`. Enforce the 500-SKU limit, unique SKU/barcode, positive quantities and immutable committed movement rows. Update stock and append the movement in one transaction using row locks/version guards. Store before/after quantities and correction links; enforce unique alert idempotency keys.
- **Consequences:** Stock and movement history are consistent and auditable. The client must approve negative-stock/correction rules. Exact constraints/indexes are set after ST-01 to ST-05 close.
