# M6 Local M3 Redis Import

## Context

[[M6 Project Workflows]] FA setup's `Loan/Grant Number` option list reads M3 `core/financing` through the M3 merged API. The Angular query filters `productType in ["ln","grnt"]`, `productStatus eq "status:effective"`, partitions by `project:<projectId>`, and selects `approvalNumber`.

## Local Cache Notes

`m6-functions/scripts/local/fetch-m3-data.js` refreshes the selected local M3 fixtures from the DEV M3 Functions API before import. It reads separate `DEV_M3_CORE_API_KEY` and `DEV_M3_MASTER_API_KEY` environment variables, fetches all configured datasets first, validates that every response is an array, and only then replaces the matching `scripts/local/data/m3/<database>-<container>.json` files. Credentials are not stored in the repository.

`m6-functions/scripts/local/import-redis-m3.js` imports `scripts/local/data/m3/*.json` into Redis hash keys such as `core:financing`, keyed by record `id`.

For `core` containers partitioned by `/project`, it also writes Redis set keys in the worker-compatible format:

```text
partition:project:<projectId>:<container>
```

For financing this becomes:

```text
partition:project:<projectId>:financing
```

The script defaults to `redis://localhost:6380`, matching the M3-local data import convention. By contrast, `m6-functions/src/utils/redis.js` defaults local Redis to `6379` when `LOCAL=true`. Local debugging must confirm whether the caller is the local M3 API on 6380, the M6 Functions app on 6379, or the remote dev M3 host.

## Diagnosis Checklist

- Confirm Angular `environment.development.ts` points `m3.host` to `localhost:7072` when testing local imported M3 Redis data.
- Confirm the record's `project` value equals the route project id used in `partition: project:<projectId>`.
- Confirm the record has `productType` equal to `ln` or `grnt`, `productStatus` equal to `status:effective`, and a non-empty `approvalNumber`.
- Confirm Redis has both `core:financing` hash data and, if the M3 local API uses partition sets, `partition:project:<projectId>:financing`.

## API Refresh Paths Verified 2026-11-12

Local host inspection confirms M3 runs from `m3-functions-new` on port `7072`; M6 on `7071` exposes `timerSyncM3DataTrigger` and `sync/cache`. Read-only Redis inspection confirms M3 data on `6380` (`core:project`, `core:financing`) and M6's separate M3 mirror on `6379` (`reference:project`, `reference:financing`). These are different stores, not interchangeable namespaces.

### Refresh the M3 mirror in M6

`POST http://localhost:7071/api/timerSyncM3DataTrigger?item=project` reads M3 and upserts M6 Cosmos `reference/project` plus Redis `reference:project`. Root `m6-functions/local.settings.json` has `USE_LOCAL_M3_API: "true"`; `src/utils/m3core.js` chooses `http://localhost:7072/api` when this flag is active at process startup.

Other exact item values: `projectMilestoneTask`, `team`, `modality`, `productType`, `business-entity`, `financing`, `allocation`, `currency`, `agency-partner`, `ppr`, `value-list`, `value`, `project-document`, `focal`. One item is required per HTTP call. `projectNumbers` scoping is implemented only for `focal`, not generic project sync.

This is not a Redis-only operation. `team`, `financing`, and `agency-partner` sync can delete stale mirror records in Cosmos and Redis. `projectMilestoneTask` also recomputes affected ongoing task due dates; see [[M6 Project Effectivity Date Source]].

### Rebuild M6 Redis from existing Cosmos

`POST http://localhost:7071/api/sync/cache` with `{"db":"reference","containers":["project"],"deleteStale":false}` reloads the existing M6 Cosmos mirror into M6 Redis; it does not fetch M3. Explicit `deleteStale:false` avoids the implementation's default stale-hash-field deletion.

### Refresh M3's own Redis

`POST http://localhost:7072/api/sync/adhoc` accepts an array such as `[{"db":"core","container":"project"}]`. M3's implementation reads its configured Cosmos and upserts `core:project` into Redis `6380`; it does not read the M6 mirror, remove stale hash fields, or rebuild partition sets. `POST /api/sync/cache-partition?core=true&workflow=false&clean=true` separately rebuilds core partition sets from M3 Cosmos and defaults to cleaning sets it processes.

Do not copy M6 `reference:*` back into M3 `core:*` as a full replacement: the mirror is selectively projected. For example, M6 financing sync fetches only `id,project,country`, not the full financing record needed by the Loan/Grant Number UI.

### Verification Boundary

Both hosts' live function registrations were inspected. An invalid-item POST to M6 returned HTTP400 with its allowed item list, without invoking a sync job. A read-only M3 merged query for a nonexistent project returned HTTP200 with `{"0":[]}`. No valid refresh job, Cosmos write, Redis write, partition rebuild, or code change was performed. Application source checks SUPER_USER or the internal-dev JWT allowlist for the M6 job; the running local invalid-item probe reached validation without an Authorization header, so local behavior must not be assumed for deployed environments.
