# M6 APFS Upload Processed FMS Notifications

## Finding — 2026-11-20

Current local worker source implements the APFS **FYI | Document Processed** notification for both M6 and M3. The recipients include PTL, PA and the financial-management-team-member role. It is triggered by `documents-upload.complete` (successful document processing), not `documents-upload.complete-apfs` (the visible Complete Upload action).

- M6 template: `sovops-m6-default/src/templates/app/notification.apfs.json:30-44`.
- M3 template: `sovops-m6-default/src/templates/m3/notification.apfs.json:106-127`; type `APFS_DOCUMENTS_UPLOAD_COMPLETED`.
- Definition: `m6-reference/workflow/definition/apfs.json:252-265` sets Documents Uploaded on visible Complete Upload; `:298-319` completes processing and transitions to Audited Financial Statements Review, with M3 notification metadata.
- Worker: `sovops-m6-default/src/workflows/apfs.ts:539-615` calls M6 notification then M3 notification after applying the task response.

## Recipient and delivery boundaries
- Processing callback: `m6-functions/src/functions/pubsub/topic-fm-docs-processing.js:404-422` sends hidden `complete` only when job aggregation reports `allCompleted` and the task is not additional-document reprocessing.

`notification-recipient-resolver.ts:171-212` resolves FMS from M6 `core/fm-team` by project number, preferring active nominated non-alternates; when these exist, alternates are not included. PTL and PA are resolved from M3 project-team data. Both channels share this resolver. No sender exclusion is applied by this resolver.

M6 notification activity `apfs-notification.ts:331-475` requires a matching template, nonempty sender and at least one recipient; persists `workflow/notification` records and emits SignalR. M3 activity `:499-603` publishes one `create-notification` event per recipient to the task-processing topic. M3 consumer acceptance/display is not proven by publisher code.

If M6 activity throws, the shared catch in `apfs.ts:577-615` also prevents the subsequent M3 call for that hook invocation. Missing FMS resolution can omit FMS while retaining PTL/PA outputs. A particular missing notification still requires the monitoring/task history, deployed version and recipient/delivery evidence; no specific production failure was established here.

`event-service.ts:254-287` dumps events in local mode and logs/absorbs nonlocal HTTP publication failures; an activity result of `sent` alone does not establish APIM acceptance or downstream delivery. The legacy Functions `apfs/notification.config.json:18-40` instead configures the three-month-before-due reminder (`APFS_DOCUMENT_UPLOAD_REMINDER`); this is distinct from the worker processing-completed notification.

## Verification

Ran a throwaway, in-memory Node/ts-node smoke using the actual notification activities, template loader, JSON templates and recipient resolver, with only external I/O intercepted. Both PTL and PA actors were exercised:

- `complete-apfs`: both activities returned `skipped / missing-template`, with zero M6 records and M3 events.
- `complete`: produced M6 notifications and M3 event payloads for PTL, PA and nominated active primary FMS; title matched FYI | Document Processed and M3 type matched APFS_DOCUMENTS_UPLOAD_COMPLETED. An alternate fixture was excluded while primary existed.

This proves local generation behavior, not live Cosmos persistence, Service Bus delivery, deployed parity or M3 UI visibility. No application code, tests or production data changed.

Related: [[M6 APFS AEFS Upload Completion Actions]], [[M6 APFS Resubmission M3 Notification]], [[M6 APFS Task Actor Mapping]], [[M6 Project Workflows]].
