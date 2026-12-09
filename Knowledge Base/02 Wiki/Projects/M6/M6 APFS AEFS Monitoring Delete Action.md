# M6 APFS AEFS Monitoring Delete Action

## Current policy — work item 1533502

This policy supersedes the due-date restrictions recorded below. The user explicitly confirmed that [work item 1533502](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1533502) replaces the 30 September 2025 cutoff and that fiscal year 2026 is included in the unrestricted group.

| For Fiscal Year Ended | Delete eligibility for project FM Team / alternate |
| --- | --- |
| Any year with submission/acceptance/rejection date or auditor opinion | Not offered |
| 2026 and later, with those fields empty | Offered by default after data loads |
| Before 2026, with those fields empty | Submission status missing/null or not-yet-submitted **OR** review status missing/null or not-yet-reviewed |
| Missing or malformed year | Not offered |

The latest user clarification adds a higher-priority guard: any populated persisted `actualSubmissionDate`, `acceptanceDate`, `rejectionDate`, or auditor opinion hides Delete, regardless of fiscal year or pending status. APFS uses `auditorOpinionApfs`; AEFS uses `auditorOpinion`, and either field blocks deletion when present. Only when this evidence is empty does the 2026+ default / historical raw status-OR rule apply. Null, undefined, whitespace, dash placeholders, `apfs-review-response:not-submitted` and `aefs-review-response:not-submitted` are treated as empty evidence. Display labels do not establish status eligibility, and FM Team membership/data readiness remain required.

Only the info icon beside the Actions column title shows the exact ticket advisory; the title is plain text and there are no per-row info icons: FM Staff should check actual eOps data that may not have migrated and request an AskIT datafix instead of deleting such a record.

The pure shared rule is `apfs/utils/monitoring-deletion.utils.ts`, with domain constants in `apfs.constants.ts`. Both services expose `deletionDataLoaded`, which becomes true only after monitoring, review, workflow and document data load successfully. The handler rechecks the latest grouped row (including resubmission children) and current FM Team membership before opening and after confirming deletion. Existing backend cleanup/authentication behavior is unchanged.

Validation: Angular development builds and 171 focused logic/service/existing component tests passed on both the working branch and the prd-based branch; lint/format/diff checks passed. No live deletion was executed. Current working-branch commit: `864dba6d`; dev PR commit: `542579fa1`; prd PR commit: `ff4a5f874`.

- [Dev PR 108138](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/108138)
- [Prd PR 108125](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/108125)
- [[M6 Monitoring Cleanup Preserve Item Option]]
- [[M6 Operations and Testing]]

## Historical implementation notes

## Behavior — 2026-10-22

The APFS Monitoring and AEFS Monitoring fiscal-year tables under FM Setup expose an Actions column with a delete icon per monitoring record. These are the `apfs-monitoring` / `aefs-monitoring` components, rather than the submission-review detail pages initially mentioned.

A confirmation identifies the fiscal year. The feature service sends `projectNumber` and `monitoringId` to `utils/cleanApfsMonitoringItem` or `utils/cleanAefsMonitoringItem`. Successful cleanup removes the selected row and resynchronizes agency sections; failures retain the row and show an error. Delete buttons are disabled while their feature's request runs.

## Authorization and lifecycle

Only the two item-scoped cleanup operations bypass the internal developer allowlist's HTTP 403 response. Missing authentication (HTTP 401) remains blocked. All other utils, including project-wide cleanup, keep their existing developer restrictions. The existing Functions key and upstream authentication infrastructure remain in use.

Cleanup reuses the existing utility without changing its lifecycle semantics: remove monitoring/review records, applicable audit history, jobs, workflow tasks, notifications and instances, and related cache entries. The existing Temporal helper force-terminates matching instance executions on a best-effort basis; no new workflow starts. No live deletion is performed during development validation.

## Related

- [[M6 Monitoring Cleanup Preserve Item Option]]
- [[M6 Internal Dev Caller Authorization Helpers]]
- [[M6 Operations and Testing]]

## Pull requests — 2026-10-22

All current frontend changes include moving Reset FA Workflow outside the developer-only test buttons.

| Repository | dev | prd |
| --- | --- | --- |
| m6 | [108124](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/108124) | [108125](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/108125) |
| m6-functions | [108122](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/108122) | [108123](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/108123) |

