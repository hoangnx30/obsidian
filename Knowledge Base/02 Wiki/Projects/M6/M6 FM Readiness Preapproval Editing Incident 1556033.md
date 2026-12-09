---
type: incident
status: prd-pr-open
created: 2026-11-19
updated: 2026-11-20
tags:
  - m6/workflows
  - m6/fm-readiness
---

# M6 FM Readiness Preapproval Editing Incident 1556033

## Scope

[Incident 1556033](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1556033), project E-060157-001: the FMS cannot edit FM Readiness or upload evidence while the project remains Processing | Submitted for Approval. The incident's original description also mentions Pending Approval/self-assigned approver; the later work-item comment and user request specifically ask to restore editing. Approver assignment is not changed by this fix.

## Cause and correction

`m6/src/app/features/project/project-detail/fm-readiness/rrp-approval/rrp-approval.component.ts` used `isProjectInProcessingAndProcessing()` in `canEdit()`. It admitted only display stage Processing plus display status Processing. Both FM Ready/Remarks field editability and evidence-upload visibility consume `canEdit()`, so Submitted for Approval was denied before project approval.

The local correction admits Processing or Submitted for Approval status within Processing stage, reusing `CORE_PROJECT_STATUS` and `coreProjectStatusTextMap`. The helper becomes `isProjectInProcessingBeforeApproval()`.

Preserved restrictions:
- Project Setup UPDATE authorization.
- FM activity disabled/completed locks through `DueDiligenceLockService`.
- Existing approval-milestone actual-completion lock.
- Approved status, Administration/non-Processing stages, and other previously blocked statuses remain read-only.
- Evidence presence still determines whether Upload or Delete is shown.

The shared due-diligence policy, backend authorization, Temporal workflows, task assignees and workflow transitions are unchanged. A future Submitted for Approval record with a completed approval milestone can still be locked by the existing shared policy; this incident fix does not override that policy.

## Verification

- Before fix: focused suite 1 failed / 16 passed; the new regression returned false for both editing and evidence upload under Processing | Submitted for Approval.
- After fix: 59 focused tests passed across RRP approval, FM readiness service and due-diligence lock service.
- `npm run build` passed; warnings report initial/style budgets and Moment CommonJS dependencies.
- Scoped ESLint and Prettier checks passed.
- Isolated interactive Chromium smoke rendered the actual component evidence template/table with local project, permission and API fixtures. Clicked + Document and observed the real Add Evidence Document / Link dialog with Browse File. Cancelled; toggled Approved, Administration, no UPDATE permission, and activity lock: zero upload links. Returned to Submitted for Approval: all five upload links restored. No browser errors during that interaction.
- The isolated smoke omitted unrelated rule-backed field columns. It did not upload to live SharePoint or verify the authenticated production project. Temporary harness/config removed and browser/service closed.

## Delivery boundary

DEV [PR112002](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112002) is completed (merge `a1638d448`). PRD [PR112161](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112161) is Active/non-draft and linked to incident1556033. No production merge, autocomplete, deployment, approval action or data mutation was performed.

## Related

- [[M6 Project Workflows]]
- [[M6 Operations and Testing]]

## Final regression run

`npm test` completed successfully after removing the throwaway harness: **3,070 passed, 17 skipped**. Existing test output includes date-adapter/accessibility warnings and the M3 fallback fixture's HTTP error; no failed tests.

## DEV pull request — 2026-11-19

- PR: [112002 — allow editing while submitted for approval](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112002).
- Source: `fix/1556033-fm-readiness-preapproval`; target: `dev`; commit: `c73750394bfbda2a322d8ba986ca30834daf9ece`.
- Created in `.worktrees/m6-1556033-dev` from current `origin/dev` (`d2fa3e91bc7cce9bf095318fd59e2c172c6b1e21`), rather than publishing from the original checkout35commits behind. Original checkout and local edits preserved.
- Full target-based suite: **3,079 passed, 17 skipped**. Production build, focused lint/format and commit hooks passed. Both changed files are byte-identical to the source exercised by the earlier browser smoke.
- Azure DevOps read-back confirmed Active/non-draft, target `refs/heads/dev`, linked work item1556033, source commit `c73750394` and exactly the component/spec files. Autocomplete not enabled; not merged or deployed.

## PRD backport compatibility — 2026-11-20

Prepared `.worktrees/m6-1556033-prd` / `fix/1556033-fm-readiness-preapproval-prd` from current `origin/prd` (`1308ccf73`). Cherry-picking only DEV commit `c73750394` encountered a component conflict because PRD retains the single-argument `DueDiligenceLockService.isLocked(milestoneId)` API and does not have the DEV-only FM Activity Setup integration. Resolution preserves PRD's existing one-argument approval-milestone guard and applies only the Processing/Submitted for Approval status change.

The corresponding DEV-only activity-lock regression is adapted to exercise the real PRD approval-milestone lock: emit a Processing/Submitted for Approval project reference with a completed approval milestone, then assert edit/upload remain denied. No shared service, workflow or DEV-only feature is promoted.

## PRD pull request — 2026-11-20

- [PR112161](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112161): `fix/1556033-fm-readiness-preapproval-prd` → `prd`, commit `9f454f7341e058ea118916ee5464dc30ca4d64e5`, base `1308ccf73ee355f47f2fefa09e850c8c82d0c6a9`.
- PRD full suite: **2,236 passed, 21 skipped**. Production build, scoped ESLint/Prettier and commit hooks passed. Build retains budget/Moment CommonJS warnings.
- Fresh isolated browser smoke ran the PRD evidence template/table and real dialog with local project/API fixtures. + Document opened the upload dialog; Approved, Administration, missing UPDATE permission and completed approval milestone hid all links; Submitted for Approval restored five links. Corrected fixture interaction had no browser errors. No live upload; unrelated rule-backed columns omitted.
- Temporary smoke files removed; browser/service closed. Azure DevOps read-back confirmed Active/non-draft, correct target/source commit, linked work item1556033 and exactly two component/spec files.
- Original checkout preserved. No DEV-only FM Activity Setup promotion, production merge, autocomplete or deployment.
