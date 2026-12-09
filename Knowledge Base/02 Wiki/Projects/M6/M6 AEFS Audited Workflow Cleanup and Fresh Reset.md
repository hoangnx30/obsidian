# M6 AEFS Audited Workflow Cleanup and Fresh Reset

Related: [[M6 AEFS Running Replay Population Audit]], [[M6 AEFS Legacy Replay Versus Business Data Correctness]], [[M6 APFS AEFS Workflow Cleanup by Monitoring ID]].

## Current operator decision — 2026-10-13

The user chose cleanup/reset by one `aefsMonitoringId` through existing APIs, replacing the fixed seventeen-run/Cosmos implementation. The latest instruction explicitly removes Temporal cancellation logic. Current script is data-only: no Temporal SDK, connection, status/active-operation/latest-run inspection, cancellation, termination, polling or lifecycle changes. Execution lifecycle is handled separately by the operator. No automatic workflow start. A missing Run ID no longer blocks cleanup; any present Run ID remains snapshot/journal metadata.

## Current implementation — version 6 plans

`scripts/reset-aefs-replay-workflows.js --aefs-monitoring-id ID` defaults to read-only planning with a full private backup. Adding --execute independently discovers current data, saves its own backup, prints summary and immediately runs cleanup/reset without a separate approval step. Discover the project and linked instance from existing GET workflow/instance and core/aefs-monitoring APIs. GET workflow/task/notification and core/aefs-review/ref-doc/aefs-doc-request/job identifies related data. GET audit/core-aefs-review is scoped by itemId for each selected review ID. POST hard-delete removes selected records, including selected aefs-review rows and their core-aefs-review audit entries. PATCH patch-data/core/aefs-monitoring removes present runtime/result fields in chunks of at most ten; verify each response and reread. The backend handles core Redis invalidation/refresh. No direct Cosmos, Redis or Temporal configuration is required. Partition keys follow init-schema: workflow id, selected core projectNumber.

Reset monitoring to newly-created state for fresh upload. Preserve monitoring ID, original due date, project/agency/fiscal identity and creation provenance. The user starts separately; the new workflow creates Documents Upload. Removing application instance/task records does not stop an existing Temporal execution. Physical SharePoint/blob files and other audit containers remain; selected review audit entries are included in cleanup under the latest user authorization.

## Notification ownership correction — 2026-10-13

The user identified the canonical notification filter as `api/workflow/notification?$filter=meta.taskId eq <taskId>`. The script now queries each owned workflow task ID through `meta.taskId` rather than selecting by instance-link fields. A notification with only `meta.taskId` is valid; instance aliases and nested task aliases are optional but must agree when present. Each response must match the requested Task ID; duplicate notification IDs are merged only for matching record bodies.

The backed-up Task IDs remain the notification query scope throughout cleanup, including after task/instance deletion. Rechecking by current task rows alone would miss late notifications once those task rows were deleted. A regression test inserts a notification after task deletion and verifies instance deletion/reset stop. Another checks the exact HTTP filter for the user-provided Task ID. No production API calls were made. Create a new version 4 dry-run plan before apply.

## API boundary and recovery

Reject unknown monitoring fields/lineage, active/unknown jobs, conflicting ownership, multiple visible siblings, changed bodies or new linked records. Current GET workflow APIs exclude soft-deleted rows; core GET is Redis-first with fallback. Checks cover API-visible records and rely on cache consistency. Existing hard-delete/patch-data APIs do not provide ETag/IfMatch; client rereads are not atomic protection. Freeze writers and drain external callbacks for maintenance, because old callbacks may select a new task by the reused monitoring ID.

Backup plus an fsynced append-only journal supports manual reconciliation if a phase fails. Multi-request cleanup/reset is not transactional; no automatic resume/rollback/start. Version 1–5 plans are rejected after restoring review deletion and adding audit scope; create a new version 6 plan scoped to the monitoring ID and API URL.

## Verification

Fifty-seven focused tests pass using fake HTTP/API adapters only, including CLI dry-run and execute with no infrastructure credentials, cleanup without a Run ID, legacy stop-option rejection, ownership/drift checks, delete receipts and chunked reset/cache-sync verification. Temporal-only adapter/tests and TEMPORAL_* sample config were removed. No production API calls or mutation were performed. Usage remains documented in scripts/reset-aefs-replay-workflows.md.

## Console cleanup summary — 2026-10-13

The user requested a visible summary of what will be deleted. Both dry-run and apply now print API URL, monitoring/project/instance identity, each deletion container with count and every selected record ID, optional taskId/title/status details, monitoring fields to remove/preserve, retained due date, and separate delete/reset totals. Full record bodies remain in the private JSON backup. The display is derived from the exact plan/phase list used for execution; it adds no remote calls or mutations. Plan version remains 4.

The focused summary test verifies all selected IDs and counts, excludes Cosmos system metadata from reset fields, and distinguishes monitoring reset from deletion. CLI dry-run regression confirms the summary is printed without API writes. Fifty-seven focused tests pass; no production connections or writes were performed.

## Preserve AEFS review records — 2026-10-13

