# M6 FM Team Nomination Published Retry

## Published snapshot is the completion evidence

The `nominated` flag may already be patched onto FM team records before the workflow submission completes. A retry therefore treats a member as previously nominated only when the record is not deleted, matches the user, is flagged nominated and carries an object `publish` snapshot. A nominated record without a published snapshot is conveyed as a new member on retry, including primary/alternate IDs and dates.

Completing FM Team Nomination now propagates missing-active-task and task completion errors instead of silently returning success. This preserves the distinction between a UI update and a nomination actually published to workflow/M3 consumers.

## Source and validation

- `m6/src/app/features/project/project-detail/fm-team-nomination/fm-team-nomination.service.ts`.
- Focused service regression includes an earlier attempt that flagged primary/alternate records nominated but never wrote a publish snapshot; retry sends them as new members.
- Included with all user-local code in dev PR 108138 and prd PR 108125. The full relevant local suite passed 318 tests, production suite passed 313, with one existing pending test per suite.

## Related

- [[M6 FA Setup Reset Monitoring Options]]
- [[M6 APFS AEFS Monitoring Delete Action]]
- [[M6 Operations and Testing]]
