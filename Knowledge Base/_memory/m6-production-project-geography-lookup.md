---
name: m6-production-project-geography-lookup
description: Read-only production joins for project country and region
type: project
modified: 2026-12-08
---

For bulk M6 production geography lookup, use authenticated read-only `/api/reference/{project,financing,country,region}`. **Why:** the actual2026-12-08 production `reference/project` sample exposes `regionId` but not the M3 `countries` array. **How to apply:** resolve exact project number to ID, collect distinct `country` from non-deleted financing rows where `project` matches ID, then join country.id to country.value for names. Preserve multiple countries. Resolve project.regionId separately through region.id; country.region is supporting data, not a silent replacement for missing project ownership.

Verified live for266 input occurrences/154 unique projects; all countries found,153 recognized project regions. E-049456-002/913096 has FSM+RMI financing and no project.regionId; country mappings bothPARD. Record as missing project region rather than claiming project.regionId=PARD or fixing production. Artifacts `.audit/project-country-region-20261208/lookup.mjs`, result.json and unique/original-order CSVs are reproducible. Both CSVs were independently parsed and checked against every input and selected result field. User-provided production bearer token was kept in memory and stdin only, not files, logs or command arguments. See [[M6 Project Country and Region Lookup 20261208]].
