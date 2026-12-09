# M6 APFS Historical Follow-up Spawn Diagnosis

## Scope

Read-only DEV diagnosis for project `E-048409-003`, APFS monitoring `3fc84367-c5d7-4acd-a130-c4d7421406f9` (FY2022). This extends [[M6 FA Monitoring Workflow Start Selection]] and [[M6 APFS AEFS Follow-up Notification Dedupe]]. No source code or live data was changed.

## Browser evidence - 2026-09-10

The APFS detail page showed Documents Upload as Not Started with due date 31-Mar-2023 and Follow-up Letter Review as In Progress with due date 21-Sep-2023. Both tasks had last-update timestamp 10-Sep-2026 07:01:13.

The Project Tasks page showed the same pattern across the project's FY2020-FY2025 APFS rows:

- Documents Upload tasks were received on 07-Sep-2026.
- Follow-up Letter Review tasks were received from System on 10-Sep-2026.
- Every historical Documents Upload due date was already overdue.

The Functions APFS timer schedule is `0 1 0 * * *`, or 00:01 UTC / 07:01 Asia/Ho_Chi_Minh. This exactly matches the follow-up creation time and proves that the daily overdue-task-spawn processor, not a user submit action, created the Follow-up Letter Review tasks.

## Cause boundary

The follow-up exists because the overdue processor handled these instances without an effective `apfs-follow-up` suppression. The current Temporal worker correctly skips a spawn when `instance.context.inputs.skipOverdueTaskSpawns` contains `apfs-follow-up`, so one of the following start/dispatch gaps applies:

1. The workflow was started without the suppression input. The normal monitoring-ID utility calls `processMonitoringRecord` without `skipOverdueTaskSpawns`; the legacy batch path does the same. The legacy single-record utility defaults `skipFollowUpLetter` to false unless its checkbox is selected. Only the completed-FA-setup backfill and the current FA setup historical selector always add the historical suppression.
2. Even if the input exists, Functions only delegates to the Temporal worker when the Cosmos instance has `runId` and the Temporal signal succeeds. An instance without `runId`, or a failed Temporal signal, falls through to the Functions legacy spawn implementation. That implementation does not inspect `instance.context.inputs.skipOverdueTaskSpawns`, so it can create a historical follow-up directly.

The browser proves the timer and affected population but does not expose the workflow instance `runId` or suppression input. A direct Cosmos DEV query was blocked by the account firewall, and the current Azure identity cannot list the Function host key for the read-only workflow API. The final discriminator is to inspect this instance only:

- workflow instance id `${projectNumber}:apfs:${apfsMonitoringId}`;
- `runId`;
- `context.inputs.skipOverdueTaskSpawns`;
- APFS timer result/Temporal signal status at 2026-09-10 00:01 UTC.

If the skip array is absent, the start path is the cause. If the array is present, the Functions legacy fallback is the cause.

## Implementation - 2026-09-10

The Functions service now applies the same historical suppression contract at both boundaries:

- Normal monitoring-ID starts and the legacy batch add `${type}-follow-up` to `skipOverdueTaskSpawns` for a valid four-digit `fiscalYearEnded < 2026`. Records for 2026 and later remain unchanged. The legacy single-record utility retains its explicit `skipFollowUpLetter` operator choice.
- The Functions direct/fallback overdue processor now checks `instance.context.inputs.skipOverdueTaskSpawns` before reading source tasks or persisting mutations. It returns `spawn-skipped-by-input`, matching the Temporal worker, for both non-Temporal instances and the fallback reached after a Temporal signal failure.

TDD reproduced all gaps before implementation. Focused validation passed 67 tests across the APFS/AEFS start service, legacy monitoring batch, and overdue spawn service. The full Functions suite passed 2,492 tests in 218 suites, with the existing 18 tests and one suite skipped. Production-file lint, focused unaffected-test lint, Prettier, and `git diff --check` passed; the APFS/AEFS service test file still has six pre-existing `jest/no-conditional-expect` lint findings outside the changed test.

The change was isolated from the existing FM migration branch onto `fix/apfs-aefs-historical-follow-up-suppression`, committed as `5d390413`, and pushed. Active non-draft [m6-functions PR 102060](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/102060) targets `dev`; Azure reports merge status succeeded.

## Related

- [[M6 FA Monitoring Workflow Start Selection]]
- [[M6 Legacy APFS AEFS Workflow Backfill Utility]]
- [[M6 APFS AEFS Monitoring Due Dates]]
- [[M6 APFS AEFS Follow-up Notification Dedupe]]
