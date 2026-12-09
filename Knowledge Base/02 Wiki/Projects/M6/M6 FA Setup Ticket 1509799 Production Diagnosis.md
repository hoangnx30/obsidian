# M6 FA Setup Ticket 1509799 Production Diagnosis

## Status

Read-only investigation on 2026-10-05. Follow-up confirmed the save failure: production rejects Financial Accounting PATCH requests with HTTP 403 at the API authorization gate. Alice/QMF has only readers/viewers app roles, whereas the frontend grants project setup editing from FM team/PFFM context. No production records, permissions, tasks, or workflows were changed. The exact Continue request was not replayed; the missing persisted values and save authorization failure are now established.

## Incident

[Ticket 1509799](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1509799) reports inability to complete Financial Accounting, Reporting and Auditing Setup for E-049309-002, Hubei Yichang Comprehensive Elderly Care Demonstration Project. The latest comment screenshot shows populated auditor fields and the Complete Setup confirmation dialog. This contradicts a simplistic explanation that the user had never populated mandatory fields.

## Verified evidence

- DEV page with `?user=QMF` displays auditor types for all seven agencies, last updated 05-Oct-2026. Production displays all seven auditor types blank, last updated 10-Sep-2026.
- Production DevTools response for `GET /api/core/financial-accounting?$filter=projectNumber eq 'E-049309-002'` shows migrated records retaining fiscalYearEnd, required flags and LN3767 but lacking the selected auditor/accounting/auditing fields in the six fully visible AEFS records. Displayed standards can be populated from country defaults and do not prove persistence.
- Production Temporal namespace: `sovops-m6-prd.hbbat`. Active workflow: `E-049309-002:fa-reporting-auditing-setup:1788231149743`; run ID `01a05ae1-ea40-7871-9980-9bff3b3d9a77`. Started 01-Sep-2026 09:52:30 GMT+7.
- All 331 history event summaries were inspected using the 500-events page size. Last event was Workflow Task Completed on 18-Sep-2026 07:06:53 GMT+7. There were no taskReply/taskReplyUpdate completion events in this active run. Earlier workflow-task timeouts were followed by successful work; no pending activities were shown.
- DEV has multiple historical test/reset runs and a workflow completed on 05-Oct-2026 14:18:46 GMT+7. Thus DEV is not using the same persisted state or workflow history as production.
- Downloaded deployed frontend bundles (main-IXESWYUJ.js, chunk-EFIO4FI6.js, chunk-GCAGL6MD.js, chunk-YWM4JYBN.js) confirm current production routes completion through lifecycle.complete -> updateTaskResponseV2 with wait:true, performs mandatory-field checks, and logs completion errors to console without a visible error message.
- The deployed lifecycle can return of(null) without an API request if the setup task or canComplete guard is missing/false. The same guard controls visibility of the current Complete Setup button, so this alone is not a confirmed explanation of the incident screenshot.

## Initial interpretation (superseded by follow-up evidence)

The active Temporal run contains no persisted completion request. This narrows investigation toward UI dispatch, API rejection/routing, or an instance/task mismatch before processing by this run. It does not establish which of these occurred, nor exclude requests targeting another run.

The values in the screenshot are not present in the inspected persisted production records; an autosave problem is a concrete line of investigation, not yet a proved cause. The current browser identity is Hoang (HOI), with read-only setup controls. Production disables the DEV user query-param impersonation path. The exact Continue action under Alice's authenticated identity was therefore not reproduced.

The initial investigation proposed capturing under Alice: failed financial-accounting PATCH requests; the task response POST method, endpoint, task ID, status and sanitized response; console message FA setup completion failed; and the current Cosmos instance/currentTasks/to/runId mapping. Do not complete or reset production workflows as a diagnostic shortcut.

## Source anchors

- `m6/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/components/financial-accounting-setup/financial-accounting-setup.component.ts`
- `m6/src/app/features/project/project-detail/fm-setup/fm-setup-lifecycle.service.ts`
- `sovops-m6-default/src/workflows/fa-reporting-auditing-setup.ts`

## Related

- [[M6 Project Workflows]]
- [[M6 FA Setup AEFS Loan Grant Completion Guard]]
- [[M6 FA Setup Edit Gating]]
- [[M6 FA Setup Country FM Standard Defaults]]
- [[M6 Browser Authenticated API Debugging]]

