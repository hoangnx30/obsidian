---
type: note
status: active
created: 2026-08-21
updated: 2026-08-21
tags:
  - m6/ucsr
  - m6/functions
---

# M6 UCSR Monitoring Storage Metadata

UCSR Monitoring writes use nested `country-system.monitoringByYear.{year}` storage under [[Knowledge Base/02 Wiki/Projects/M6/M6 Country and Reporting Flows]].

The rule-backed Monitoring fields are:

- `countrySystemConfirmed`
- `actualExtentOfUse`
- `activeRemarks`

The annual Monitoring snapshot also stores metadata fields such as `confirmed`, `confirmedAt`, and `initializedAt`. These fields must stay scoped to the reporting year for persistence and rule context, but they are not rule-backed user fields and should not be sent through country-system rule validation or `onUpdateField`.

This distinction prevents saves from failing with invalid derived field ids like `country-system.2026.confirmed` when the UI edits a rule-backed Monitoring answer and also clears `monitoringByYear.{year}.confirmed` to mark the snapshot dirty.

Related:

- [[Knowledge Base/02 Wiki/Projects/M6/M6 UCSR Monitoring Section Gating]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 UCSR Country System Duplicate Rows]]
