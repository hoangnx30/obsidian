---
type: diagnosis
status: active
created: 2026-08-14
updated: 2026-08-14
tags:
  - knowledge-base/project
  - m6/ucsr
  - azure-work-item/1459949
---

# M6 UCSR Planned Extent Default

Azure work item `1459949` asks whether [[Knowledge Base/02 Wiki/Projects/M6/M6 Country and Reporting Flows|UCSR Setup]] makes `Fully Used` the default value when `Country Systems to be Used in the Project?` is set to `Yes`.

## Current Behavior

The Angular UCSR setup component now defaults `plannedExtentOfUse` directly from the project-level `countrySystemUsed` answer.
It no longer looks up a PFM planned-extent value for this default.

That means:

- If the user selects `Yes`, UCSR setup saves `planned-extent-of-use:full`.
- If the user selects `No`, UCSR setup saves `planned-extent-of-use:none`.
- If the user has not selected anything, planned extent stays blank.

PFM assessment data is still used in this feature for readonly contextual display fields:

- `External Audit Standards`
- `Financial Reporting Framework`

Those fields are shown for the External Audit and Financial Reporting areas when `countrySystemUsed` is `Yes`.

## Evidence

- `m6/src/app/features/project/project-detail/fm-setup/use-of-country-system-reporting/use-of-country-system-reporting.component.ts` sets `plannedExtentOfUse` from `countrySystemUsed`.
- `m6/src/app/features/project/project-detail/fm-setup/use-of-country-system-reporting/use-of-country-systems.service.ts` loads PFM assessments only to populate `External Audit Standards` and `Financial Reporting Framework`.
- Targeted component validation passed on 2026-08-14: `49 SUCCESS` for `use-of-country-system-reporting.component.spec.ts`.
- Targeted service validation passed on 2026-08-14: `17 SUCCESS` for `use-of-country-systems.service.spec.ts`.

## Decision Note

Treat the issue as fixed for the confirmed project-level behavior.
Do not remove all PFM loading from UCSR unless product also removes the readonly External Audit Standards and Financial Reporting Framework display requirements.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Country and Reporting Flows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
