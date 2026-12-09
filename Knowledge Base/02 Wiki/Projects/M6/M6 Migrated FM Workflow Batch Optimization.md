---
type: note
status: implemented
created: 2026-08-21
updated: 2026-09-10
tags:
  - m6
  - workflows
  - migration
  - performance
---

# M6 Migrated FM Workflow Batch Optimization

`startFmWorkflows` supports a targeted `projectNumber` path and an all-migrated-project path.
For the all path, selected workflow filtering prevents starting unselected workflows, but each
candidate project still passes through common per-project setup such as stage/status grouping,
FM team member resolution, and selected workflow existence checks.

For large all-project runs, reduce N+1 Cosmos/API calls by preloading batch-scoped data:

- Query existing `workflow:instance` rows once for the selected workflow codes and candidate
  project numbers, then index them in memory by `definition code + subject code + context filters`.
- For single per-project workflows such as `fm-reassessment`, preload only the selected code
  instead of all FM workflow families.
- Resolve FM team members only after the selected workflow and matrix allow task creation, or batch
  preload FM team data when running many projects.
- Keep per-item workflows such as FMC/FC/APFS/AEFS exact by preserving their context-filter keys.

This keeps idempotency behavior from [[M6 Project Workflows]] while avoiding repeated
`workflow:instance` lookups during migration backfills.

## Implementation

Implemented in `m6-functions` on 2026-08-21:

- `startWorkflowIfNotExists` accepts an optional preloaded instance lookup and still falls back to
  the previous per-workflow Cosmos query when no lookup is supplied.
- Batch `startFmWorkflows` runs preload selected workflow instance rows once per 100-project batch
  using selected workflow codes and project numbers.
- The in-memory lookup preserves item-level context filters, so per-item workflows such as
  `fmc-setup`, `fc-setup`, `fmap-monitoring`, `fmc`, and `fc` remain idempotent by item id.
- FM team member resolution now runs only when the selected workflow is allowed by the migration
  matrix for that project stage/status group.
- Preload failures are best-effort: the migration logs the failure and reverts to the original
  per-workflow lookup path instead of failing the whole batch.

## E2E Harness Rendering

The internal `start-fm-workflows` e2e screen can receive tens of thousands of `processed` rows.
The browser should keep the full response available but avoid rendering, logging, or stringifying
that full payload by default. The per-project result table uses 25-row client-side pagination and
searches only the projects where at least one selected workflow has `started` or `would-start`.
For per-item workflow families, that trigger check traverses their nested `results` arrays. Result
columns are also derived from the exact submitted workflow selection, so unchecked workflow
families are not rendered; shared setup and monitoring columns name only the selected concrete
codes. The raw JSON is stringified only when the raw-response panel is opened.

## Temporal FA Setup Backfill Tuning

For `fa-reporting-auditing-setup`-only migration runs, [[M6 Project Workflows]] should avoid
workflow-level retries because they restart the migration from the beginning and can duplicate work
after a late failure. The Temporal worker now uses activity-level retry around the FA setup batch
activity, so Cosmos timeouts retry the failed chunk rather than the whole migration.

The FA setup path uses 25-project chunks, a 5-second deterministic `sleep` between chunks, no
`maximumAttempts` limit on retryable activity failures, and a dedicated 90-second
`startToCloseTimeout` for `startFaReportingAuditingSetupWorkflowsForProjects`. General migration
activities keep the broader 5-minute `startToCloseTimeout`.

The all-project listing path intentionally remains on the existing `listMigratedProjectsPage`
query. To reduce dev Cosmos pressure without changing listing semantics, the workflow lists 100
projects per page, waits 5 seconds between listing pages, and gives the Cosmos page query a
30-second operation timeout with a page-specific debug label.

## Temporal Entry Input Contract

The internal-dev `start-fm-workflows` endpoint and the Temporal `runFmWorkflowMigration` workflow
serve the same migration purpose with different entry points. The endpoint should normalize and
pass the same input fields to Temporal: `source`, `projectNumbers`, `workflows`, `dryRun`,
`milestoneSource`, and `initiatedBy`. Legacy `projectNumber` remains an alias only when
`projectNumbers` is not supplied.

The synchronous Functions migration path must also mirror the Temporal activity start payload for
migrated `fa-reporting-auditing-setup` on `administration-active` projects by putting
`internal: true` at the root of the raw workflow start data. This keeps Project Task visibility and
notification suppression consistent no matter which migration entry point starts the workflow.

## Explicit Workflow Selection

The `start-fm-workflows` endpoint requires at least one explicit `workflows` code. A missing or
empty selection returns HTTP 400 instead of expanding to every workflow family. The internal e2e
harness therefore opens with no workflow checked, disables Start until the operator selects one,
and sends the exact checked-code array for both synchronous and Temporal migration runs. This
prevents an empty checkbox selection from accidentally starting all migrated workflows and keeps
the behavior aligned with [[M6 Project Workflows]].

The explicit-selection implementation was merged through [m6-functions PR 102028](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/102028).

## Actor Snapshot Preload

Migration batches must not resolve FM team members or Regional Focals through one request chain per
project. The synchronous Functions path loads active primary FM team rows once and reuses the
existing one-pass `reference/project` Regional Focal snapshot. The Temporal path similarly calls
one activity per actor snapshot, keeps both maps in deterministic workflow state, and passes only
the current project's actor IDs to general activities. The FA Setup optimized path receives maps
trimmed to its current 25-project activity batch so workflow history does not duplicate the entire
snapshot on every call.

When a Regional Focal is absent from the loaded snapshot, batch processing uses the existing
`system` fallback rather than invoking the live M3 resolver inside the project loop. Direct helper
callers that do not provide a snapshot retain their previous fallback behavior. This work is in
[m6-functions PR 102031](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/102031)
and [sovops-m6-default PR 102030](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/102030),
both targeting `dev`.

The Functions migration additionally combines raw `core/team` and `core/financing` queries into a
single M3 merged request. It builds Project Team Leader and financing-country maps locally, then
joins the country map to one local `reference/country` reviewer snapshot to derive each project's
FM Review Manager. PPRA, FMA, FA, FM Readiness, and FC/FMC monitoring receive those preloaded IDs
instead of querying M3 inside their project/workflow loops. The Temporal worker performs one raw
`core/team` request for its Project Team Leader map and passes a single `teamLeaderId` into each
project activity. The worker's earlier `Fetching financing` log was a mislabeled `core/team`
request and now says `Fetching project team`.

For migrated `use-of-country-systems-reporting` and `fa-reporting-auditing-setup` starts, both entry points must resolve the project Regional Focal and use that user as `initiatedBy`, while also passing `regionalFocalId` in the workflow payload. Assignment notifications therefore render the business actor as the Regional Focal instead of `system`; only lookup failures fall back to `system`. To avoid migration-scale live Regional Focal request chains, batch migration code should read all `reference:project` rows once, build a `projectNumber -> regionalFocal` map in memory from each row's `number` and `regionalFocal` fields, reuse that map throughout the run, and call the live resolver only for project numbers missing from that cached field.