## Confirmed save diagnosis — follow-up on 2026-10-05

### Production telemetry

Application Insights `ain-sovops-m6-prd-sea`, app ID `77494a31-c672-493b-a005-bd1edaac63cb`, contains historical telemetry. Azure CLI `az monitor app-insights query` defaults to a one-hour outer query window; set `--offset 35d` explicitly. An initial claim that historical telemetry was unavailable was caused by this default, not actual retention.

For the six AEFS records listed below, all **92** item-scoped requests in that window returned **403**. Earliest: 2026-09-15T08:07:09.7329694Z; latest: 2026-10-05T05:38:43.6166144Z. Sample customDimensions explicitly identify HttpMethod=PATCH. Request telemetry success=True describes the Functions invocation completing normally; resultCode=403 is the actual HTTP outcome.

Record IDs: `dd33316b-6807-4277-949c-bbbb71564ec0`, `658516a4-0bb8-403a-b6fb-c684e763d8de`, `3f167d52-e5e1-4867-84ad-fe7f8e498297`, `2e9c0813-c55d-4cb2-ade6-c7db3fbfe096`, `59c64746-35d9-4dd4-b55a-70aeb69a40fe`, `4efafc7e-5b5c-403b-8462-a92532e76e6d`.

- 24-Sep-2026 14:47:48 GMT+7: PATCH record `dd33316b...` -> 403, operation `925e25caa16cc1f3c047f22ee383caad`, Functions execution 3.8992 ms.
- 05-Oct-2026 12:38:36 GMT+7: PATCH record `2e9c0813...` -> 403, operation `b59309bb89d31613f21207dbd05ddd87`, Functions execution 5.2666 ms.
- Correlated traces show only invocation start, request URL, and normal invocation completion. The API handler has a direct 403 Forbidden return at its role gate before dispatching PATCH; validation errors would return 400 and caught persistence exceptions return 500.

### Entra role mismatch

Read-only Microsoft Graph queries for workflow FM team user ID `6fc13f67-ebfd-4168-bf32-7988d706782d` show group-inherited assignments to:

- `app-sovops-m6-fn-prd`, application ID `49789338-7ef9-4b6e-9992-97645bc4cf7c`, service principal `a15d7077-963d-4373-96d1-d41ef17afcca`: **readers, viewers**.
- `app-sovops-m6-ui-prd`, service principal `f20f911b-36ac-4232-ae38-2027112ac344`: **readers, viewers**.

The Functions service principal defines readers, viewers, reviewers, and module-admin roles. The core PATCH role list accepts reviewers, country-sector-editor, module-admin, staff, super-users. Alice's current assignments contain no accepted write role. Historic token contents and exact request caller identity are not logged; current assignments corroborate the observed 403 failure.

`AuthService.checkModulePermissions` separately grants PROJECT_SETUP editing to FM staff/alternates, or PFFM members for migrated projects. `core.js` only enables its team-reviewer fallback for ref-doc, aefs-monitoring, apfs-monitoring; financial-accounting is absent. Thus frontend project-derived permission and backend token-role permission diverge.

DEV impersonation changes x-as-user, while hasRequiredRole reads roles from the actual caller bearer token. Testing DEV under `?user=QMF` as a developer does not replicate Alice's actual production authorization.

### Why the UI appears saved

`onFieldChange` calls updateModel before saveFinancialAccounting. The component subscribes to autosave without an error callback or rollback. A 403 therefore leaves the selected auditor type and standards in the local model, so local completion validation can appear satisfied despite no persisted update. This explains the screenshot/API disagreement and absence of update audit records. The deployed frontend builds PATCH operations with op=set, so missing JSON properties alone do not require a replace operation and are not the observed blocker.

### Remediation boundary

Align backend Financial Accounting write authorization with the intended FM team/PFFM project setup policy, using scoped checks rather than allowing all readers to write. Also surface autosave failures and prevent successful-looking completion from unsaved local values. Any Entra permission change requires a separate, explicit authorization; none was attempted. Check the task completion endpoint's RBAC as well when validating the fix, since it also has an authorization gate.

### Access limits

A direct read-only Cosmos query using AzureCliCredential was blocked by the account firewall. No firewall/access changes were made. An attempted CLI-authenticated Functions API read timed out. Findings rely on the authenticated browser API response, Audit Trail, App Insights telemetry, Graph app-role metadata, and inspected source/deployed frontend code.

