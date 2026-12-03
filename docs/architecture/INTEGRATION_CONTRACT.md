# Integration contract — Low-stock notification provider (StockPulse)

Status: **proposed; provider, destination and sandbox/live access not yet confirmed**. Owner: Client warehouse operator + Studio lead. Close ST-05 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved WhatsApp/SMS/email/Telegram provider; outbound low-stock alerts and inbound delivery status where supported. No stock writes by the provider. |
| Sandbox vs live | Provider test mode and synthetic SKUs/recipients first; live only after client approval. |
| Credentials / scopes | Server-side secret reference with minimum send/status scopes; rotate at handover. |
| Webhook/callback | Verify delivery webhook signature where supported, validate provider reference and persist before acknowledging. |
| Idempotency | Unique SKU + threshold episode + rule version + template version key; retry/callback cannot send a duplicate alert. |
| Failure / timeout | Invalid destination, denied template, timeout or rate limit leaves `failed` with sanitized retry state and no false sent/delivered. |
| Retry | Bounded backoff for transient failures; permanent failures stop for operator review. Manual retry reuses the same key. |
| Consent | Send only to the approved destination/recipient; opt-out suppresses future sends where applicable and is recorded. |
| Data limits | Message contains only approved SKU/name/stock/threshold fields; logs and exports exclude provider secrets and unnecessary data. |
