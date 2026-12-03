# ADR-001 — Next.js full-stack application with notification worker

- **Status:** Accepted
- **Context:** StockPulse needs one warehouse UI for SKU/barcode, atomic stock movements and reorder alerts for up to 500 SKUs. Marketplace sync and purchase accounting are excluded.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a bounded low-stock notification worker. Treat keyboard-wedge scanner input as text in the browser; no scanner hardware service or native app.
- **Consequences:** One deployment fits ₹31,000. The client must approve hosting, scanner behavior and notification provider. Multi-warehouse, marketplace sync or purchase accounting requires a new ADR and scope/price review.
