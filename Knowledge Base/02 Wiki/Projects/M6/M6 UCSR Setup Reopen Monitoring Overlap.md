# M6 UCSR Setup Reopen Monitoring Overlap

## Summary

Project `10014867-000` showed both UCSR `Complete Setup` and Monitoring `Confirm` actions after the setup workflow was reopened for a newly added agency.

Live browser and Temporal inspection on 2026-08-24 showed the setup reopen execution was running:

- Workflow ID: `10014867-000:use-of-country-systems-reporting:1787385152589:ucsr-reopen:92ac53118478`
- Workflow Type: `useOfCountrySystemsReporting`
- Status: `Running`
- Pending Activities: `0`
- Relationships: `0`

## Diagnosis

This was not a Temporal child-workflow issue. The reopen workflow only reactivated the completed setup instance and started a new Temporal execution for that setup instance. It did not create or relate a monitoring child workflow.

The overlap was a backend reopen guard issue, not a UI visibility issue:

- UCSR setup reopen is valid only while the live project is still `Processing / Processing`.
- In `Administration / Active`, UCSR Monitoring can already exist and should remain visible.
- Reopening the completed Setup workflow in `Administration / Active` produces the invalid overlap where Setup shows `Complete Setup` and Monitoring shows `Confirm`.

## Fix

Guard `ucsrSetupReopenService` so completed UCSR setup is reopened only when the live `core:project` stage/status group is `processing-processing`. Administration Active projects are skipped with `project-not-processing-processing`.

Focused validation:

- `npm test -- __test__/services/workflow/ucsrSetupReopenService.test.js --runInBand`
- Result: `16 passed, 1 skipped, 17 total`

## Related

- [[M6 Country and Reporting Flows]]
- [[M6 UCSR Agency Selection and Reopen Plan]]
- [[M6 UCSR Remarks Stale Validation]]