Production branches were created directly from current `origin/prd` and received only these changes. Production cleanup lacks the dev preserve-item option, so the production authorization test asserts its existing three-argument cleanup contract. Production frontend development build and 10 ChromeHeadless service tests passed; production backend authorization/API suite passed 11 tests. Commit hooks passed on dev. All four PRs are active with successful mergeability checks, without merge or autocomplete being requested.

## FM Team visibility — 2026-10-22

The entire Actions/delete column is now visible only to the current project's primary or alternate FM Team member. Both tables use `AuthService.isCurrentUserFmTeamMember()`, reusing existing FM role/title/network ID and Graph ID membership matching. Team-leader access or development-team status alone does not grant visibility. The delete handler checks membership both before opening confirmation and after confirmation. This is frontend visibility/handler gating; the backend authentication contract above remains unchanged.

The existing working branch already had the helper from the user's FA reset work; the isolated dev/prd patches add the same small shared helper where absent. The user's `dev-with-reset-fa-button` branch retains the fix as commit `b9fd043e`; other local reset changes were not propagated into the permission-only dev follow-up.

Dev feature PR 108124 was already merged. Follow-up [dev PR 108138](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/108138) carries the permission restriction. Existing [prd PR 108125](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/108125) is updated with commit `b308a9f2`. Working-branch and updated production builds passed; 31 auth/monitoring service tests passed in ChromeHeadless on both. No live cleanup was executed.

## Due-date eligibility — 2026-10-22

Both APFS and AEFS Monitoring hide the per-record deletion button unless the due date falls in 2025 or later. The cutoff uses due date, not fiscal-year-ended. Missing or invalid due dates are also ineligible. FM Team membership remains necessary for the Actions column, and both membership and due-date eligibility are checked before opening confirmation and after confirmation.

The shared `isMonitoringItemDueDateDeletable` helper lives in `apfs/utils/apfs-date.utils.ts`, reuses `parseDateInput`, and compares against `MONITORING_ITEM_DELETION_MIN_DUE_YEAR` in `apfs.constants.ts`. Existing parsing supports date strings and Unix seconds/milliseconds. Frontend visibility/handler gating does not change backend cleanup authorization.

Working-branch build/lint and 62 date/deletion tests passed. The fix is carried by existing dev PR 108138 and prd PR 108125. Working-branch commit: `3ef21de1`; dev PR commit: `f2fe5934d`; production PR commit: `46bd78645`.

## Corrected cutoff: 30 September 2025 — 2026-10-22

This supersedes the earlier 1 January 2025 cutoff. Per the clarified requirement, deletion is offered only when the due date is on or after **30 September 2025**. A due date of 29 September is blocked, while exactly 30 September is eligible. FM Team membership and valid due-date requirements remain. Both APFS and AEFS use the shared helper, which compares parsed dates against `MONITORING_ITEM_DELETION_MIN_DUE_DATE = '2025-09-30'`.

Boundary tests cover before/on/after the cutoff, local midnight and Unix seconds/milliseconds. The updated 62-test date/deletion suite and lint/format checks passed. Commit `d3e9dfb2` is propagated to existing dev PR 108138 and prd PR 108125.

## Shared tooltip and icon styling — 2026-10-22

Both monitoring tables now use the existing `common-ui-ng` `[tooltipText]` directive for the historical eOps information icon and the delete button tooltip. The info icon uses the existing `field-tooltip-icon` class and outlined `info` glyph, matching app field hints (16px, neutral-subtle color). This reuses the shared tooltip panel and inherited app typography rather than Material tooltip styling. Both components drop their unused MatTooltipModule imports. Keyboard focus and accessible labels remain. Angular development build, ESLint and formatting hooks passed; no new UI unit tests were added. Working-branch commit: `bc6d8f8de`, propagated to dev PR 108138 and prd PR 108125.

## Mutually exclusive action icons — 2026-10-22

Both APFS and AEFS Actions templates use one `if / else if`: eligible rows show only Delete; historical rows without Delete show only the eOps information icon. This replaces the prior independent conditions that displayed both icons on eligible historical rows.

Verified in the user's Chrome tab at `http://localhost:4200/projects/E-043197-013/fm-setup/aefs-monitoring?user=UBK`: before the change, FY2024/FY2025 rows contained both `delete` and `info`; after reload each contained only `delete`. Other historical rows retained the info icon. No delete action was invoked. Local screenshot evidence: `/tmp/m6-aefs-icons-after.png`. Formatting and commit hooks passed. The user's separate uncommitted edits to `monitoring-deletion.utils.ts` were preserved; only the two templates are committed and propagated to the PR branches in this change. Working-branch commit: `e21f0c8c6`.