### Additional source anchors

- `m6-functions/src/functions/core.js:194` and `:225` — PATCH role list and Forbidden gate.
- `m6-functions/src/functions/core.js:68` — enabled team-role fallback containers.
- `m6-functions/src/services/reviewerTeamRoleService.js` — fallback policy.
- `m6-functions/node_modules/@asiandevbank/common-api-ts/dist/security/rbac.js` — roles from actual bearer token.
- `m6/src/app/core/services/auth.service.ts:232` — FM team/PFFM PROJECT_SETUP permissions.
- `m6/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/components/financial-accounting-setup/financial-accounting-setup.component.ts:892` and `:950` — optimistic update and unhandled autosave subscription.

## Current branch analysis — 2026-10-06

User requested code-only follow-up and no further production API calls. Inspected clean frontend branch `fix/1509927` and Functions branch `feat/apfs-start-stage-selector`. Production evidence remains the snapshot and telemetry collected on 2026-10-05; no assertion of a fresh production read on 2026-10-06.

- Current branches retain the authorization mismatch and optimistic autosave behavior described above.
- A local harness loaded the current core PATCH role map and executed the installed common-api RBAC implementation using synthetic test tokens: readers/viewers -> false; reviewers -> true; module-admin -> true. No request was sent to production.
- The current TypeScript diff helpers were transpiled and run locally against a migrated-record shape with a newly selected auditor-type:private. Result: diff includes aefsAuditorType and buildUpdateOperations generates op=set, path=/aefsAuditorType, value=auditor-type:private. This rules out omission of that field by these helpers for this input; it does not substitute for an end-to-end authenticated write test.
- Adding financial-accounting to REVIEWER_TEAM_ROLE_CONTAINERS alone is insufficient for a pure FM team/PFFM caller. reviewerTeamRoleService checks only team-role:project-analyst and team-role:project-team-leader, and is not project-scoped. The intended fix needs a project-scoped FM setup authorization policy, not reuse of that fallback without review.
- Autosave subscribes without an error callback or rollback, and completion validation reads local tableData. Persisted completion validation and task-response authorization remain separate checks; do not attribute every Continue failure to the same PATCH without its request evidence.

No repository source files or production permissions/data were changed.

## Entra comparison: QMF versus MKL — 2026-10-06

Fresh read-only Microsoft Graph comparison, requested by the user; no production business API requests or role changes. Advanced user lookup (ConsistencyLevel=eventual, $count=true) resolves MKL to Mikael R. Andersson, object ID 537f4e20-5975-4722-a0b0-f248c3ead9b8. Re-read QMF assignments in the same pass.

| User | M6 Functions production app roles | M6 UI production app roles |
| --- | --- | --- |
| Alice Mu Feng / QMF | readers, viewers | readers, viewers |
| Mikael R. Andersson / MKL | readers, viewers, reviewers | readers, viewers, reviewers |

MKL additionally inherits reviewers from group `SovOps M6 Reviewer` (cce23b40-bec5-41fe-8968-27b4ba069c0c). It assigns Functions reviewers role 58d41d70-dae9-ed2a-e9ca-6e41d4e6a464 and UI reviewers role f7d2119f-f70b-844c-a422-2e36f23db5e3. This group assignment is absent from QMF appRoleAssignments results. Functions appRole definitions were re-read and confirm the mapping.

The current core PATCH gate accepts reviewers, so this assignment difference explains why MKL is expected to pass token-role authorization while QMF is expected to fail. These are directory assignments, not captured runtime access-token claims. No PATCH was tested under MKL and this comparison does not establish observed save success for MKL.

## LJA role check — 2026-10-07

Read-only Microsoft Graph lookup resolves LJA to Lilly Klara S. Garcia (5b60861f-ac71-4c48-8f67-be49ced73313). Current appRoleAssignments, mapped against freshly read appRole definitions, are readers, viewers, reviewers on both app-sovops-m6-fn-prd and app-sovops-m6-ui-prd. The reviewers assignments are inherited through group cce23b40-bec5-41fe-8968-27b4ba069c0c, previously resolved to SovOps M6 Reviewer. This matches MKL's role set from 2026-10-06 and differs from QMF's readers/viewers-only result on that date. These are directory assignments, not inspected runtime token claims. No production business API calls or permission changes.
