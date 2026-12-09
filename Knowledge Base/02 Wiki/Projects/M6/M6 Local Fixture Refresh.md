# M6 Local Fixture Refresh

## M6 Monitoring Fixtures

`m6-functions/scripts/local/fetch-m6-data.js` refreshes selected fixtures from the DEV M6 Functions API. The initial scope is `core/apfs-monitoring` and `core/aefs-monitoring`.

The script reads the Function key from `DEV_M6_CORE_API_KEY` (or the existing `DEV_CORE_FUNCTIONS_KEY` alias), reads the bearer token from `ACCESS_TOKEN`, and defaults `DEV_M6_BASE_PATH` to the DEV M6 Functions host. Credentials are not stored in the repository.

Both endpoints are fetched and validated as arrays before either destination is replaced. Files are written directly to `m6-functions/scripts/local/data/core-apfs-monitoring.json` and `core-aefs-monitoring.json`, matching the directory consumed by `scripts/local/import-data.js`.

Related M3 fixture and Redis behavior is documented in [[M6 Local M3 Redis Import]]. Monitoring record behavior is documented in [[M6 APFS AEFS Monitoring Due Dates]].

## Restoration

On 2026-09-07, the script and its focused tests were restored on the `m6-functions` `feat/tool` branch from the previously verified implementation. The full Jest suite passed after restoration.
