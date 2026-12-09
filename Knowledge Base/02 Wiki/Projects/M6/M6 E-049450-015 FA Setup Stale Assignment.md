# M6 E-049450-015 FA Setup Stale Assignment

## Read-only DEV investigation — 2026-11-05

Requested surface: `https://dev.m6.sovops.adb.org/projects/E-049450-015/fm-setup/financial-accounting-reporting-and-auditing?user=FRL`. User signed into the agent-opened Chrome session. Evidence is from actual Network responses and the page accessibility snapshot; no business action was submitted.

## Confirmed live evidence

- Header shows Project FM Team Member **Musaddiq I. Shaikh (SZM)**.
- `core/fm-team` (Network request285) contains primary record `c740faf0fc6c59f42e63b702d01c07ad`, user `e183295d-2e25-44c6-a0f3-e2f135654b88`, active and nominated, alternate=false, startDate `2026-08-12`. Its publish snapshot agrees.
- Former primary record `503b30a25630809f0ec5a6e8a5c0c962`, user `208115f1-3580-4485-8349-ca4cdad9b82d`, is inactive, endDate `2026-08-11`; its publish snapshot also agrees.
- `workflow/instance` (request326) returns one visible FA Setup instance: `E-049450-015:fa-reporting-auditing-setup:bea84b21-97e0-40d4-ba36-9403ef97a687`, runId `01a1aa50-dfe3-7c3f-9530-7b1af212b4b7`, qa-review, Not Started, completed=false, migrated=true, internal=true. Both context.inputs and from.inputs persist the former primary in fmTeamMemberId and qaId.
- `workflow/task` (request337) returns one qa-review task with to/recipient equal to the former primary, empty trail, createdDate `1793859586`. Thus the mismatch is persisted backend assignment, not only frontend display. No unlock task is present in this response.
- `reference/user` (request257) maps the former-primary ID to **Benito R. Veramu, BTI**, not UBK. **Bernard Kera, UBK** has a different ID: `50286a9a-0617-458c-8f05-f7f47c7e0cdc`. The reported UBK assignment is not reproduced in the currently inspected Setup instance.
- `fm-team-nomination` instance query (request256) returns an empty array. This alone does not establish the absence of orphaned/soft-deleted historical nomination tasks.

## Source mechanism before the local correction

- `m6-reference/workflow/definition/fa-reporting-auditing-setup.json:126-137`: initial qa-review notification recipient references from.inputs.fmTeamMemberId.
- `sovops-m6-default/src/workflows/fa-reporting-auditing-setup.ts:48-58`: workflow forwards its input fmTeamMemberId/qaId without refreshing the primary at initial start. The later live-primary lookup at completion is separate from initial Setup assignment.
- `m6-functions/src/functions/job/timerProcessFmSetupDeadlines.js:359-383`: getFaRestartInput preserves the previous instance fmTeamMemberId and qaId; only alternates and Regional Focal are refreshed. runFaResetTest replacement path uses this function at lines765-783.
- An isolated invocation of that actual local function with the captured instance fields reproduced restartFmTeamMemberId=208115f1-3580-4485-8349-ca4cdad9b82d and restartQaId equal to the same old ID; resolvesCurrentPrimary=false. Regional Focal/alternate network dependencies were substituted with captured values; no external writes.
- `m6-functions/src/services/fmTeamService.js:64-81` selects published active nominated primary members; the inspected current nondeleted team payload has only SZM eligible as primary. Fresh migrated starts without completed nomination tasks use that resolver, unlike replacement resets.

## Conclusion and boundaries

The current FA Setup task is assigned to an inactive former primary instead of SZM. Existing local replacement-reset logic explains why resetting an already-stale instance retains the stale assignee. **The original creation/reset request and deployed reset function implementation were not captured**, so the provenance of this particular instance's old input is not proven. Do not assert that this instance was created by Reset, or that all APFS/AEFS tasks have the same issue.

Recommended correction: resolve the authoritative current primary for replacement Reset and synchronize both the live task assignment and instance/task input snapshots through a supported workflow path. A task.to-only repair is insufficient if future Reset still reads old instance context.inputs. No source fix, data repair, Reset, Start, Complete, or reassignment was performed.

## Local implementation — 2026-11-05

