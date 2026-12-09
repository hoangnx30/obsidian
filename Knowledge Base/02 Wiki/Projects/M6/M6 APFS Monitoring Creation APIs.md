# M6 APFS Monitoring Creation APIs

## Verified source behavior (2026-10-13)

Two HTTP routes bypass `m6-functions/src/functions/core.js`:

- `POST /api/utils/upsert-data/`: payload `{db: "core", container: "apfs-monitoring", records: {...}}`, with one object or an array. `internal-dev/utils.js` enforces `assertInternalDevUser` and registers function-level authentication. `utils/internal/upsertDataUtil.js` generates missing IDs, strips Cosmos metadata, upserts documents, writes system Create/Update audits for this container, and refreshes Redis. It does not call APFS workflow startup or domain monitoring validation. Matching ID and partition key replace the entire document.
- `POST /api/apfs/monitoring/create/{projectNumber}`: `functions/apfs/apfs.js` validates M3 project milestones, the current year within effectivity/closing years, and financial-accounting entries with `apfsRequired === true`. `services/m3ProjectDataService.js` generates monitoring records and skips existing agency/project/fiscal-year keys. Records are persisted and cached; returned IDs are only newly created current-year records plus newly created records in optional `startAPFSWorkflowForYears`. The handler starts APFS workflows for those IDs and reports startup failures separately. This route does not accept an arbitrary monitoring record.

## Related

- [[M6 Upsert Data E2E]]
- [[M6 Internal Dev Caller Authorization Helpers]]
- [[M6 Project Workflows]]
