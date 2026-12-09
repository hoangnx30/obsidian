# M6 E-050285-002 FA monitoring creation failure

## Finding

Read-only DEV investigation on 2026-11-26 identified why monitoring creation stopped after Financial Accounting Reset and Complete Setup. The setup completed, but its child workflow failed `reconcileFaMonitoring` before it could call `createFaMonitoringRecords`.

The activity reported `ZodError`, expected number and received string, at path `[1, "createdDate"]`. The shared reconciliation row schema accepts only a number for top-level `createdDate`. The exact offending container, row ID and string format remain unverified.

Tracked defect [1563478](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1563478) is New, with environment DEV. Related work [[M6 FA Setup Reset Monitoring Options]] and feature [1535924](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1535924).

## Runtime evidence

- Project `E-050285-002`, project ID `1020339`.
- Reset returned HTTP200 and logged replacement setup instance `E-050285-002:fa-reporting-auditing-setup:5a17a17d-7ba5-479a-8e9a-a404cf063e21` at 03:12:18UTC.
- Complete was submitted at 03:12:23UTC. The parent workflow logged completion at 03:12:26UTC.
- Child workflow `E-050285-002:create-apfs-aefs-monitoring:E-050285-002:fa-reporting-auditing-setup:5a17a17d-7ba5-479a-8e9a-a404cf063e21` ran as `01a215d7-0d58-717d-ba5d-02b4519f7be8`.
- Activity1 `reconcileFaMonitoring` failed at 03:12:26, 03:12:28 and 03:12:31UTC with the same timestamp type error. The child then logged `Workflow failed`.
- Ready revision `step-sovops-m6-dev-sea--0000431` used image `acrripsovopssea.azurecr.io/v1.0/sovops/workflow/m6/default:455894-20261125-01`.
- [Build455894](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_build/results?buildId=455894) maps that image to source `232653610805c5d4ea2d5347d58259cc364d5e05`. The inspected detached worktree matched that exact commit.

The build was partially succeeded overall because of SAST findings. The running image and ready revision establish the deployed worker identity independently of that overall result.

## Code path

At the pinned commit in `sovops-m6-default`:

- `src/services/fa-monitoring-reconciliation-service.ts:53` defines `createdDate: z.number().optional()`.
- The shared query helper at lines122–135 executes a Cosmos SELECT and parses every returned row through `z.array(recordSchema)`.
- `src/workflows/create-apfs-aefs-monitoring.ts:40–47` awaits reconciliation before record creation. A reconciliation exception therefore prevents fiscal-year eligibility and creation from running.
- `src/workflows/fa-reporting-auditing-setup.ts:110–138` starts the child with parent-close policy ABANDON and does not await child completion.

A Completed setup is not proof that monitoring creation succeeded. The Functions trace about binary/encrypted update-result decoding is not the blocking failure here. The worker consumed Complete, completed the parent, and executed the child.

## Timestamp responsibilities

Top-level workflow instance `createdDate` participates in lifecycle ordering. `isSuperseded` at lines191–224 treats a different, non-deleted FA setup instance with a creation timestamp equal to or newer than the current instance as a superseding lifecycle. This prevents an old completion child from changing monitoring after a replacement setup exists.

Task `trail[].createdDate` is separate. `completionIdentity` at lines165–188 matches the persisted Complete action to `completionTrailTimestamp`. `isSuperseded` also checks for later unlock, reset, cancel or complete actions. These timestamps identify the completion being processed rather than the financial year to generate.

FY2026 and FY2027 eligibility comes from the monitoring creation rules, including effectivity, closing, agency fiscal year and final APFS declaration bounds. It does not come from a row's top-level `createdDate`.

The observed error path `[1, "createdDate"]` identifies a top-level field in a returned row array, not `trail[].createdDate`. The shared parser handles several containers, so this path does not establish that the offending row is a workflow instance. A compatibility correction must preserve lifecycle ordering and raw cleanup snapshots rather than remove the timestamp guard.

## Correction boundary

