# M6 APFS AEFS Missing Workflow Audit Script

## Purpose

`scripts/list-apfs-aefs-monitoring-without-workflow.js` is a read-only audit utility that lists existing APFS and AEFS monitoring records which qualify for workflow start after [[M6 Project Workflows|Financial Accounting, Reporting and Auditing Setup]] completion but have no linked APFS/AEFS workflow instance.

## Eligibility contract

The selection mirrors `shouldStartMonitoringWorkflow()` and the surrounding Required-agency and existing-workflow gates in `sovops-m6-default/src/activities/fa-monitoring-creation.ts`:

- the project has a completed, non-cancelled `fa-reporting-auditing-setup` instance;
- the monitoring record is not soft-deleted and belongs to an agency whose Financial Accounting row has the matching `apfsRequired` or `aefsRequired` flag set to `true`;
- a non-migrated project selects only the runtime current UTC fiscal year;
- a migrated project selects fiscal year 2026 regardless of submission/review status, rejects years after 2026, and selects earlier years only when they are Not Yet Submitted or Submitted with Not Yet Reviewed/Under Review status;
- no live APFS/AEFS workflow instance is linked to the exact project and monitoring ID.

Migrated detection follows the production rule: `core/project.properties.migrated === true` or a project number beginning with `E-0`. The obsolete three-month-before-due-date AEFS gate is intentionally not applied because current Functions tests confirm workflows start before that old window.

## Workflow identity

Both current and legacy workflow definition representations are supported: `context.definition.code` and root `definitionId`. Matching uses `context.inputs.apfsMonitoringId` or `context.inputs.aefsMonitoringId`, together with the project number, rather than assuming a workflow ID shape.

## Usage and output

From the M6 workspace root:

```bash
node scripts/list-apfs-aefs-monitoring-without-workflow.js
```

The script loads `scripts/.env` and requires `API_BASE_URL`, `CORE_API_KEY`, `WORKFLOW_API_KEY`, and `ACCESS_TOKEN`. It queries APFS monitoring, AEFS monitoring, Financial Accounting, Core projects, and the relevant workflow instances, then prints a table containing type, monitoring ID, project number, agency, fiscal year, submission/review status, and due date. It performs GET requests only.

## Verification

Focused Node tests cover current-year APFS/AEFS selection, migrated historical and 2026 rules, current and legacy workflow exclusion, Required flags, completed/cancelled FA Setup state, and soft-deleted monitoring.

## Related

- [[M6 FA Monitoring Workflow Start Selection]]
- [[M6 FA Monitoring Duplicate Year Diagnosis]]
- [[M6 APFS AEFS Scheduled Jobs]]
- [[M6 FA Setup Duplicate Instance Audit Script]]
