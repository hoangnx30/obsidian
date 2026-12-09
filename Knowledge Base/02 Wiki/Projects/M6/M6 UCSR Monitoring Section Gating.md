---
type: investigation-note
status: superseded
created: 2026-08-21
updated: 2026-08-21
tags:
  - m6
  - ucsr
  - angular
  - workflow
---

# M6 UCSR Monitoring Section Gating

## Superseded Note

A proposed change temporarily gated the UCSR Monitoring column behind completed setup plus an active or persisted monitoring year. That was rejected because the current business rule is simpler: when the project is `Administration / Active`, the Monitoring fields should be displayed.

## Current Rule

`UseOfCountrySystemReportingComponent.showMonitoringSection` should remain tied to `isMonitoringEditableProjectState()`, which maps to project state `administration::active`.

If Monitoring appears only after saving setup fields, debug why the project state or surrounding render state was not recognized before the save. Do not hide Monitoring behind setup completion or monitoring workflow existence unless the product rule changes.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Country and Reporting Flows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 UCSR Setup Administration Active Edit Gating]]