The initial diagnosis recommended timestamp compatibility at the worker read boundary. The operator subsequently requested the scoped financial-accounting normalization tool below. This does not authorize changes to workflow or audit timestamps, bypassing cleanup/reference guards, or adding a worker-to-Functions callback.

After a verified correction is deployed, recover only the failed child that belongs to the current completion. Recheck agency Required flags and effectivity, closing and final-declaration year bounds before claiming that FY2026 and FY2027 must exist. Those eligibility checks were not reached in this run.

## Financial accounting normalization script

The operator requested `scripts/patch-financial-accounting-created-date.js`. It fetches the entire core API collection without a filter and converts only string `createdDate` values with `new Date(createdDate).getTime() / 1000`. Numeric, null and missing timestamps stay unchanged. Soft-deleted records are included because the request covers the entire collection.

From the workspace root:

```sh
node scripts/patch-financial-accounting-created-date.js --env-file scripts/.env.dev --dry-run
node scripts/patch-financial-accounting-created-date.js --env-file scripts/.env.dev --execute
```

Configuration uses existing `API_BASE_URL`, `CORE_API_KEY` and `ACCESS_TOKEN`. Execute also requires `PATCH_DATA_API_KEY` and an authorized internal developer token. The default file is `scripts/.env`. Review the printed target in dry-run before execute; the default file must not be assumed to point at DEV.

The script validates all candidate dates and identities before any patch. Execute saves original strings and converted values to a private0600 JSON file in the existing ignored `scripts/.maintenance/` directory. It patches only `/createdDate`, with `projectNumber` as partition key, through `PATCH /patch-data/core/financial-accounting` in batches of50. The existing endpoint also updates Redis. The script checks patch/cache counts and returned timestamp values and exits nonzero if confirmation is incomplete.

Reruns skip timestamps already converted to numbers. A failed batch can leave earlier batches committed. The ad-hoc endpoint does not provide a script-level ETag fence, so avoid concurrent timestamp maintenance. JavaScript Date semantics apply: fractional seconds are preserved, and date-time strings without an explicit timezone use the machine's local timezone.

Verification passed3 focused logic tests and all91 script tests. The real CLI ran against an isolated HTTP fixture with108 records, converted105 string values across3 batches, preserved other fields, and performed no patch on rerun. Additional runs proved invalid-date preflight, malformed GET rejection, unconfirmed patch/cache failure and incorrect returned timestamp failure. Backup contents and0600 permissions were verified. No live environment API was called, and no data migration was executed.

The tool only normalizes `financial-accounting`. It does not establish which container caused Bug1563478 and does not recover the failed Temporal child.

## Repeatable evidence query

The worker logs are in `law-rip-sovops-dev-sea`, workspace `666511e0-0528-4f67-9b05-d93e7bf15f73`. Functions traces are in `ain-sovops-m6-dev-sea`.

```kusto
ContainerAppConsoleLogs_CL
| where TimeGenerated between(datetime(2026-11-26T03:12:15Z)..datetime(2026-11-26T03:14:00Z))
| where ContainerAppName_s == 'step-sovops-m6-dev-sea'
| extend d = parse_json(Log_s)
| where d.meta.workflowId contains 'E-050285-002:create-apfs-aefs-monitoring'
| project TimeGenerated,
    message = tostring(d.message),
    activity = tostring(d.meta.activityType),
    attempt = toint(d.meta.attempt),
    runId = tostring(d.meta.workflowRunId),
    error = tostring(d.meta.error.message)
| order by TimeGenerated asc
```

## Access and action limits

Direct DEV Cosmos SELECT returned403 with a network/firewall denial. Both browser paths redirected to ADB sign-in. No Reset, Complete, monitoring write, workflow recovery, deployment, code correction or PR was performed in this investigation. The defect was created and read back with its exact run and error evidence.

See [[M6 E-048186-008 FA Setup Reset Diagnosis]] for a different reset-readiness failure. This incident has confirmed HTTP200 reset and a failed child, so the earlier diagnosis must not be reused.
