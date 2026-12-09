# M6 AEFS Documents Upload Permission Diagnosis

## Symptom

For project `E-050222-002`, AEFS fiscal year 2025 shows the `Documents Upload` task as `In Progress` with Nan Zhang as reviewer. DEV impersonation as `JW5` enables **New Document / Link**, while the real `JW5` production session reportedly renders the button disabled.

## Browser evidence

- DEV monitoring `e65787f7-436f-4536-920c-59b6a6619adc` renders the upload button enabled.
- Production monitoring `e4c50c70-225f-4784-a99e-0559cd523ae8` renders an actual HTML `disabled` attribute; there is no related JavaScript exception.
- Both environments show the same visible workflow stage, no uploaded documents, no document-processing banner, and Nan Zhang as Project FM Team Member on the project overview.
- The production browser available during diagnosis was logged in as `HOI`, not `JW5`; therefore its disabled state is only a control observation, not a direct reproduction of the affected session.
- The deployed AEFS lazy chunks are byte-equivalent after normalizing hashed imports. The deployed `AuthService.isFMStaffOrAlternate` logic is also the same in DEV and production. This rules out a divergent AEFS permission implementation between deployments.

## Permission path

`AefsSubmissionReviewMonitoringComponent.disabledUploadDocuments` does not authorize by the reviewer shown in Task Monitoring. It calls `AuthService.canAccess(WORKFLOW_ACTIONS, UPDATE)` with these allowed assignment roles:

- FM team member
- Project Team Leader
- Project Analyst

`AuthService` then matches the current immutable ID against the hydrated project-team context. FM-team matching first compares `staffNetworkId`; its fallback compares the current Graph/impersonated ID with `graphUserId`.

The leading remaining hypothesis is a production identity-hydration mismatch for the real `JW5` session: the session's immutable/Graph ID does not match the `staffNetworkId`/`graphUserId` carried by the active production `core/fm-team` record. A production monitoring-record lock such as `forResubmission`, or a processing job status, remains a secondary possibility until the record fields are read directly.

## Minimal confirmation probe

Capture these values in the real `JW5` production session without exposing tokens:

1. Current user `immutableId` and Graph user ID.
2. Hydrated FM-team rows: `role`, `title`, `staffNetworkId`, `graphUserId`, and active/publish status.
3. `canAccess(WORKFLOW_ACTIONS, UPDATE, { assigneeRoles: [...] })` result.
4. Monitoring fields `forResubmission`/`forResubmisson` and the latest audit-genie job status.

If the role check is false while the overview still labels Nan Zhang as Project FM Team Member, fix the identity normalization/hydration boundary rather than weakening the AEFS component's workflow gate. If business rules intend the current Documents Upload task reviewer to upload regardless of project-team role, that should be an explicit authorization decision rather than inferred from the display row.

Related: [[M6 Project Workflows]], [[M6 APFS AEFS Monitoring Display Source]], [[M6 APFS AEFS Resubmission Audit Letter Plan]], [[M6 FM Team Status Timers]].