## Info icon size — 2026-10-22

APFS/AEFS migration info icons are slightly enlarged from 16px to 18px using a scoped `monitoring-info-icon` class and the existing `--font-size-lg` token. Shared tooltip and neutral color remain. Live Chrome computed-style verification returned `18px`. Working-branch commit: `89f3f210e`; user-edited deletion logic remains untouched. Formatting and commit hooks passed.

## Advisory moved to Actions header — 2026-10-22

Requirements changed: the eOps migration advisory now belongs to the **Actions column title**, not individual monitoring lines. APFS/AEFS column configuration uses the shared table's existing `infoTooltip` property. The shared header label also binds `[tooltipText]` and conditional tabindex, allowing the title itself to show the existing shared tooltip on hover or keyboard focus. The standard header info icon remains; all row-level advisory icons, feature-only icon-size CSS and unused component historical-icon bindings are removed. Eligible rows still show the delete button and its short action tooltip.

Live Chrome verification on E-043197-013 AEFS found zero row info icons and one advisory tooltip when focusing/clicking the Actions title. Screenshot: `/tmp/m6-actions-header-tooltip.png`. Angular development build, 69 existing shared-table/monitoring component regression tests, ESLint and formatting hooks passed. User-edited eligibility helper changes were preserved separately. Working-branch commit: `af0802383`. Updates are carried by dev PR 108138 and prd PR 108125.

## Icon-only advisory and all local code published — 2026-10-22

The user clarified that only the header **info icon** should open the advisory. The Actions title is restored to plain text. The shared header icon retains `[tooltipText]`, with a label and tabindex for keyboard access. Live Chrome verification returned title tooltip count 0, icon tooltip count 1 and row info icon count 0; evidence is `/tmp/m6-actions-icon-tooltip.png`.

The user also authorized pushing all local code. This includes the pending eligibility helper changes (ignore delay/compliance/timeliness and workflow booleans alone), the previously separate FA Setup reset UI/optional FY2025 monitoring reset, and FM Team Nomination retry/published-snapshot behavior. See [[M6 FA Setup Reset Monitoring Options]] and [[M6 FM Team Nomination Published Retry]]. Tests were aligned with the local eligibility edits without reverting them.

All content was pushed on `dev-with-reset-fa-button` (working commit `3d38e2853`), dev PR 108138 (latest commit `41fb73977`) and prd PR 108125 (latest commit `15a79c768`). The dev PR branch's tree matches the full local branch. Local and prd development builds passed; local tests passed 318, prd tests passed 313, with one existing pending test in each suite. Lint/format checks passed. No live reset/deletion was executed.

## Historical display mismatch diagnosis — 2026-10-22

See [[M6 E-046122-003 APFS Historical Delete Diagnosis]]: persisted dates/opinion can correctly block deletion even when an existing workflow makes the table derive empty values from reference documents/reviews. No rule or data change was made during diagnosis.

## Historical status OR rule — 2026-10-22

After reviewing [[M6 E-046122-003 APFS Historical Delete Diagnosis]], the user explicitly requested Delete when persisted `submissionStatus` is `submission-status:not-yet-submitted` **or** persisted `reviewedStatus` is `reviewed-status:not-yet-reviewed`. This supersedes all earlier historical populated-column restrictions. The shared helper now receives only the persisted record; both APFS and AEFS callers stop passing derived table columns. The helper retains the valid fiscal-year check and 2026+ default rule.

A regression suite failed four old-rule cases before implementation, then the updated rule and existing monitoring suites passed 90 tests. The working development build and lint/format checks passed. In live Chrome on E-046122-003, FY2015 now has five Delete buttons, FY2024 has one, completed FY2025 has none, and FY2026 retains one. No deletion was performed. Screenshot: `/tmp/m6-apfs-status-or-rule.png`. Working-branch commit: `e6cc6b2cf`, propagated to existing dev PR 108138 and prd PR 108125.

Production validation for the status-OR update also passed: Angular development build and 90 focused tests. Dev PR commit: `2f760d264`; prd PR commit: `3235af78d`. The original local branch and both PR branches were pushed successfully.

## Submission/review evidence guard restored — 2026-10-22

The user's newest instruction supersedes the unrestricted historical status-OR rule: hide trash whenever `actualSubmissionDate`, `acceptanceDate`, `rejectionDate`, or `auditorOpinion` is populated. The canonical APFS `auditorOpinionApfs` field is covered too. This guard runs before the 2026+ default, so populated records are protected in every fiscal year. Pending raw statuses are still ORed when all protected fields are empty. Other fields such as delay/compliance/timeliness are not reintroduced as blockers.