At the user's request, `m6-functions/src/functions/job/timerProcessFmSetupDeadlines.js` now resolves the current primary via `getFMReviewByProjectNumber` for both replacement and fresh-start FA Reset, regardless of historical nomination assignment. It sets both `fmTeamMemberId` and `qaId` to the current published primary. Missing/blank current primary or lookup errors abort before Temporal termination and lifecycle deletion. Old primary inputs may be absent; no historical fallback is used. Existing alternates, Regional Focal, nomination requirements and date rules remain; UCSR behavior is intentionally unchanged.

Regression tests were run before implementation: 14 failed / 71 passed, exposing old-primary reuse and missing-current-primary destructive continuation. After correction: focused suite 85/85 pass; full Functions suite 239 passed suites, 2,855 passed tests and 18 pre-existing skips. ESLint, syntax and changed-JavaScript Prettier checks pass.

An isolated local HTTP smoke exercised the registered FA reset handler and actual `fmTeamService`, with in-memory Cosmos and substituted Temporal/start/Regional Focal boundaries: replacement used SZM, a subsequent fresh reset used a newly published primary rather than historical nomination, and missing active primary returned HTTP400 without termination/deletion/start. An in-memory condition mutation restoring the historical-nomination path was caught by the smoke assertion. Temporary harness removed after verification.

No deployment, live Reset or reassignment of this DEV instance was performed. Existing live tasks retain their assignment until an explicit repair/reset after rollout.

## Development PR — 2026-11-05

[PR109982](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/109982) is active, non-draft, targeting `dev`, with auto-complete disabled. Source branch `fix/fa-setup-reset-current-primary`, commit `d8125031cfbf9d8499006544a2c390624b10fc93`, was created in an isolated worktree from current `origin/dev` (`7b511fac`); newer split-identity reset safeguards remain intact. The original feature worktree was not switched or reverted.

Verification on this integrated dev base: focused reset suite90/90; full246 suites /3,015 tests pass,18 existing skips; changed-file ESLint, Prettier and syntax pass. Initial full-worktree failure was a missing sibling `m6-reference` fixture, resolved by linking the existing sibling checkout without changing tests; full suite then passed. Azure DevOps readback confirms exactly three changed files: README, timer/reset tests, and timer/reset implementation. Mergeability succeeded; this is not a merge or deployment.



## Related

[[M6 FA Setup Reset Assignment]]
[[M6 E-057176-001 FA Complete Assignment Mismatch]]
[[M6 Project Workflows]]

## PR scope adjustment — 2026-11-05

User requested removing the README addition from PR109982. Removed only the added FA Setup reset documentation section in the PR worktree and matching original feature worktree; runtime logic and regression tests remain unchanged. The earlier README documentation and three-file PR observations above describe the initial revision, not the requested final scope.

Pushed commit `8f26586b2a21843e70ca6cce75093b08442b336a` and removed the README claim from the Markdown PR description. Azure DevOps iteration2 confirms the net PR diff now contains only the timer/reset implementation and regression test file; README is absent. Documentation-only removal; runtime tests were not rerun.

## Production promotion preparation — 2026-11-05

User requested a separate PR to `prd`. Created `fix/fa-setup-reset-current-primary-prd` from `origin/prd` at `bbf285e8`; applied only the implementation/test patch from d8125031, excluding README and unrelated DEV split-identity changes. Focused reset85/85, changed-file ESLint/Prettier/syntax pass.

Full PRD-base suite: 2,831 pass,18 existing skips,1 failure in `src/utils/internal/resetWorkflowTask.test.js:631` (`keeps completed history if the replacement task does not initialize`),5000ms timeout. The exact test also fails on a separate untouched detached `origin/prd` worktree. Its fake-timer assertion is awaited before `jest.runAllTimersAsync()`, preventing the simulated polling timeout from advancing. This baseline test is outside the FA Reset endpoint change and was not modified or suppressed; the production PR must disclose the failure.

## Production PR — 2026-11-05

[PR109988](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/109988) is active and non-draft, targeting `prd`. Source branch `fix/fa-setup-reset-current-primary-prd`, commit `9059e1a6d77a927226bae357b97638c81dbe0d4f`, contains exactly the reset implementation and regression test files. Azure DevOps readback confirms target, source commit, two-file scope, successful mergeability and auto-complete unset. README and unrelated DEV split-identity work are excluded.

The Markdown PR description explicitly reports the existing PRD FC/FMC fake-timer timeout and its reproduction on untouched `origin/prd`, alongside the passing85 reset tests and static checks. No claim that the full PRD suite passes. The temporary detached baseline worktree was removed; original feature and DEV PR worktrees were preserved. No merge, deployment or live reset.
