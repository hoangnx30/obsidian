# M6 E-053264-001 APFS Upload Permission Investigation

## Read-only production evidence — 2026-10-30

Monitoring `f39c9514-ec02-4e96-ab94-3b3521c12403`, Federal Bank, fiscal year 2026, project E-053264-001 (Maharashtra Agribusiness Network Project). Related incident: [1540240](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1540240), reporting disabled upload for three agencies on the project.

The inspected Chrome session logs `immutable id: HOI`. New Document / Link is disabled in this session. This is not direct reproduction as Mary and must not be described as such.

- `core/apfs-monitoring`: migrated true, submission-status:not-yet-submitted, reviewed-status:not-yet-reviewed; no isUploadCompleted, forResubmission or forResubmisson field returned.
- Task `47d4dbe6-44f2-424a-b1fd-312d50172d7c`: documents-upload, raw/display status In Progress, recipient/to/from.user/from.inputs.fmTeamMemberId all `670de386-1ad3-439c-be7a-3310a63c344e` (Mary Margareth M. Bernus); empty trail. Due 30 September 2026.
- M3 core/team row `4251860`: same user, financial-management-team-member, alternate false, team-status:active, start 2025-08-07.
- M6 core/fm-team row `ad0e774c0642b3fd0bb4af4b2cf9cb3c`: same user and publish.user, alternate false, status:active, nominated true, including the published snapshot.
- M3 reference/user resolves Mary to MOQ; active true. Both occurrences in the merged response use the same ID and onPremiseId.
- The audit-genie job query scoped to this monitoring returns a 2-byte response (consistent with an empty array); no processing job was shown.

## Authorization path and limits

`apfs-submission-review-monitoring.component.ts` disabledUploadDocuments calls AuthService.canAccess(workflow_actions, update) with fm-team, project-team-leader and project-analyst assignee roles, then applies processing/completion/resubmission/stage locks. Being the task recipient alone is not the upload permission check.

`project-api.service.ts` pickFmStaffs selects published active primary and alternates; getTeamMembersWithRoles carries role, staffNetworkId from user.onPremiseId and graphUserId from publish.user. `auth.service.ts` recognizes financial-management-team-member and checks staffNetworkId, with Graph ID fallback. These functions and the upload guard were also found in the live production JavaScript bundles; the relevant visible branches match local source.

Current persisted evidence supports Mary's assignment and identity mapping. It does not establish the cause of a disabled button in Mary's own session. Need direct refreshed MOQ session evidence and runtime permission/lock values before proposing a production data repair or permission change. No source or production data was changed. Do not grant module-admin or reset the workflow solely on this evidence.

## Related

- [[M6 Mary Bernus Production App Roles]]
- [[M6 Project Analyst Workflow Authorization]]
- [[M6 E-051264-001 APFS Documents Permission Bypass]]
- [[M6 Browser Authenticated API Debugging]]

## Reproduced frontend defect — 2026-10-30 follow-up

User clarified that the request is to diagnose the reporter's production failure using available evidence, not require their authenticated session. Investigation continued beyond the HOI observation.

Confirmed a state leak in ApfsSubmissionReviewMonitoringService: it is providedIn root and resets on projectDetailService.projectNumber changes. It does not reset on monitoring ID changes within the same project. loadData$ only assigns isUploadCompleted when the response has that property. The affected production record has no such property. If a previous APFS record sets the shared signal to true, opening this record leaves it true. disabledUploadDocuments then returns true even when authService.canAccess returns true.

Live production bundle `https://fm.sovops.adb.org/chunk-X63WXPSO.js` contains the same condition: `n?.isUploadCompleted!==void 0&&this.isUploadCompleted.set(n.isUploadCompleted)`. This verifies that the defect is deployed, not merely local.

An isolated diagnostic harness extracts the actual local loadData$ method and disabledUploadDocuments computed body with the TypeScript AST, runs the method with real RxJS and API fixture responses, and sets FM permission to true. No production application state or identity is changed.

- Direct load of the affected record: isUploadCompleted false; uploadDisabled false.
- Prior completed APFS then affected record: isUploadCompleted true; uploadDisabled true. The harness exits 1, reproducing the exact disabled-upload symptom for an authorized member.
- In-memory proposed correction, always assigning `data?.isUploadCompleted === true`: both cases yield false/false and exit 0. Source files were not modified.

Harness: `/private/tmp/m6-apfs-upload-repro.cjs`; commands `node /private/tmp/m6-apfs-upload-repro.cjs` and the same command with `--proposed-fix`.

This is a verified deployed defect and a concrete explanation consistent with the report. Mary's actual navigation history was not captured, so incident attribution remains conditional on that sequence. A full browser reload followed by opening the direct record URL clears the shared state and is a useful workaround/check. The durable correction is to derive completion from the current record on every load, with a regression test for same-project navigation from a completed record to a migrated record lacking the completion flag.

## Fix and dev pull request — 2026-10-30

Implemented unconditional completion-state assignment from the current response: `this.isUploadCompleted.set(data?.isUploadCompleted === true)`. The service keeps explicit completed records locked and clears stale completion for missing flags and empty results. Added three service regression tests, exercising sequential loads within one project and true/false transitions.

Before the fix, ChromeHeadless service tests reported 2 failed / 10 passed. After the fix, all 130 service/component logic tests passed; the focused coverage run also passed. ESLint, Prettier and diff whitespace checks passed. No template or production-data changes.

[Dev PR 109347](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/109347), branch `fix/apfs-upload-completion-state-dev`, commit `0c164e617`, target `dev`, associated incident #1540240. Active, non-draft; no merge or deployment performed. Original workspace's development-environment edit was preserved; implementation used an isolated temporary worktree.

## Production-targeted pull request — 2026-10-30

[PRD PR 109354](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/109354) targets `prd` from `fix/apfs-upload-completion-state-prd`, commit `90e981e7b183c023229c3c1e93aac6509b27c2ee`. Cherry-picked only the two-file fix and regression tests from dev PR #109347 onto origin/prd `b45cc54d9`; no conflicts. All 130 service/component tests passed with coverage on the prd base, along with ESLint, Prettier and diff whitespace checks. Associated incident #1540240. Active, non-draft; no merge, autocomplete or deployment requested/performed.
