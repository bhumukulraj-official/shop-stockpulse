# ADR-003 — Single-warehouse-operator authorization

- **Status:** Accepted
- **Context:** The pilot has one warehouse operator and no public stock lookup, supplier portal or multi-user approval workflow.
- **Decision:** Use one maintained operator authentication mechanism with secure sessions and warehouse-scoped authorization. Worker may compute projections/reorder/send alerts but cannot create movements, change SKUs/thresholds or correct the log. Every SKU, movement, reorder and alert query checks warehouse ownership; anonymous access is denied.
- **Consequences:** No public stock or multi-user access is built. The client must own offboarding. Multi-warehouse or role-based approvals need a new ADR and price.
