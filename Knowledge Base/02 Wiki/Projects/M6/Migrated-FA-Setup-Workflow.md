# Migrated FA Setup Workflow

## Summary

Migrated projects use a relaxed Financial Accounting, Reporting and Auditing setup flow. A project is treated as migrated when `project.properties.migrated === true` or its project number starts with `E-0`.

## Decisions

- [[FA Setup]] for migrated projects ignores project stage/status and remains editable until the `fa-reporting-auditing-setup` lifecycle is completed or locked.
- The migration backfill starts `fa-reporting-auditing-setup` only when a primary FM team member exists; otherwise it skips with `no-primary-fm-team-member`.
- The migration backfill must not special-case `fa-reporting-auditing-setup` outside the FM workflow creation matrix. Omitted stage/status groups default to no task creation. Work item 1491661 adds one explicit closing exception: `stage:closing` + `status:closed-adb` (`closing-closed-adb`) starts FA setup so a closed project can complete setup and enable AEFS document upload. Other closing statuses, including `closing-closing`, still create no task.
- Completing setup does not trigger APFS/AEFS from Angular or Functions. The existing Temporal `faReportingAuditingSetup.afterTaskReply` starts `createApfsAefsMonitoring`.
- `skipEmail` is a stage-scoped workflow input. Mail is suppressed only when the notified task stage appears in `task.from.inputs.skipEmail`; app notifications still send.
- Migrated `fa-reporting-auditing-setup` uses `skipEmail: ["qa-review"]`; FM reassessment uses `skipEmail: ["annual"]`.
- For migrated `fa-reporting-auditing-setup` on `administration-active` projects, the workflow still starts but is marked with root `internal: true` on the workflow instance. Internal instances suppress app notifications, SignalR notification pushes, and mail, and their tasks are hidden from Project Task queries.

## Related Code

- `m6-functions/src/services/migration/fmWorkflowMigration.js`
- `m6-functions/src/services/migration/fmWorkflowMatrix.js`
- `m6-functions/src/services/migration/fmWorkflows/projectWorkflows.js`
- `m6-functions/src/services/workflow/fmReassessmentAnnualWorkflowService.js`
- `sovops-m6-default/src/services/workflow-service.ts`
- `sovops-m6-default/src/workflows/fa-reporting-auditing-setup.ts`
- `sovops-m6-default/src/workflows/fm-workflow-migration.ts`
- `sovops-m6-default/src/workflows/fm-reassessment.ts`
- `m6/src/app/core/utils/project-utils.ts`
- `m6/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/`

## Manual FA setup reset

POST /api/fa-setup/reset/test now applies internal: true to migrated Administration/Active projects in both fresh-start and replacement modes, using core/project for classification. Migrated resets omit due dates. Fresh creation without completed FM Team Nomination is allowed for migrated projects when an active primary FM team member and Regional Focal can be resolved. Replacement inputs are validated before old workflow cleanup. See [[M6 Migrated FA Setup Reset Concerns]] for the accepted rules, validation results, and remaining start-after-cleanup limitation.
