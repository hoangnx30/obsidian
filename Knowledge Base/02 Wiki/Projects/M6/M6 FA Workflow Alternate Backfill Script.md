# M6 FA Workflow Alternate Backfill Script

## Purpose — 2026-10-07

Added `scripts/patch-fa-workflow-alternates.js`, its Node test file and a usage Markdown document to repair missing Alternate inputs in Financial Accounting workflow instances/tasks through internal-dev patchData.js. No live database write was run.

## Field selection

User described missing `fmTeamMemberAlternateIds` but requested patching singular `fmTeamMemberAlternateId`. The script therefore requires explicit `--field fmTeamMemberAlternateIds` or `--field fmTeamMemberAlternateId`; it writes only the selected field. Canonical nomination/current completion field is plural, comma-separated user IDs. Legacy singular-only backfill does not override an existing empty plural field in nullish-fallback consumers.

## Data selection

- GET the complete core/fm-team collection. Group published active, nominated, non-deleted Financial Management Team Member alternate user IDs by projectNumber; trim/deduplicate/sort and comma-join.
- Select non-deleted instances for fa-reporting-auditing-setup and legacy financial-accounting-setup, including completed instances.
- Fetch tasks in batches of 40 parent IDs, matching workflowInstanceId or instanceId. Conflicting task links abort planning.
- Fill missing/null/blank input fields in instance context.inputs/from.inputs and task from.inputs/context.inputs (when task context exists). Preserve populated values and sibling metadata. Create missing input parents safely. No active alternates produces an empty string. Missing project numbers are reported/skipped; malformed input parents stop planning.

## Execution

Dry-run is default (field still required); preview logs record/container/project/path/value and never mutates. Execute uses PATCH /api/patch-data/workflow/instance and /task, batches of 50 records, explicit partitionKey/pk or workflow ID convention. Verify batch patched count and stop on failure without auto-retry. Prior successful batches remain applied.

Required env: API_BASE_URL, CORE_API_KEY, WORKFLOW_API_KEY, ACCESS_TOKEN. Execute also requires PATCH_DATA_API_KEY and endpoint-authorized user. CLI reads scripts/.env; tokens are never printed.

Endpoint has no ETag/conditional patch support, so read-plan-write is not atomic against concurrent edits. No Temporal signal/reset, task.to/status or notification modification is performed. patchData Redis synchronization applies only to core containers, not workflow containers.

## Validation

14 focused tests pass, including published eligibility, draft exclusion, blank/backfilled fields, exact field choice, parent creation, completed/legacy records, partition keys, dry-run, batching, transport count validation and conflicting links. Syntax checks pass. Whole scripts package run had 53/54 pass before the extra legacy-link test; the unrelated existing `requires the cancellation endpoint to explicitly return ok true` test in list-duplicate-fa-reporting-instances.test.js fails independently when run alone. No unrelated script was edited.

The scripts directory is not a Git repository in this workspace; files are local artifacts rather than part of the m6-functions PR.

## Related

[[M6 FA Setup Complete Alternate Eligibility]]
[[M6 FA Setup Reset Alternate Resolution]]
[[M6 FA Setup Duplicate Instance Audit Script]]

## File output — 2026-10-08

The backfill script now writes full candidate/operation/skipped details to pretty JSON rather than printing large tables. Default report paths are scripts/patch-fa-workflow-alternates.dry-run.json and scripts/patch-fa-workflow-alternates.execute.json; --output <file.json> overrides the path. Terminal output contains counts, file path and concise batch progress. The selected file is overwritten per run; no credentials are included. Default generated reports are ignored in scripts/.gitignore.

The plan must be written before any mutation. Execute updates the saved report to completed with a patched count only after all batches succeed; on patch failure, the report remains a planned preview, not confirmation of all writes. A failed initial file write prevents mutations.

17 focused tests pass, including real temporary-file JSON output, credentials exclusion, no console tables, argument validation, successful execute reporting and write failure before patch. No live environment call or database patch was run for this change.
