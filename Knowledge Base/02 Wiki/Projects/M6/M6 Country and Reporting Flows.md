---
type: synthesis
status: active
created: 2026-08-13
updated: 2026-08-13
tags:
  - knowledge-base/project
  - m6/country-reporting
---

# M6 Country and Reporting Flows

The country domain connects country-level data, country assessments, use-of-country-systems reporting, and project monitoring workflows. It is smaller than project-detail workflow code, but it can affect both country presentation and operational automation.

## Country UI

Country screens live under:

- `m6/src/app/features/country/country-list/`
- `m6/src/app/features/country/country-detail/`

Country detail includes overview, projects, sector tables, country action plans, and financial-management or sustainability reporting panels.

## UCSR

Use-of-country-systems reporting is a country-adjacent lifecycle area under:

- `m6/src/app/features/project/project-detail/fm-setup/use-of-country-system-reporting/`

Important services and components include `ucsr-setup-lifecycle.service.ts`, `ucsr-monitoring-lifecycle.service.ts`, `ucsr-required-fields.service.ts`, and `use-of-country-system-reporting.component.ts`.

UCSR includes explicit non-production test actions such as reset, cancellation, and daily processor execution. These controls should remain gated away from production-like usage.

## Backend and Reference Evidence

Country assessment lifecycle and supporting jobs live under:

- `m6-functions/src/functions/assessment/`
- `m6-functions/src/functions/job/`

Reference definitions include:

- `m6-reference/workflow/definition/use-of-country-system-reporting.json`
- `m6-reference/workflow/definition/use-of-country-systems-reporting-monitoring.json`
- `m6-reference/workflow/definition/country-fm-assessment.json`
- `m6-reference/rule/section/country-system.json`
- `m6-reference/rule/section/country-system-table.json`

## Change Risks

- UCSR reset/cancel/test controls are both workflow behavior and operational tooling.
- Country and project workflows share helper concepts, so avoid duplicating date/status logic.
- Some country flows are represented in frontend screens and backend scheduled jobs; inspect both sides before changing lifecycle behavior.

## Evidence

- `openwiki/domains/country-and-reporting.md`
- `openwiki/domains/project-workflows.md`
- Raw source folder: `Knowledge Base/01 Sources/raw/M6 OpenWiki/`.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Sovereign Operations Management]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Operations and Testing]]

