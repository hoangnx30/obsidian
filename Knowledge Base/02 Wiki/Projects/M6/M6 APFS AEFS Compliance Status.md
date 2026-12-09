# M6 APFS AEFS Compliance Status

## Rule

APFS and AEFS submission-review monitoring should share the same `Complied?` decision rule:

- `Not Yet Due` is the default while the submission due date/review outcome has not yet produced a terminal signal.
- `Complied` requires the review checklist Section `E.1` response to be `Yes`.
- `Not Complied` applies when the monitoring record is rejected, requested for resubmission, or Section `E.1` is `No`.

This rule came from Azure work item `1494829`, where AEFS Loan 3888 showed `Not Complied` only because actual submission was late even though AEFS Review `E.1` was `Yes`.

## Implementation Notes

The shared Angular helper lives in `m6/src/app/features/project/project-detail/apfs/utils/apfs-date.utils.ts` as `calculateFinancialStatementMonitoringCompliedStatus`. The old APFS export remains as an alias, while AEFS submission-review monitoring and the FM setup APFS/AEFS monitoring list components now call the same helper.

PPR/FM-PPR timeliness logic is out of scope for this rule and should not be changed when fixing APFS/AEFS monitoring compliance.

Related pages: [[M6 Project Workflows]], [[M6 APFS Complied Field Values]], [[M6 AEFS Stale APFS Checklist Row]].