The user explicitly requested that aefs-review must not be deleted. It is now excluded from all cleanup phases, planning/verification queries, API adapter whitelist and summary counts/IDs. Monitoring runtime fields are still reset under the existing contract; this instruction concerns the aefs-review collection. Existing review records are preserved even if linked to the monitoring being reset.

Plan version is now 5 so older reviewed plans that included review deletions cannot execute accidentally. Generate a new dry-run plan. Regression tests verify reviews remain unchanged through cleanup, no review reads/writes occur and direct API adapter access to aefs-review is rejected. Fifty-seven focused tests pass using fake services only; no production mutation.

Reupload implications: [[M6 AEFS Reupload With Existing Review Records]]. Keeping reviews preserves manual content and completed state through matching imports; monitoring reset alone is not a fresh review cycle.

## Latest decision: delete review and its audit trail — 2026-10-13

After analyzing retained reviews on reupload, the user reversed the preserve-review instruction and requested deletion of aefs-review and core-aefs-review audit trails for those records. This overrides the earlier preserve-review section. Current planning/cleanup/summary includes core:aefs-review selected by monitoring linkage and audit:core-aefs-review selected by itemId equal to each review row ID. Require AUDIT_API_KEY for the existing GET audit API, alongside core/workflow keys.

Audit container partition key is /itemId according to m6-functions/scripts/local/init-schema.js. Hard-delete passes audit row id plus partitionKey=reviewId. The source m6-functions/src/utils/audit.js writes itemId=r.id for review Create/Update/Delete events. Do not use monitoring ID as the audit partition key. The audit API supports filtered complete arrays; the hard-delete endpoint accepts the audit database without core Redis side effects.

Backups include all selected audit rows; summary displays audit IDs and itemIds separately from review IDs. Original backed-up review IDs remain the query scope after reviews are deleted, so late audit insertions block reset. No reviews means no audit query/deletion; unrelated orphan/other-container history is retained. Foreign itemIds, changed bodies, duplicate conflicts or failed delete receipts stop later phases. Version 6 plans are required. Fifty-two fake-service tests pass; no production read/write or cleanup execution occurred.

## Latest CLI simplification — 2026-10-13

The user explicitly requested direct execution using only --execute, without maintenance/plan/confirmation parameters. --plan, --confirm and --maintenance-window are removed; this latest instruction overrides earlier documented approval/maintenance gates. Monitoring ID and normal API/env configuration remain required. Default mode remains dry-run.

Each mode builds a fresh version 6 snapshot through current APIs. Execute validates write credentials first, saves the private backup before remote writes, prints the same deletion/reset summary and immediately cleans up. Older dry-run snapshots are not execute inputs. Snapshot SHA256 is no longer a required CLI input/output. Optional --output sets the backup path; existing files are never overwritten. The fsynced journal lives at backupPath.journal.jsonl. Ownership, active-job, drift, API receipt and post-reset checks remain. No Temporal operations or automatic restart.

Regression tests verify plain --execute succeeds using fake APIs without any old flags, backup is readable before the first delete, saving an existing backup path fails without remote writes, missing write credentials block discovery and removed flags are rejected. Fifty-seven focused tests pass; no production calls or mutation were performed. A retry discovers current data rather than resuming an old journal; partial cleanup still requires reconciliation with its original backup.

## Latest simplification and execute error diagnosis — 2026-10-13

The user requested direct deletion API calls and clarified notification partitionKey equals its id. Execute now iterates the initially selected snapshot and directly POSTs hard-delete/database/container with records [{id,partitionKey}]. Notification keys/IDs are passed literally, including encoded %3A fragments. Both root execution and the API delete adapter no longer GET/requery before or after each deletion. Dynamic drift/sibling/late-notification/audit insertion checks were removed under this instruction; initial discovery still validates selection ownership and active jobs. Reset monitoring still uses patch-data and its existing chunk response/read verification. Backup/summary/direct --execute remain.

Local evidence: the user's 2026-10-13 12:14 GMT+7 journal contained one failed event for a notification verification changed error, with no delete-intent/confirmed events. The notification ID had %3A. Backend workflow/core/audit GET handlers explicitly decodeURIComponent on $filter after query decoding; unprotected encoded IDs were converted to colons and not matched. A fake backend reproduced read returning null. Remaining filtered reads protect literal % with %25 against this additional decode; direct deletion avoids the verification GET path entirely.

Error visibility was completed after the interrupted debugging turn. Console prints DELETE/DELETED/RESET progress and journal path before writes; FAILED includes record/step context, HTTP endpoint/method, status and API response when available. Errors print to stdout and CLI exits 1, so stdout capture retains failure output. No raw Axios object/config/headers are printed; sensitive body keys/Bearer strings/configured secrets are redacted. Journal errors cannot replace the original API failure.

Fifty-seven focused tests pass with fake APIs, including direct notification deletion with exact id partition key and no GET, no execute requery, encoded-ID decoding reproduction, HTTP diagnostics/redaction, preserved primary error on journal failure, and an offline subprocess proving visible stdout/nonzero CLI exit. The historical local journal was read only; no cleanup retry or production API calls were made. The snapshot lists records to delete, not concurrently created records after discovery. Documentation was updated to remove outdated post-delete absence checks.
