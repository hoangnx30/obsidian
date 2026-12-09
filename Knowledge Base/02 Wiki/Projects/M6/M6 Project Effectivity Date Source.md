# M6 Project Effectivity Date Source

## Summary

M6 shows a project's Effectivity Date from M3 milestone data loaded through `M3ApiService.getMilestones(projectId)`.

The frontend stores those milestone rows in `ProjectDetailService.milestones` and resolves:

- TA projects: milestone template `signed-and-made-effective`
- Non-TA loan/grant projects: milestone template `loan-grant-declared-effective`

For the general project header, `ProjectDetailService.effectivityDate` delegates to `getProjectEffectivityDate`. That resolver shows `actualCompletionDate` only when the project is `Administration / Active`; otherwise it shows `plannedCompletionDate`.

## Related Due-Date Behavior

Backend workflow due-date helpers use the same effectivity milestone family:

- `fa-reporting-auditing-setup`: effectivity + 30 days
- `use-of-country-systems-reporting`: effectivity + 30 days
- `fmc-setup`: effectivity + 30 days
- `fc-setup`: effectivity + 30 days
- `pc-tagging`: effectivity + 30 days
- `fmap-setup`: effectivity date itself

The backend helper prefers `actualCompletionDate`, falling back to `plannedCompletionDate`, when computing cached due dates for effectivity-based workflow tasks.

## Links

- [[M6 FA Setup Edit Gating]]
- [[M6 Project Workflows]]
- [[M6 Country and Reporting Flows]]
