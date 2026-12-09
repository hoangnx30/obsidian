---
type: synthesis
status: active
created: 2026-08-13
updated: 2026-11-23
tags:
  - knowledge-base/project
  - m6/workflows
---

# M6 Project Workflows

The project-detail area in `m6/` is the largest workflow surface in the workspace. It combines workflow state, reviewer/preparer semantics, document upload, resubmission, monitoring pages, and several project-specific business processes.

## Workflow Families

- PPRA / project preliminary risk
- FMA / financial management assessment
- FA / financial analysis
- FM readiness
- FM setup, including reporting/auditing, covenants, and monitoring pages
- APFS and AEFS monitoring and review flows
- FM reassessment
- FM team nomination and follow-on workflow creation

These families are not implemented uniformly. Some use the shared project-detail facade and strategy pattern; others use dedicated services and monitoring components.

## Shared Semantics

- Workflow rows are reconstructed from instance and task trails, not only current status.
- Preparer and reviewer can come from task inputs, trail history, or reassignment history.
- Returned tasks may reuse previous data rather than starting a new workflow instance.
- `Not Started` tasks often represent pre-created work to update rather than replace.
- Task action dialogs may submit a task response or start a new workflow depending on state.

## Frontend Anchors

- `m6/src/app/features/project/project-detail/project-preliminary/`
- `m6/src/app/features/project/project-detail/financial-management-assessment/`
- `m6/src/app/features/project/project-detail/financial-analysis/`
- `m6/src/app/features/project/project-detail/apfs/`
- `m6/src/app/features/project/project-detail/aefs/`
- `m6/src/app/features/project/project-detail/fm-setup/`
- `m6/src/app/features/project/project-detail/fm-team-nomination/`
- `m6/src/app/features/project/project-detail/fm-reassessment/`

## Backend and Temporal Anchors

`m6-functions/src/functions/workflow/` contains workflow APIs including create, start, get, update, task get, and task response operations.

`sovops-m6-default/src/workflows/` contains durable workflow definitions for project preliminary risk, financial management assessment, financial analysis, APFS, AEFS, FM team nomination, UCSR, UCSR monitoring, and FM reassessment.

## Change Risks

- Navigation and page state can determine workflow code selection.
- APFS and AEFS are sensitive to stale task state, SignalR refreshes, review dialogs, and document upload behavior.
- Workflow tests should cover mapping, routing, task ownership, state transitions, and resubmission behavior rather than rendering alone.

## APFS Monitoring Page Reminder Generation Disabled

User clarified on 2026-11-23 that **only reminder-letter generation** should be disabled in `ApfsSubmissionReviewMonitoringComponent`. PR112374 is corrected in place; its initial all-document removal is superseded.

The net component change removes the reminder generation effect, its initiation/accounting-retry state, and its private helper methods. Deferment response letter, deferment memo (including queued resubmission regeneration), and follow-up generation remain unchanged from the original DEV implementation. The component still calls `ApfsSubmissionReviewMonitoringService.generateDocument` for those non-reminder documents.

Shared service, API/backend/Temporal behavior, accounting/monitoring loading, workflow actions, document links, and SignalR ready-refresh handlers remain unchanged. This is not a global reminder-generation shutdown.

“Accounting context” here means the existing `FinancialAccountingSetupService.agencies()` and `financialAccountings()` data, not a deleted model or data source. Removed `hasAccountingContextForMonitoringRecord` checked for both records matching the monitoring `agencyId`; `requestAccountingContextLoad` and its flag issued a guarded load for the reminder effect. The normal constructor `accountingService.loadData(project.id, projectNumber)` remains. The shared generation service still runs `ensureAccountingContextLoaded` (nonempty collection check/load) and then verifies the exact agency/accounting pair before generating non-reminder documents.

Actual-source constructor/effect smoke confirms no reminder request in any of four stages, while response review requests `deferment-response-letter`, submitted deferment approval requests `deferment-memo`, and follow-up review requests `apfs-follow-up-letter`. Non-reminder loading remains active; reminder generation loading is not raised. No live authenticated page verification performed.

Corrected-scope verification: 120 focused component tests and 3,054 full frontend tests passed (17 skipped); production build and scoped ESLint/Prettier passed. Build retains bundle/style-budget and Moment CommonJS warnings. The typed stage matrix checks that only the appropriate non-reminder document is requested and that reminder loading stays false.

[DEV PR112374](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112374) targets `dev` from `fix/apfs-disable-page-document-generation`. Original unrelated local FM Readiness changes remain untouched; the owned APFS local diff is corrected too.

Correction published as commit `22d903dd14b081a5ff1b16d8e22eb6ed381c4399`. DEV PR112374 is now merged as `329723cd20c91d2283a508811a88fbcc1de305bf`; Azure confirms source-branch deletion. The requested PRD backport applies the net reminder-only diff onto `origin/prd` (`2a88316`), not the initial broad-removal commit.

Published [PRD PR112380](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112380), commit `9f5445ef096edeffdd6d3d387d3098311b744490`, branch `fix/apfs-disable-reminder-generation-prd`, based on `2a88316ee5491eefed39e797077df5d7253a9142`. Exactly the same two APFS files and reminder-only net change; no unrelated DEV changes. Fresh PRD verification passed 120 focused and 2,238 full frontend tests (21 skipped), production build, scoped ESLint/Prettier, normal hooks and the four-stage actual-source smoke. Azure confirms Active/non-draft, target `prd`, expected source commit, two files and successful merge preview. No auto-complete, PRD merge or deployment performed. Temporary smoke/worktree removed; original local edits untouched.

See [[M6 Architecture Overview]] for frontend/backend ownership boundaries.

## Evidence

- `openwiki/domains/project-workflows.md`
- `openwiki/architecture/overview.md`
- Raw source folder: `Knowledge Base/01 Sources/raw/M6 OpenWiki/`.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Sovereign Operations Management]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Architecture Overview]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Country and Reporting Flows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Operations and Testing]]

