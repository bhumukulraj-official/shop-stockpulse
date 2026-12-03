# Deployment, integrations and operations — StockPulse

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, notification provider, database or production URL exists yet. Runtime: one Next.js full-stack application with a bounded low-stock notification worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private stock/notification export storage if used.
- One approved notification channel/provider/template/destination (ST-05). One keyboard-wedge scanner or manual code-entry fallback on the warehouse device.
- Client warehouse operator supplies SKU/barcode format/symbology/uniqueness/unknown-code handling (ST-01), movement reasons/references/correction/reversal/adjuster rights (ST-02), negative-stock rule/quantity precision/concurrent movement behavior (ST-03), reorder threshold semantics/units/restock reset (ST-04), notification consent/deduplication (ST-05), scanner focus/terminator/manual fallback, representative fixtures and acceptance signatory.
- The client pays notification-provider, hosting and message fees directly. No marketplace sync, multi-warehouse, purchase accounting or scanner-hardware service is required.

## Provider-specific readiness

Close ST-01 to ST-06 before activation. Verify `../architecture/INTEGRATION_CONTRACT.md` in provider test mode: approved channel/template/destination, low-stock notification, delivery status and deduplication. Test keyboard-scanner input and atomic concurrent stock movements. A notification failure must remain visible and must not change stock or fabricate delivery.

## Environment separation

Use separate synthetic development, staging and production warehouses, databases, scanners and notification destinations. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and warehouse operator session.
- `SKU_LIMIT=500`, `SKU_BARCODE_FORMAT`, `BARCODE_SYMBOLOGY`, `BARCODE_UNIQUENESS_RULE`, `UNKNOWN_CODE_POLICY` — catalog/scanner behavior.
- `MOVEMENT_REASONS`, `MOVEMENT_REFERENCE_RULE`, `STOCK_CORRECTION_RULE`, `STOCK_REVERSAL_RULE`, `STOCK_ADJUSTER_ROLES` — immutable movement/audit.
- `NEGATIVE_STOCK_POLICY`, `QUANTITY_PRECISION`, `CONCURRENT_MOVEMENT_RULE` — atomic stock guards.
- `REORDER_THRESHOLD_RULE`, `REORDER_UNITS`, `RESTOCK_RESET_RULE` — reorder projection.
- `NOTIFICATION_PROVIDER`, `NOTIFICATION_API_BASE_URL`, `NOTIFICATION_API_KEY`, `NOTIFICATION_CHANNEL`, `NOTIFICATION_TEMPLATE_ID`, `NOTIFICATION_DESTINATION`, `NOTIFICATION_WEBHOOK_SECRET`, `NOTIFICATION_DEDUP_RULE`, `NOTIFICATION_MAX_ATTEMPTS` — approved alert path.
- `SCANNER_FOCUS_MODE`, `SCANNER_TERMINATOR`, `MANUAL_CODE_FALLBACK`, `STOCK_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — scanner, retention and sanitized logging.

Never commit real inventory/movement data, scanner input with sensitive codes, notification keys or session secrets. Use synthetic SKUs until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private export storage if used. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed notification worker with `npm run worker`. Configure the notification test webhook with signature verification where supported. Run F1–F4 smoke and failure cases: unknown barcode, invalid movement/reversal, negative stock, concurrent movements, reorder reset and duplicate/failed notification.
4. Verify up to 500 SKUs, keyboard-scanner/manual input, atomic in/out movements with immutable log, stock projection/reorder list and one low-stock notification with provider status. Replay movements/notifications and confirm no duplicate movement/alert; confirm negative-stock policy and no marketplace/accounting call.
5. Deploy production only after client approval. Record version, migration, SKU/movement/reorder/template versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client warehouse operator/technical contact owns database/export backups, notification account recovery and SKU/movement/notification retention. Proposed baseline until ST-06 closes: daily encrypted PostgreSQL and private-export backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. SKU/barcode/movement/reorder/notification retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe scanner/unknown-code rates, movement/atomicity errors, negative-stock attempts, reorder evaluation errors, notification failures/old jobs, database health and backup age. Alert through one client-approved channel without inventory payloads or secrets. Track notification/hosting usage against the approved cap and pause sends on repeated permanent failure or budget exhaustion.

## Minimal incident runbook

- **Notification outage/expired credential:** pause sends, preserve queued alerts, rotate/re-authorize and replay idempotently; verify no duplicate notification and no stock change.
- **Incorrect stock movement/projection:** pause affected movements/alerts, preserve immutable movement evidence, obtain operator correction via approved reversal and reconcile stock before resuming.
- **Inventory/data exposure:** revoke affected sessions/exports/provider keys, stop public sharing, preserve sanitized evidence and notify the warehouse operator under the approved response process.
- **Bad deploy/migration:** stop worker/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
