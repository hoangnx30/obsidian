---
type: note
status: active
created: 2026-08-21
updated: 2026-08-21
tags:
  - m6
  - ucsr
  - data-integrity
---

# M6 UCSR Country System Duplicate Rows

## Summary

A REG UCSR setup case for project `10014987-000` showed that [[Knowledge Base/02 Wiki/Projects/M6/M6 Country and Reporting Flows|UCSR]] can have duplicate active `core:country-system` rows for the same `projectNumber + agencyId + area`. The visible agency selection was correct at two FMA/FA-selected agencies, but the country-system payload contained 33 active rows instead of the expected 16 rows for two agencies across eight FM areas.

## Root Cause Pattern

The Angular UCSR page renders one row per agency and area by selecting the first matching `countrySystems.find(r => r.agencyId === agency.id && r.area === area.id)`. Duplicate records are therefore hidden on the UI. The completion endpoint validates every active country-system row for the project, so a hidden duplicate with missing setup fields blocks completion.

The likely creation path is repeated autosave on a not-yet-persisted row: each field change calls `saveCountrySystem`; if the local row still has a `NEW_PREFIX` id before the first create response reconciles, another create can persist a second document with the same logical key.

## Durable Fix Direction

- Treat `projectNumber + agencyId + area` as the logical identity for UCSR setup rows.
- Make create idempotent by using a deterministic id or backend upsert-by-logical-key.
- Add a frontend in-flight create guard per logical key so parallel field changes share one create.
- Add backend duplicate cleanup/dedupe for existing data, preserving the best row per logical key and soft-deleting superseded rows.
- Keep completion validation strict after dedupe, so hidden duplicates cannot block setup.

## Implementation Update - 2026-08-21

The first durable fix was implemented in two layers: backend `core/country-system` POSTs now use a deterministic logical id derived from `projectNumber + agencyId + area` and merge duplicate creates into the existing schema-v2 document, while the Angular UCSR service keeps an in-flight create map per logical key so rapid autosave changes wait for the first create and then patch the persisted row. Existing duplicate data still needs a cleanup/dedupe pass.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 UCSR Agency Selection and Reopen Plan]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 UCSR Planned Extent Default]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
