# ADR-004 — Transactional stock projection and episode-based low-stock alerts

- **Status:** Accepted
- **Context:** Stock movements can arrive concurrently, corrections must preserve history, and a SKU can cross the reorder threshold repeatedly around the boundary.
- **Decision:** Commit each movement and its stock projection update in one transaction with a row lock/version guard and the approved negative-stock rule. Never update/delete committed movements; corrections are linked reversing/adjusting entries. Evaluate the reorder threshold after commit and create one alert per SKU/threshold episode under ST-05. Persist an idempotency key before sending and verify provider status where available.
- **Consequences:** Stock cannot be silently corrupted and alerts are deduplicated. The client must close threshold/reset/notification rules. Automated purchase orders, multi-warehouse transfers or marketplace sync require new scope and review.
