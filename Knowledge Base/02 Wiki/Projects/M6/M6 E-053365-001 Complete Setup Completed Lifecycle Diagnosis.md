# M6 E-053365-001 Complete Setup Completed Lifecycle Diagnosis

## Production browser findings — 2026-10-23

Read-only inspection of the user's existing authenticated Chrome tab began at APFS Monitoring and navigated to Financial Accounting, Reporting and Auditing > Setup. Three agency rows were present, controls disabled, Complete Setup absent. The displayed last update was 30-Sep-2026 09:45 AM.

Fresh Network responses after reload returned HTTP 200 for the FA setup instance and tasks. Instance `E-053365-001:fa-reporting-auditing-setup:1788231148997` is at stage `complete`, status/displayStatus `Completed`, with `completed: true`, `currentTasks: []`, and actualCompletedDate/actualCompletionDate `1790736330` (30-Sep-2026 09:45:30 UTC+7).

Task `528ec78c-b1cb-484e-861a-bb136a622934` is at `qa-review`, status/displayStatus `Completed`. Its trail records `start` at `1790736152` (09:42:32 UTC+7) and `complete` at `1790736330` (09:45:30 UTC+7), both by `c0094b0d-240b-473e-9ebe-5a36fb69816d`, which matches task.to/recipient and persisted fmTeamMemberId. The page header shows current Project FM Team Member Jan Flores; mapping that name to the historical actor ID was not independently verified.

## Explanation

`FmSetupLifecycleService.canComplete` requires an unfinished, unlocked instance with an active normal-stage setup task and eligible recipient. The component's showCompleteSetupAction additionally requires agencies. A completed instance fails eligibility irrespective of FM Team identity. The component canEdit also immediately returns false when lifecycle.completed is true. This explains both the missing button and disabled fields without requiring a permissions defect.

Complete Setup belongs to the Setup tab, rather than APFS Monitoring. No form data, workflow, assignment or source code was changed; reload and navigation were used to inspect current data. Reopening/resetting a completed setup would be a separate action requiring business intent.

## Source anchors

- m6/src/app/features/project/project-detail/fm-setup/fm-setup-lifecycle.service.ts: completed, currentSetupTask, canComplete.
- m6/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/components/financial-accounting-setup/financial-accounting-setup.component.ts: canEdit and showCompleteSetupAction.

## Related

[[M6 Project Workflows]] · [[M6 FA Setup Edit Gating]] · [[M6 FA Setup Complete Alternate Eligibility]] · [[M6 E-052045-001 Complete Setup Session Diagnosis]]

## User correction: Reset FA button — 2026-10-23

The user clarified that the intended issue is Reset FA, not Complete Setup. The completion finding above remains valid but does not explain the Reset button absence: completion is a prerequisite for the business Reset button.

Verified deployed public bundles from the current browser asset inventory, not just local branches: `chunk-CEXNEI4R.js` includes both Reset FA Workflow (test-only) and Reset Financial accounting Setup (business action). The business button renders when `canResetSetup() && lifecycle.completed()`. Its permission is `canResetSetup = computed(() => authService.isCurrentUserFmTeamMember())`.

Deployed shared bundle `chunk-7DU7XJ46.js` checks a nonempty current `api.user.immutableId`, then projectTeamMembers filtered to FM primary/alternate role/title, matching staffNetworkId case-insensitively or graphUserId against current user impersonating/id. Generic FM access or workflow task assignment alone does not satisfy it.

The Setup instance is Completed and the business Reset button is absent in the inspected session. Together with deployed rendering logic, this points to the FM membership predicate failing in that session. Exact current user identity and raw team membership state were not obtained; wrong-session identity, missing team mapping and loading/reactivity timing are not distinguished. Do not claim confirmed Jan Flores-specific failure.

The local origin/prd reference is stale relative to deployed content: it still contains only the test Reset FA Workflow behind environment != prd and development-team guard. Initial suspicion that production lacked business Reset was disproved by deployed bundle inspection. Current working branch dev-with-reset-fa-button matches the business Reset gate. No reset or application data/code mutation was performed.

## Jan Flores clarification and inspected-session evidence — 2026-10-23

User states they are using Jan Flores. Read-only evidence from the inspected M6 Chrome tab instead shows startup console `immutable id: HOI` at 2026-10-23T06:51:42.652Z; no `changing userId` console entry; notifications and Graph photo requests use `3a3dacc6-527d-4f7d-8c6f-095147d0b8e9`.

Network Response data for reference/user maps Jan Flores to `c0094b0d-240b-473e-9ebe-5a36fb69816d`, sAMAccountName `G1F`. M3 merged response independently has onPremiseId `G1F` for Jan. The project's core/fm-team response has that same Graph ID in an active primary FM record (`alternate: false`, role `fm-team-members-role:financial-management-team-member`). Thus persisted assignment to Jan is present; no evidence supports changing assignment.

The inspected session's identity differs from Jan's known identity. This explains the absence under HOI, but is not a reproduction under Jan's actual login. Asked whether Jan is being impersonated in this tab, is using another browser/profile, or is the reporter. Do not claim a Jan-specific root cause or recommend reset/reassignment on current evidence. The user attachment shows ServiceNow Record not found, rather than an M6 identity. DevTools was closed after read-only checks.

## Reporter clarification and ticket screenshots — 2026-10-23

User clarified Jan is the reporter, not the identity logged into the inspected browser. Therefore HOI absence is expected and must not be called the root cause of Jan's report.

Read the existing support ticket ITN1000164 in the user's browser. The report identifies affected user Grace Jan Flores/G1F and says both Reset Financial Accounting Setup and APFS/AEFS monitoring deletion are missing. Jan's 23-Oct-2026 13:14 attachment image (2).png shows Setup with the Setup header and no visible Reset action; image (3).png shows APFS Monitoring. No actions, comments, assignments or data were changed. Ticket references ADO 1534106, but that item was not read or modified.

Code review finds the business Reset and monitoring delete columns use the same isCurrentUserFmTeamMember predicate. Persisted primary membership, M3 G1F and reference-user identity are consistent. A direct Jan session is required to distinguish missing/stale browser identity, runtime team mapping, and loading state. The inspected HOI session cannot establish a Jan-specific defect.

AppComponent._handleLogin reuses a valid cached USER_ID as api.user.immutableId and only retrieves Graph onPremisesSamAccountName when that cache is absent/invalid. This is a candidate stale-account mechanism, not proven for Jan. No account switch, cache clearing, impersonation, reset or data repair was performed.
