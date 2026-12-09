# M6 PRD HTTP Function Outage 2026-11-24

Related: [[M6 Operations and Testing]], [[M6 Architecture Overview]].

## Scope

Read-only Azure CLI investigation on 2026-11-24, approximately 15:40–15:50 UTC. No restart, deployment, configuration change, credential disclosure or production data write. Subscription `ADB-Production`; resource group `rg-sovops-m6-prd-sea`; Function App `fn-flex-sovops-m6-prd-sea`; Application Insights `ain-sovops-m6-prd-sea`.

## Confirmed evidence

- ARM reports `Running`, `enabled=true`, `availabilityState=Normal`, Node 22, Flex Consumption, 4096 MB instance memory, maximum 100 instances, HTTP concurrency 16, no Always Ready instances. These management-plane values do not establish HTTP availability.
- App Insights last completed HTTP request in the queried window: `outbound`, 200, timestamp `2026-11-24T12:30:29.7196007Z`, duration 570.3842 ms, instance `0--a1ef950d-559e-4888-91f8-09e89c3db73e`.
- That instance explicitly logged `Function group target is http` at 11:33:07 UTC, then graceful shutdown/Redis cleanup and `Job host stopped` at `12:32:35.5084248Z` (19:32:35 UTC+7). A graceful stop alone does not prove a fault; it may be ordinary scale-in.
- Azure platform detector `functionsHttpScale`, requested interval 12:00–15:45 UTC, returned successful HTTP traffic through bucket 12:30. Every returned bucket from 12:35 onward contained only 5xx. Summary: 984 5xx; the returned data also includes pre-request-window buckets from 11:45 and ends at 15:25, so its totals are not a strict 12:00–15:45 count.
- Timer functions continued succeeding through 15:40 UTC on other instances. Flex trigger groups are separate; successful timers do not prove the HTTP group is healthy.
- Direct GET `/` timed out at 20 seconds after TLS completed in 0.464 s, zero response bytes. GET `/api/keys` without credentials timed out at 15 seconds, zero bytes. A no-proxy request also timed out. These probes do not exercise authenticated business logic. DEV `/api/keys` also timed out locally; platform PRD 5xx evidence independently confirms production impact.
- Average CPU was low in queried 15-minute buckets; maximum reported memory remained below the configured 4 GiB. No aggregate saturation evidence. Aggregate data cannot exclude a specific worker problem.
- Latest deployment metadata reports `VSTS_FUNCTIONS_V2`, status 4, complete and active, 11:32:17–11:32:44 UTC. HTTP requests continued succeeding for nearly another hour. No proof deployment caused the outage. The deployments ARM response was malformed (JSON followed by an HTML runtime-error page); do not treat it as a clean successful deployment-history response.

## Other errors and diagnostic limits

- App Insights recorded 14 exceptions `node exited with code 1 (0x1)` from previous day 20:03 UTC through current day 04:00 UTC. Thirteen warning traces report Datadog `ETXTBSY` copying its serverless compatibility binary into `/tmp/datadog/`. Neither signature coincides with the 12:32 shutdown; causality is unproven.
- `FNAPPHostOffline` labels three Node EOL warning messages as resolved startup failures, despite corresponding instances subsequently logging `Host started`. This is not proof that Node EOL caused an outage.
- `WorkerUpstreamStatus` returned an internally inconsistent “100%” critical message with zero underlying errors; do not use that diagnostic to attribute root cause.
- Resource Health is unsupported for this plan. `/instances` returned an empty list despite continuing timer telemetry; it cannot establish no workers exist. `ColdStartFailuresWorkflowNode` could not identify a cold-start failure. `FNAPPDiagnosticEvents` reported no events.
- App Insights request telemetry alone missed the current platform 5xx because no HTTP invocation completion reached that sink. Use platform detector request statistics as well. Successful request field values are strings (`True`), so use `tolower(tostring(success)) == 'false'` for failure counts, or inspect HTTP codes. CLI query defaults also restrict time: explicitly pass `--offset 24h` rather than relying only on KQL `ago(24h)`.

## Assessment and safe next actions

[INFERENCE] Failure is localized to the HTTP serving path after the previous HTTP host stopped: routing, allocation/reactivation or HTTP-host startup, not an established business-function exception. Exact platform cause remains undetermined without deeper Azure routing/allocation logs or support investigation.

A controlled Function App restart is a possible recovery attempt, not a proven fix; requires production-change authorization. It can interrupt active HTTP/timer invocations and lose volatile process state. After any approved recovery, validate a safe authenticated read endpoint, platform 2xx/5xx, and fresh HTTP invocation telemetry. If unrecovered, escalate to Azure support with the app resource, HTTP instance ID and 12:30–12:35 UTC transition. Do not roll back or disable Datadog solely on the older error signatures.

## Evidence queries

```kusto
requests
| where resultCode != '0'
| project timestamp, name, resultCode, duration, cloud_RoleInstance
| order by timestamp desc
| take 20
```

```kusto
traces
| where cloud_RoleInstance == '0--a1ef950d-559e-4888-91f8-09e89c3db73e'
| where message has 'stopped' or message has 'shutdown' or message startswith 'Function group target is'
| project timestamp, message, cloud_RoleInstance
| order by timestamp desc
```

Platform evidence: read-only ARM detector endpoint under the Function App resource, `/detectors/functionsHttpScale?api-version=2024-04-01&startTime=2026-11-24T12:00:00Z&endTime=2026-11-24T15:45:00Z`.

## Authorized restart attempt — 15:48 UTC

User explicitly authorized a production Function App restart. At `2026-11-24T15:48:23Z` (22:48:23 UTC+7), executed:

```sh
az functionapp restart --subscription a1da2043-182f-4a8c-9b03-03a55cf313c2 --resource-group rg-sovops-m6-prd-sea --name fn-flex-sovops-m6-prd-sea
```

Azure returned `AuthorizationFailed`: current signed-in user lacks `Microsoft.Web/sites/restart/action` on the app. Command exited 1. Restart was not performed; no alternate identity, permission change or workaround was attempted.

Subsequent GET `/api/keys` still timed out after 15.003 seconds with zero bytes, TLS 0.459 seconds. A fresh 15-minute App Insights query returned no completed HTTP requests or `Job host started`/`Job host stopped` records. This is a current-state check, not post-restart recovery verification.

Recovery remains blocked pending an operator with restart permission on this exact app, or approved RBAC/PIM activation for the current identity. A suitable narrowly scoped role may be Website Contributor on the Function App; organizational access policy decides the actual grant. No claim of recovery or root-cause resolution.
