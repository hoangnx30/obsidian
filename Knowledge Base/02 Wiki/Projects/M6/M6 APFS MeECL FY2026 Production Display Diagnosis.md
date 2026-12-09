# M6 APFS MeECL FY2026 Production Display Diagnosis

## Scope and evidence

Read-only investigation on 2026-10-09 of production project `E-051308-004`, APFS monitoring `882afb1c-a6e1-4ef2-8b50-0ec53429899b`, agency `15122_1060334` (Meghalaya Energy Corporation Limited / MeECL), FY2026.

The authenticated Chrome production page and its existing successful Network responses were inspected. No production mutations or source-code changes were made.

## Monitoring record versus visible row

| Field | Production core API record | Monitoring table |
| --- | --- | --- |
| Migrated | `properties.migrated: true` | eOps fiscal-year routing |
| Actual submission date | `2026-07-31` | Blank |
| Reviewed status | `reviewed-status:reviewed` | Not Yet Reviewed |
| Submission status | `submission-status:submitted` | Submitted |
| Acceptance date | `1786924800` / 17-Aug-2026 | 17-Aug-2026 |
| Auditor opinion | `apfs-review-response:unqualified` | Dash |
| Upload completed flag | `true` | Submitted despite no visible upload date |

Table also shows months delayed `0.3`, timeliness `Not Submitted`, and complied `Not Yet Due`. Those are inconsistent with the migrated submission date and accepted historical review.

## Confirmed conflicting workflow

The production workflow collection returns exact instance `E-051308-004:apfs:882afb1c-a6e1-4ef2-8b50-0ec53429899b`, run `01a0f197-4f48-76c2-83b3-97b8fe3a06fe`.

- Stage: `documents-upload`.
- Status/display status: `In Progress`.
- Completed: `false`.
- Created: `1790759621` = 2026-09-30 09:13:41 UTC.
- Current task: `97bbd851-2371-4618-8f72-b267640f8637`.
- The task response confirms Documents Upload / In Progress, an empty trail, and the same monitoring ID in `from.inputs`.
- Searching the project's `core/apfs-review` Network response for the monitoring ID returns no results.

The monitoring record's observed `_ts` is `1791529630` = 2026-10-09 07:07:10 UTC; this is a last-write timestamp, not proof of the original migration date or writer.

## Root cause

`m6/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/components/apfs-monitoring/apfs-monitoring.component.ts` selects direct migrated fields only when `isMigratedProject && !hasWorkflowTask(workflowTask) && !isRejected`.

The exact Documents Upload task makes `hasWorkflowTask` true. As a result:

- Actual submission date comes only from APFS/deferment ref-doc date mappings; the record's `actualSubmissionDate` is ignored.
- Reviewed status comes from `apfs-review` records. With none for this ID, `getReviewStatus` returns Not Yet Reviewed.
- Submission can still show Submitted because `isUploadCompleted` is separately considered.
- Date-derived metrics and review-derived fields follow the workflow branch too.

This is a source-precedence conflict between a completed migrated record and an unfinished bootstrap workflow, rather than missing actual-submission/reviewed fields in the production core API response. Workflow identity mismatch was ruled out by the exact IDs in instance and task responses.

## Relevant upstream behavior and repair options

`shouldStartMonitoringWorkflow` in `sovops-m6-default/src/activities/fa-monitoring-creation.ts` unconditionally permits migrated FY2026 records, while checking unfinished statuses only for older fiscal years. This makes a FY2026 bootstrap coexistence possible, but the inspected data does not establish which caller created this specific execution or its record status at creation.

A product decision is needed when implementing a durable correction: define whether a completed imported eOps record remains authoritative in the presence of an untouched bootstrap workflow, or reconcile the bootstrap lifecycle with imported completion. Apply any source-selection change consistently across list and detail pages; account for resubmission history and genuine M6 review activity. Avoid blindly forcing task completion or rewriting the already-correct monitoring fields.

No repair was requested or performed in this diagnostic pass.

## Related

- [[M6 APFS AEFS Monitoring Display Source]]
- [[M6 FA Monitoring Workflow Start Selection]]
- [[M6 APFS Monitoring eOps Redirect Conditions]]
- [[M6 Browser Authenticated API Debugging]]

## DEV comparison on 2026-10-09

The user supplied an AEFS DEV URL for another project, `E-056124-001`. Its visible WFP and Aga Khan FY2025/FY2026 rows currently show Not Yet Submitted / Not Yet Reviewed with blank actual submission dates. This does not establish parity with the production APFS migrated record.

The already-open DEV APFS page for the same project `E-051308-004` was also inspected. MeECL FY2026 correctly displays actual submission date 31-Jul-2026, Reviewed, acceptance 17-Aug-2026, months delayed 0, Complied, On time, and Unqualified. Crucially, the existing successful DEV Network response for `workflow/instance` filtered by the project code and APFS definition is `[]`. Production has the exact unfinished workflow documented above.

This is a verified runtime-data difference explaining the different source-selection branches. It does not prove that deployed DEV and production JavaScript bundles are identical. No changes were made.
