# M6 E-051264-001 APFS Documents Permission Bypass

## Production observation — 2026-10-20

Read-only investigation through the user’s authenticated Chrome UI and DevTools Network Response pane. No production records or source code changed.

- Project: `E-051264-001`; monitoring: `93b3c953-fc71-48b0-8374-67859f491c53`; agency: KazAvtoZhol; fiscal year 2025.
- Documents Upload task `f5399073-d17f-4914-8afb-ff68f763dd65` has raw `status: Reuploaded Additional Document` and `displayStatus: Completed`. The screen therefore shows Completed although the raw status selects the additional-document exception.
- `core/apfs-doc-request` returns pending request `4970fafc-f6be-416b-be42-929f41089af7`: “Audit Opinion on the Use of Loan funds is required.”
- `core/apfs-monitoring` returns `isUploadCompleted: false`, `submissionStatus: submission-status:not-yet-submitted`, `reviewedStatus: reviewed-status:not-yet-reviewed`, and `properties.migrated: true`. The rendered page shows Submitted and Under Review; rendered labels must not be substituted for these raw fields.
- DOM inspection confirms New Document / Link, both calendar controls and both delete buttons have `disabled: false`; document-type fields are editable. Audited Financial Statements Review is rendered In Progress.

## Cause

In `m6/src/app/features/project/project-detail/apfs/apfs-submission-review-monitoring/apfs-submission-review-monitoring.component.ts`, `disabledUploadDocuments` (lines 678–730 at inspection) returns false at lines 704–709 when the upload task raw status is Reuploaded Additional Document and a pending request exists. Both conditions match this production record. The early return bypasses the final `lacksPermission` result and subsequent workflow/processing locks.

The template binds New Document / Link to `[disabled]="disabledUploadDocuments()"` and the Documents child to `[canEdit]="!disabledUploadDocuments()"`. The child uses canEdit for Document Type, Actual Submission Date and Delete. This explains why all controls open together.

## Correction direction and limits

Preserve authorization checks before allowing the additional-document exception. A pending request should enable only permitted uploaders, subject to applicable processing/source locks. A Completed display label alone is insufficient to decide whether additional uploads are valid. Do not delete the pending request or alter production flags solely to hide this UI symptom. No implementation or backend authorization verification was requested/performed in this investigation. Production bundle equivalence with local source was not independently verified; the observed data exactly matches the local enabling branch.

## Related

- [[M6 Project Analyst Workflow Authorization]]
- [[M6 APFS AEFS Upload Completion Actions]]
- [[M6 Project Workflows]]

## Local correction — 2026-10-20

User confirmed that pending additional-document requests must respect the same permissions as Documents Upload. Changed the additional-request branch in `disabledUploadDocuments` from unconditional `return false` to `return lacksPermission`. Existing FM Team, Project Team Leader and Project Analyst authorization is reused; no new permission policy is introduced. All add/edit/delete controls already consume this computed value.

Updated the regression test that previously permitted an unauthorized user and added an authorized-user case. Before the fix, ChromeHeadless reported 1 failed / 117 passed, with the unauthorized case returning false instead of true. After the fix, all 118 component logic tests passed and ESLint passed for both edited files. No templates changed.

Validation used Node 22.14.0, `NG_BUILD_MAX_WORKERS=2` and `NODE_OPTIONS=--max-old-space-size=8192`, outside the sandbox. The standard test compilation was blocked by an unrelated untracked financial-accounting utility importing an unexported constant; a temporary tsconfig scoped compilation to the APFS component spec and declarations. This temporary file was removed afterward. No unrelated workspace files changed. Source fix remains local and has not been deployed; live production behavior will change only after release.

## Pull requests — 2026-10-20

- [DEV PR 107802](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/107802), source `fix/apfs-document-permissions-dev`, commit `34c40eac28e13f1627612dd2229c739f51cb6f03`.
- [PRD PR 107803](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/107803), source `fix/apfs-document-permissions-prd`, commit `b2a1ca8ab2c68fb451d9753bf962b6bd3c15dde0`.

Both PRs are active, non-draft, and contain only the two APFS component/logic-test files. Each branch was created from its latest remote target and independently passed all 118 component tests plus ESLint. No merge or autocomplete was requested or enabled. Temporary test configurations and worktrees were removed; original workspace edits were preserved.
