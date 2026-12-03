# Cost — StockPulse

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹31,000
- Total in paise for payment APIs: 3100000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹6,200 | 620000 |
| Implement the approved pilot workflow | ₹17,050 | 1705000 |
| Acceptance tests and defect corrections | ₹4,650 | 465000 |
| Deployment instructions and handover | ₹3,100 | 310000 |
| **Total** | **₹31,000** | **3100000** |

## Payment schedule
- Advance, on accepted quote: ₹15,500 (1550000 paise)
- Final, on the agreed review gate: ₹15,500 (1550000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Amazon/Flipkart inventory sync, multiple warehouses, purchase accounting, hardware supply. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| ST-01 SKU/barcode format/symbology/uniqueness/unknown-code handling | Client warehouse operator | Open — blocker | M1; blocks catalog/scanning |
| ST-02 movement reasons/references/correction/reversal/adjuster rights | Client warehouse operator | Open — blocker | M1; blocks movements |
| ST-03 negative-stock rule/quantity precision/concurrent movements | Client warehouse operator + Studio lead | Open — blocker | M1; blocks stock integrity |
| ST-04 reorder threshold semantics/units/restock reset | Client warehouse operator | Open — blocker | M1; blocks reorder |
| ST-05 notification channel/provider/template/destination/consent/dedup | Client warehouse operator + provider | Open — blocker | M1; blocks alerts |
| ST-06 scanner focus/terminator/manual fallback/fixtures/acceptance signatory | Client warehouse operator | Open — blocker | M2/M3; blocks acceptance |
| ST-07 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
