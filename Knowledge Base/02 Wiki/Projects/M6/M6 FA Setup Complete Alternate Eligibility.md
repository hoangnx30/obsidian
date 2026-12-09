# M6 FA Setup Complete Alternate Eligibility

## Previous behavior inspected 2026-10-07

The Financial Accounting, Reporting and Auditing Setup Complete Setup action is based on direct task assignment, rather than FM Team Alternate membership. `FmSetupLifecycleService.canComplete` requires an unfinished, unlocked instance, an active normal-stage task (`qa-review` for FA setup), and a current-user match in `task.to`. The page additionally requires at least one agency. Missing required fields disable the visible action.

The component spec explicitly includes `hides Complete Setup eligibility from an alternate FM member`, using an alternate user and a setup task assigned only to the primary FM member. Thus an alternate is not eligible solely because of their alternate role; an alternate explicitly included in task assignees may satisfy this condition.

The local workflow definition sends the qa-review assignment notification to `fmTeamMemberId`, with `fmTeamMemberAlternateIds` in CC. Notification CC does not grant task assignment.

## Evidence and limits

- `m6/src/app/features/project/project-detail/fm-setup/fm-setup-lifecycle.service.ts`: `canComplete` and `isTaskAssignee`.
- `m6/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/components/financial-accounting-setup/financial-accounting-setup.component.ts`: `showCompleteSetupAction`.
- The matching component spec contains explicit alternate exclusion coverage; tests were inspected, not run.
- The provided dev URL for project E-053421-001 with user LJA redirected to ADB authentication. Live deployed code and project task assignment were not verified.
- No implementation or permission change requested or made.

## Related

[[M6 FA Setup Edit Gating]] distinguishes edit permission from completion eligibility. See also [[M6 Project Workflows]].

## Implemented alternate completion 2026-10-07

At user request, FA Setup now permits the assigned FM member or an alternate listed in the persisted setup task `from.inputs.fmTeamMemberAlternateIds` (comma-separated IDs or array). Legacy `fmTeamMemberAlternateId` is supported if the plural field is absent; an explicitly cleared plural field does not restore an old singular alternate.

`FaSetupLifecycleService` overrides completion recipient matching while the shared lifecycle retains direct-assignee behavior for other setup flows. Frontend identifier matching continues to support impersonation and user-map aliases. Complete Setup still requires an unfinished, unlocked normal-stage task and agencies, with required fields checked by the component. Unlock and auto-start assignment checks remain unchanged.

The backend responseV2 endpoint accepts these persisted alternates only for FA Setup `qa-review` completion. Request-supplied alternate IDs cannot grant permission. Existing role and action checks remain in place. No task reassignment, workflow-definition migration, or Temporal worker change is required for tasks already carrying alternate inputs.

Validation: backend regression tests initially returned 403 for both string/array alternates. After implementation, 29 backend tests passed (endpoint and workflow utility suites), and 48 Angular tests passed (FA lifecycle, UCSR lifecycle, shared workflow utils). TypeScript spec compilation and focused ESLint passed. Angular initially aborted within the sandbox; ChromeHeadless tests passed outside it using one build worker. Live dev deployment was not performed.

## Pull requests into dev

- [m6 frontend #106015](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/106015), commit `33d8b208`.
- [m6-functions backend #106014](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/106014), commit `cb107354`.

Both PRs use `fix/fm-alternate-complete-setup` from latest dev, with companion links and Markdown validation descriptions. Revalidated 48 Angular and 29 backend tests on these branches. PRs created active, not merged.

## Reset input follow-up

The backend PR now also refreshes current project alternates on FA reset so historical missing/stale inputs do not keep eligible alternates from completing the replacement task. See [[M6 FA Setup Reset Alternate Resolution]].

## Production PRs for ticket 1510975 — 2026-10-16

User requested only the Complete Setup alternate authorization and FA reset changes for prd, excluding the standalone backfill/output scripts. Ticket 1510975 (ITN0989642) confirms E-053421-001 alternate Lilly can edit setup but cannot see Complete Setup.

The original dev PRs #106015/#106014 are now completed. Created isolated branches from current origin/prd and cherry-picked only the feature commits; primary checkouts contain unrelated work and were not changed.

- [Frontend m6 #107372](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/107372), commit b2f18a198, source 33d8b208.
- [Backend m6-functions #107371](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/107371), commits 8d74714b/a8c37b01, sources cb107354/7a7e9a86. Includes [[M6 FA Setup Reset Alternate Resolution]].

Both target prd, associate work item 1510975, link their companion PR and have Markdown descriptions with validation. 48 Angular tests and 111 backend tests passed on the prd-based branches. TypeScript spec compilation, focused lint and diff checks passed. No merge, deployment, workflow reset or data patch was performed. Missing alternate inputs on existing instances/tasks still require separate backfill or reset.

Temporary worktrees: /private/tmp/m6-1510975-prd and /private/tmp/m6-functions-1510975-prd. Branch name in each repository: fix/1510975-fm-alternate-complete-setup-prd.
