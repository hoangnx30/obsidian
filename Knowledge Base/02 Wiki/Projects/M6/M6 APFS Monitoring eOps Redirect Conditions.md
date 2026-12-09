# M6 APFS Monitoring eOps Redirect Conditions

## Verified behavior (2026-10-07)

Source: `m6-worktrees/apfs-aefs-required-agencies/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/components/apfs-monitoring/apfs-monitoring.component.ts`, lines 206–212 and 416–422; shared helper `src/app/shared/utils/ppr-monitoring.utils.ts`, lines 115–134.

The Fiscal Year Ended link redirects to eOps when the environment migration-confirmation flag is not exactly `yes`, the monitoring record has a truthy `properties.migrated`, raw `submissionStatus` is not `submission-status:not-yet-submitted`, and raw `reviewedStatus` is neither `reviewed-status:not-yet-reviewed` nor `reviewed-status:under-review`.

Missing submission/review statuses do not block the redirect. This uses record migration status, not project migration status or workflow task existence. The helper accepts dueDate but currently does not use it: the 22 August 2026 cutoff has no effect on this redirect despite the older nearby comment.

The link is rendered only when the parsed fiscal-year-ended year is no later than the current year. On click, the component calls `ApiService.openEopsApfs` with project id and record `properties.covAccountId`. Otherwise the link routes to the M6 APFS submission-review-monitoring page for the record.

## Related

- [[M6 APFS AEFS Monitoring Display Source]]
- [[M6 APFS Submission Status Display]]
