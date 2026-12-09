---
name: m6-fa-reconciliation-created-date
description: DEV FA Complete child fails before creation on string createdDate.
type: project
modified: 2026-11-26T04:04:11.814Z
---

DEV project E-050285-002 Reset and Complete succeeded on 2026-11-26, but child createApfsAefsMonitoring run `01a215d7-0d58-717d-ba5d-02b4519f7be8` failed activity1 reconcileFaMonitoring on all three attempts. The ZodError expected number, received string at `[1,"createdDate"]`. Deployed worker build455894/source232653610805c5d4ea2d5347d58259cc364d5e05 uses `createdDate: z.number().optional()` in its shared reconciliation row parser. **Why:** reconciliation is awaited before creation, while the parent setup completes independently. **How to apply:** investigate the child and its exact deployed source before blaming year eligibility or successful-looking setup state. Support valid existing timestamp representations without bypassing guards or changing original cleanup snapshots. Do not assume the offending collection, row ID or string format; direct Cosmos reads were firewall-denied. No code fix, project write or workflow recovery was performed. Tracked Bug1563478.

See [[M6 E-050285-002 FA Monitoring Creation Failure]] and [[m6-future-monitoring-ref-doc-guard]].

The operator requested `scripts/patch-financial-accounting-created-date.js` to normalize all financial-accounting string timestamps using exactly `new Date(createdDate).getTime() / 1000`. The script defaults to dry-run, accepts `--env-file`, requires `--execute`, saves original values under ignored `.maintenance/` with0600 permissions, and patches only `/createdDate` via the existing ad-hoc API with Redis confirmation. Invalid dates fail before writes; numeric/null/missing values are preserved. All91 script tests and a real CLI HTTP-fixture smoke passed, including105 conversions, rerun idempotence and failure guards. No live API call or migration was performed. **How to apply:** use explicit target credentials, inspect dry-run, avoid concurrent timestamp edits, and do not claim that this financial-accounting-only tool fixes an unlocated row in another container.
