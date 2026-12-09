# M6 Project Country and Region Lookup 20261208

Related [[M6 Architecture Overview]], [[M6 Sovereign Operations Management]], [[M6 Operations and Testing]].

## Request and source

The user supplied 266 project-number occurrences, representing154 distinct projects, and explicitly requested production data. Authenticated read-only requests used `https://fn-flex-sovops-m6-prd-sea.azurewebsites.net/api/reference` on2026-12-08. The final snapshot was captured at06:45:03.865Z. No production data, access policy, workflow, ticket or deployment was changed. The supplied bearer token was kept only in process memory and passed to the diagnostic via stdin, not saved in files or shell arguments.

Actual production `reference/project` records expose `id`, `number` and `regionId`, but the inspected record did not expose the M3 `countries` array. Join project ID to non-deleted `reference/financing.project` rows and their `country` codes, then join `reference/country.id` to its `value` display name. Preserve every financing country for multi-country projects. Join `project.regionId` to `reference/region.id`; do not silently substitute country-region mappings for a missing project region.

## Results

All154 distinct project numbers were found and have country data.153 have a populated recognized project region. Region counts are SARD92, CWRD22, PARD15, EARD13, SERD11 and missing1. These are distinct-project counts, not financing-row counts or the repeated266-row input.

`E-059495-001` (`2586108`, Flood Emergency Assistance for Central Viet Nam) provides the first-unit live check: financing countryVIE resolves to Viet Nam and the project's regionId isSERD.

### Missing project-region finding

`E-049456-002` (`913096`, Improving the Quality of Basic Education in the North Pacific) appears three times in the input. Its financing countries areFSM andRMI, resolving to Federated States of Micronesia and Marshall Islands. Its actual project `regionId` is absent. Both country records map toPARD, but the export leaves the project-region field empty, carries `countryRegionCodes=PARD`, and marks `status=region-missing`. This is a recorded snapshot gap, not a proven application defect or permission to backfill production.

## Reproducible evidence

Workspace artifacts under `.audit/project-country-region-20261208/`:

- `input.txt` preserves the requested sequence and repetitions.
- `lookup.mjs` is production-host-pinned and read-only. It accepts credentials via stdin and makes only GET reference-data requests.
- `result.json` stores selected nonsecret data, provenance, snapshot time, per-project occurrences and missing-data status.
- `project-country-region.md` contains all154 distinct projects in first-occurrence order.
- `project-country-region-unique.csv` contains154 rows.
- `project-country-region-original-order.csv` contains266 rows in the original requested order.

A real API rerun reproduced the same coverage. Independent Python CSV parsing checked row counts, first-occurrence order, every country/region field against JSON, original266-row order, occurrence counts, and the single missing-region case. All assertions passed. Country and region are M6 production synchronized reference data, not an independently refreshed direct M3 snapshot. No application test/build or browser SSO was needed for this data-only lookup.

## Deduplicated summary requested by user

Recomputed from the saved production snapshot, without another API call. Removing112 repeated occurrences leaves154 projects covering31 distinct country codes. Count each project once; keep the one multi-country project as a separate group so country totals do not double-count it.

| Project region | Unique projects | Country groups and project counts |
|---|---:|---|
| SARD | 92 | India68; Sri Lanka12; Bhutan6; Maldives3; Bangladesh2; Nepal1 |
| CWRD | 22 | Uzbekistan6; Pakistan4; Kyrgyz Republic3; Afghanistan2; Azerbaijan2; Tajikistan2; Armenia1; Georgia1; Kazakhstan1 |
| PARD | 15 | Vanuatu4; Federated States of Micronesia2; Marshall Islands2; Papua New Guinea2; Cook Islands1; Fiji1; Palau1; Tonga1; Tuvalu1 |
| EARD | 13 | People's Republic of China12; Mongolia1 |
| SERD | 11 | Timor-Leste4; Myanmar3; Indonesia2; Philippines1; Viet Nam1 |
| Missing project region | 1 | Federated States of Micronesia + Marshall Islands1 |

Both region and exclusive-country-group totals were asserted equal to154. The multi-country project is E-049456-002; both country mappings arePARD but the actual project region remains missing and is not silently included in PARD's15.
