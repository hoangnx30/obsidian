# M6 FA Setup Monitoring Reconciliation Proposal

## Request and status

The user proposes reconciling existing APFS/AEFS monitoring against the latest financial-accounting setup after a repaired/reset FA setup is completed. If the corresponding Required flag becomes false, remove the monitoring item and cancel any running linked Temporal workflow. This is pre-implementation analysis. The user has now approved soft deletion of all monitoring made obsolete by an explicit false Required flag, including submitted/reviewed/completed and historical records; see the confirmed scope below. No monitoring data or implementation code was changed for this proposal.

## Source findings

- Successful faReportingAuditingSetup completion starts createApfsAefsMonitoring, which calls createFaMonitoringRecords in sovops-m6-default/src/activities/fa-monitoring-creation.ts.
- The activity queries financial-accounting by projectNumber separately for APFS and AEFS, filters Required === true, and returns before querying existing monitoring when none are required. It never removes obsolete monitoring.
- The outer activity also returns before processing monitoring when effectivity or closing dates are missing. Reconciliation for explicit false flags must not accidentally depend on creation-date prerequisites.
- Monitoring identity is currently projectNumber + agencyId + fiscalYearEnded, within separate APFS and AEFS containers. Workflow instances link through context.inputs.apfsMonitoringId or aefsMonitoringId. Removal must target all applicable linked instances, including legacy/nonstandard workflow IDs, rather than just constructing one child workflow ID.
- Existing financial-accounting and monitoring queries in this activity do not explicitly exclude deleted records or resolve duplicate setup rows. The Angular setup service sorts records by timestamp and finds by agency; a separate duplicate-financial-accounting cleanup utility exists in Functions. Latest-per-agency selection must be made explicit and consistent before destructive reconciliation.
- Creation updates Redis hashes. Removal must also reconcile Redis and workflow instance/task state; stopping Temporal alone does not implement Cosmos lifecycle cleanup.
- Child workflow IDs derive from monitoring IDs; patched creation uses WorkflowIdReusePolicy.REJECT_DUPLICATE and ParentClosePolicy.ABANDON. Turning Required back on needs a deliberate new-ID/restoration policy; merely reusing a terminated monitoring workflow ID can be skipped as a duplicate.
- m6-functions/src/utils/internal/workflowUtil.js documents that graceful cancellation acknowledgement does not confirm workflow closure. Its cancelTemporalWorkflow actually terminates and swallows the lower-level stop result. This helper cannot be assumed to provide reliable stop-success evidence before data removal.

## Concerns and proposed boundaries

1. Query existing monitoring only for the affected project and reconcile APFS and AEFS independently by agency and reporting year. Decide whether false applies to historical/submitted/completed records as well as not-yet-submitted items.
2. Recommend preserving submitted/reviewed history and using soft deletion with a reason/setup reference for eligible obsolete rows. This is a proposal, not an approved rule.
3. Delete candidates should come from an explicit false flag on the resolved latest setup. Missing setup, absent flags, ambiguous duplicates, or failed queries must not silently become false.
4. Resolve/validate one setup snapshot, determine candidates, stop linked running workflows with verified outcome, update Cosmos instance/task state, and remove/mark monitoring and update caches. In-flight activities and annual/backfill jobs must not resurrect obsolete rows or start new work during cleanup.
5. Retries and repeated setup completion must be idempotent. A stop failure should leave a retriable candidate and prevent final deletion for that item. Handle partially completed Cosmos/Redis work explicitly.
6. Keep cleanup independent from effectivity/closing prerequisites, and design the false-to-true re-enable path before adopting soft deletion or reusing monitoring IDs.

## Open business decision

When Required becomes false, should monitoring with uploaded documents, submitted reviews, completed workflows, or prior-year reporting history also be removed? The proposed default is to retain such history and remove only eligible unfinished monitoring.

## Related

- [[Migrated-FA-Setup-Workflow]]
- [[M6 Migrated FA Setup Reset Concerns]]
- [[M6 APFS AEFS Monitoring Due Dates]]
- [[M6 Legacy APFS AEFS Workflow Backfill Utility]]

## Confirmed deletion mechanism — 2026-09-03

The user selected soft deletion for obsolete monitoring records. Use deleted: true rather than physically removing monitoring documents. The scope for submitted/reviewed/completed monitoring remains unconfirmed; selecting soft deletion does not by itself resolve that earlier business question. No implementation or live cleanup has been performed.

## Confirmed scope and remaining engineering concerns — 2026-09-03

The user explicitly approved soft deletion of all monitoring whose corresponding latest setup Required flag becomes false, including uploaded/submitted/reviewed/completed monitoring. This supersedes the earlier proposal to preserve such records in active monitoring views. Physical records and history remain stored. Stop linked Temporal workflows only while running; completed workflow history should retain its completed outcome.

Remaining engineering recommendations, not new approval requests:

- Restrict reconciliation to the affected project and match the correct agency, monitoring type, and all reporting years. Treat only explicit false on the latest valid saved setup as removal eligibility; missing flags or failed queries are not false. Resolve duplicate setup records deterministically, and report ambiguous conflicts rather than guessing.
- Stop every relevant running linked workflow, update active Cosmos tasks/instances consistently, and refresh/remove cache entries. Preserve historical task outcomes. Cancellation acknowledgement alone does not establish closure, and in-flight activities need protection against rewriting retired monitoring.
- Exclude soft-deleted records from matching and workflow creation. For a later false-to-true change, the recommended policy is to create new monitoring IDs and workflows while keeping soft-deleted records as history, avoiding the existing REJECT_DUPLICATE workflow-ID guard.
- Make retries/partial progress safe and coordinate with annual/backfill workflow creation. Use a consistent setup snapshot and detect changes before destructive reconciliation so an older setup completion does not remove monitoring required by a newer setup.
- Run explicit-false cleanup independently of milestone/date prerequisites, which are only needed for creation.

No implementation or live cleanup has been performed for this proposal.

## Implementation reverted — 2026-09-03

The user explicitly requested reverting the monitoring reconciliation implementation. All changes from that implementation attempt were removed from sovops-m6-default and m6-functions, including newly added files and their generated build outputs. Both Git working trees were verified clean and the restored worker build passed. The earlier FA reset change and PR #101042 were preserved. This page remains a proposal/history, not documentation of deployed reconciliation behavior. No live monitoring data was modified.