The regression suite failed seven cases before the guard and then passed. The updated evidence/status and monitoring suites passed 96 tests, and the working development build/lint/format checks passed. Live Chrome on E-046122-003 confirmed FY2015 and FY2024 Delete button counts changed back to 0 due to persisted evidence, while empty FY2026 retains one. No data was deleted. Screenshot: `/tmp/m6-apfs-evidence-guard.png`. Working-branch commit: `24a723213`; both existing frontend PRs are updated.

The evidence-guard revision was pushed on all three frontend branches. Dev PR commit: `911b061d0`; prd PR commit: `b148c7c05`. The prd guard suite passed 15 tests; helper/test files match dev exactly. Local build and 96 related tests passed.

## Not-submitted opinions are empty evidence — 2026-10-22

The user added `apfs-review-response:not-submitted` and `aefs-review-response:not-submitted` to `EMPTY_EVIDENCE_VALUES`. They represent absence of a submission/opinion and no longer block deletion on their own. Actual dates and substantive auditor opinions still block deletion in every fiscal year; the FM Team and year/status rules are otherwise unchanged.

The complete local change was preserved and formatted, with two focused logic tests added for APFS/AEFS. All 17 guard/status tests and commit lint/format hooks passed. Working-branch commit: `781dafb0b`; original local branch plus existing dev PR 108138 and prd PR 108125 are updated. No live deletion or reset was executed.

## Missing persisted statuses: REG E-049450-021 FY2025 — 2026-10-23

Browser inspection as F9K confirmed FY2025 monitoring ID `010a66fb-771e-4bf7-9253-5aedf6b98dc1` has no Delete while FY2026/FY2027 offer Delete, ruling out the shared FM Team column gate. The provided persisted FY2025 record has no submission/review dates or opinion, but also lacks both submissionStatus and reviewedStatus. The helper requires an explicit pending raw status for fiscalYearEnded before 2026; missing statuses fail both comparisons. The displayed Not Yet Submitted / Not Yet Reviewed labels are derived workflow defaults and do not establish eligibility. fiscalYearEnd 2026-12-31 and dueDate 30-Jun-2026 do not override fiscalYearEnded 2025 for this rule.

A direct execution of the current TypeScript helper with the supplied record returned false. Adding either raw pending status returned true; changing fiscalYearEnded to 2026 also returned true. No data or source code was modified. Related: [[M6 E-046122-003 APFS Historical Delete Diagnosis]].

## Missing-status rule update — 2026-10-23

The user authorized missing status fields to permit trash visibility. For historical records, null/undefined submissionStatus now defaults to not-yet-submitted and null/undefined reviewedStatus defaults to not-yet-reviewed, retaining the existing OR. Either absent status suffices even if the other populated status is not pending. Present empty strings and unrecognized display labels do not count as absent. Persisted submission/review dates and substantive opinions still block deletion before any status/year rule. FM Team and data-readiness gates remain required. This shared helper applies to APFS and AEFS; the supplied E-049450-021 FY2025 record now passes the helper. No REG data was changed.

## Production PR refreshed for remote 19-commit range — 2026-10-23

Existing active prd PR 108125 was reused and updated to include source changes from c301528f1 through 6100b5c9b on origin/dev-with-reset-fa-button. The missing-status change was cherry-picked to feat/monitoring-delete-actions-prd as 4ab3cc48b and pushed. Both ranges touch the same 26 files with matching per-file insertion/deletion counts. On the PR branch, 115 monitoring mapping/deletion-rule/deletion-flow tests and the Angular development build passed. PR Markdown description now covers the full scope and latest validation. The PR remains open for review; it was not merged.

## Dev PR alignment and Jacob provenance — 2026-10-23

The source commit c301528f1 is authored by Jacob and changes seven files for FA Setup reset and nomination. Its additions were checked against the prd PR: all nonempty added lines remain present. It is not a separate Jacob-authored commit in adapted PR history; prd commit 15a79c768 contains the reset/nomination changes and b308a9f2e contains the auth helper. Commit-count/author identity differs from source, while code is included.

Dev PR 108138 was aligned with the latest 19-commit source by cherry-picking 6100b5c9b as c181d8fd4 into fix/monitoring-delete-fm-team and pushing. Full Git-tree comparison against origin/dev-with-reset-fa-button passed with zero differences. PR Markdown description records the source range and Jacob provenance. It remains open for review, not merged into dev.
