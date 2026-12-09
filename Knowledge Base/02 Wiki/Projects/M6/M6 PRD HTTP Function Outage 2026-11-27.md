# M6 PRD HTTP Function Outage 2026-11-27

Related: [[M6 PRD HTTP Function Outage 2026-11-24]], [[M6 Operations and Testing]], [[M6 Architecture Overview]], [[M6 Notification Tabs and Read State Ticket 1558449]].

## Scope and conclusion

User reports two production outages around14–15h and supplies a screenshot mixing Redis worker crashes, a Temporal decode warning and WorkerTerminate errors. Read-only Azure investigation on2026-11-27 starting08:53UTC confirms repeated HTTP serving gaps and platform5xx. Timers continue. The morning Redis crashes and afternoon HTTP outages are separate evidence sets; do not attribute the latter to Redis or Temporal without matching timestamps.

Resources: subscription ADB-Production, resource group `rg-sovops-m6-prd-sea`, Functions `fn-flex-sovops-m6-prd-sea`, App Insights `ain-sovops-m6-prd-sea`. All query timestamps are UTC; Vietnam is UTC+7. Screenshot latest Redis exception02:08:29UTC is09:08:29Vietnam, not14:08.

## HTTP timeline

These are gaps between completed HTTP invocation telemetry, not exact independently measured user-visible downtime boundaries. Azure platform5xx corroborate loss of service within the gaps.

| UTC gap boundaries | Vietnam time | Evidence |
|---|---|---|
|07:03:45.710 →07:36:51.961|14:03:45 →14:36:51|Both prior HTTP instances drain/stop07:05:02 and07:06:00; HTTP returns after deployment457329.|
|07:44:56.042 →08:07:49.556|14:44:56 →15:07:49|Remaining HTTP instances drain/stop07:47:19 and07:47:21; HTTP returns after deployment457380.|
|08:24:30.220 →08:55:20.902|15:24:30 →15:55:20|Additional recurrence: prior HTTP instances drain/stop08:22:19 and08:26:47; new HTTP hosts start08:55:17–23 after deployment457432.|

First-gap instances: `0--761ddd8b-c41f-4ed6-9712-58f9b22bed01`, `0--92311db1-09ee-48fb-9580-544bb9cb13ec`.

Second-gap final instances: `0--7751222b-90e4-407b-9d5e-efb9ed5821b2`, `0--f7722796-4fb3-45df-948e-9334331d5f9c`.

Third-gap instances: `0--00c22406-6814-4ff9-a0cb-41a0b3531a75`, `0--bd9b360f-f4e7-487c-82c7-303aae7a9038`.

HTTP shutdown sequence is explicit `DrainMode mode enabled` → listener stop → `Stopping JobHost` → `Job host stopped`. This is graceful host draining, not an observed Node uncaught crash in those windows. It does not reveal why the platform initiated drain or failed to restore serving capacity.

Platform `functionsHttpScale` detector shows, for example,07:15bucket76/78requests5xx and07:25bucket106/106requests5xx;07:40bucket467/467requests2xx;07:50bucket33/40requests5xx;08:10bucket399/400requests2xx. Later08:30/08:35buckets show6/6 and2/2requests5xx. App Insights completed HTTP requests omit these platform failures, so its request success count alone is misleading.

The detector returned buckets outside the requested start and lagged the requested end. Its total4345xx is not treated as a strict count for the user's two incidents. Near-current detector requests can also reject an end time newer than14.5minutes ago.

Timers continue succeeding throughout07:05–08:30, including `timerRecalculatePPR` and financial-accounting escalation. Flex trigger groups are separate; this is not evidence that HTTP is healthy, nor that the entire Function App process fleet died.

## Deployment correlation, not established cause

- [457227](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=457227): production `bf37e5f0`, finished06:31:11UTC; mass host replacement follows06:32.
- [457329](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=457329): the same `bf37e5f0`, finished07:35:44; new HTTP serving resumes07:36:51.
- [457380](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=457380): production `7921ae19`, finished08:06:44; HTTP resumes08:07:49.
- [457432](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=457432): the same `7921ae19`, finished08:54:05; HTTP resumes08:55:20.

These pipeline overall results are partiallySucceeded, not globally green. Published source pins and deployment windows are observed; this investigator queues nothing. Read-only Activity Log shows publish metadata requests around07:35:40/08:06:39, not a restart/write before the first two gaps. WorkerTerminate/request-complete errors at07:36:40 belong to the redeployment/draining interval, after the first serving gap began. Failed Kudu extensions/command diagnostic requests are not evidence of an application crash or permission to execute commands.

## Redis is a real separate worker-fatal defect

Exceptions00:00–09:00UTC contain10`WorkerProcessExitException: node exited with code1`, all between00:00:26 and02:08:29UTC. Trace queries show the same ten Redis `Socket closed unexpectedly` uncaught errors and no such signature during07:00–08:30. Latest screenshot exception02:08:29 includes two earlier Temporal warnings followed by the fatal Redis TLS stack; co-location in captured console context does not establish causality.

Production source snapshot `bf37e5f0157161198f8b193633b161522b032bdf`:

- `src/utils/redis.js:150–218`, `createRedisClient`, returns `createClient(conf)` without an error listener. `getRedisClient` catches promise failures, not later asynchronous EventEmitter errors.
- The separate installed `@asiandevbank/common-api-ts/dist/infra/redis.js` implementation also lacks a listener and has its own clients. A future fix must examine both factories rather than only one caller.
- Production lock and installed SDK agree on Redis4.7.1 / `@redis/client`1.6.1. Installed Redis README356 explicitly warns that a missing error listener can terminate Node.

Executed the actual deployed Redis module in isolated Node subprocesses using the real SDK, with local-only synthetic settings and no `connect()` call. Emitting `error(new Error('Socket closed unexpectedly'))` on the constructed client from `setImmediate` finds zero error listeners and terminates the child with exit1/unhandled-error output. A child-only observer listener control stays alive and exits0. No source changes, sockets, Redis/Azure requests or global exception suppression. This proves the fatal event mechanism, not the cause of the afternoon serving gaps or the underlying Redis disconnect.

## Temporal warning is handled

`src/functions/workflow/updateTaskResponseV2.js:421–434` catches `Unknown encoding: binary/encrypted` from `executeUpdate('taskReplyUpdate')`, warns, and returns null. Lines450onward read Cosmos; unchanged stored state can produce202. This is the Functions Temporal client, not the separate Temporal worker. The warning does not directly invoke Redis or kill the process. Sixty matching standalone warning traces occur00:20–01:42UTC; historical warnings are also embedded in worker-exit console context.

Payload-codec configuration is a separate integration concern. Do not disable encryption or Temporal solely to remove this warning.

## Platform findings and limits

ARM reports Running/Normal, Node22, Flex Consumption,4096MB/instance, HTTP concurrency16, maximum100instances, `alwaysReady: []`, update strategyRecreate. These management-plane values do not prove serving health. No capacity or memory saturation conclusion is made from this configuration.

`FunctionAppOfflineHistory` reports host never offline; `FNAPPDiagnosticEvents` returns no events; `ColdStartFailuresWorkflowNode` cannot identify a cold-start failure. These detectors do not explain or negate the corroborated HTTP5xx. The observed pattern is compatible with an HTTP-group drain/scale-in/reactivation/routing failure, but that is an inference, not the proven Azure-internal root cause.

One unauthenticated current GET `/` returns401 in0.509s after the latest deployment. It proves an HTTP response at that moment, not authenticated business-flow recovery or durable availability. Recent completed invocation telemetry corroborates HTTP serving through08:59:07UTC. No customer transaction or authenticated business write was exercised.

## Next actions

1. Escalate the repeated HTTP-group drain/no-serving-capacity pattern to Azure support with the UTC transitions, instance IDs, platform5xx and deployment IDs above. Ask for Flex allocation/reactivation/routing and drain-reason evidence, not only application exception counts. Compare [[M6 PRD HTTP Function Outage 2026-11-24]].
2. With explicit production-change approval, evaluate an HTTP Always Ready instance as a containment experiment. It adds baseline cost and is not a proven permanent fix. Do not change plan/concurrency/Always Ready or redeploy repeatedly without authorization and a before/after serving check.
3. Fix Redis event handling at the shared client factories, preserving command errors and existing Cosmos fallback. Do not install a process-wide uncaughtException handler to continue after arbitrary corruption. This protects against the separately proven morning worker-fatal path.
4. Align the Functions Temporal client payload converter with the worker/platform contract if result decoding is required. Track independently from the afternoon outage.

## Reproducible telemetry queries

Run App Insights CLI with an explicit `--offset 24h`; queries alone do not override its default request timespan.

```kusto
requests
| where timestamp between (datetime(2026-11-27T06:55:00Z) .. datetime(2026-11-27T09:10:00Z))
| where resultCode != '0'
| summarize n=count(), firstSeen=min(timestamp), lastSeen=max(timestamp) by cloud_RoleInstance
| order by firstSeen asc
```

```kusto
traces
| where timestamp between (datetime(2026-11-27T07:00:00Z) .. datetime(2026-11-27T08:30:00Z))
| where message in ('DrainMode mode enabled', 'Stopping JobHost', 'Job host stopped')
| project timestamp, message, cloud_RoleInstance
| order by timestamp asc
```

Platform detector endpoint is the Function App resource plus `/detectors/functionsHttpScale?api-version=2024-04-01&startTime=2026-11-27T06:45:00Z&endTime=2026-11-27T08:45:00Z`. Keep table columns with returned rows; do not assume requested-window filtering.

No production restart, configuration change, deployment, database write, permanent test, source fix or PR was performed for this investigation.

## New report checked at12:47UTC,19:47Vietnam

User reports production unavailable again. Fresh read-only queries show no completed HTTP invocation during the preceding90minutes; the latest HTTP completion over a six-hour search is `outbound`,200, at11:12:45.691476UTC,18:12:45Vietnam. No HTTP invocation recovery is established.

### Serving instances and drain

| Instance | Last completed HTTP UTC | Drain UTC | Host stopped UTC |
|---|---|---|---|
|`0--399217fd-00be-4b63-9c24-f287eafc695a`|11:12:09.212|11:14:13.927|11:14:14.210|
|`0--5b294613-16a9-4eaf-a7fb-651ce33fa7c9`|11:12:28.726|11:14:41.472|11:14:41.741|
|`0--6d3c2f7c-755b-431f-9019-73887339c535`|11:12:45.691|11:15:09.968|11:15:10.239|

The last serving HTTP instances again enter explicit DrainMode and stop gracefully, roughly two minutes after their last observed request. This matches the earlier mechanism but does not identify the initiator or the Azure-internal scale/reactivation failure.

### Failed recovery evidence and deployment distinction

[Build457534](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=457534) deployed `cf00d23cecd17c468125e5546d6f0bfac8f5f1c1` and finished10:54:07UTC; HTTP invocations subsequently ran10:55–11:12. [Build457576](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=457576) redeployed the exact same source and finished12:20:37UTC. Its PRD stage and AzureFunctionApp task succeeded; overall is partiallySucceeded and its test stage skipped.

Forty hosts drain at12:21 following this redeployment, and other hosts start through12:34. Nevertheless, no subsequent completed HTTP invocation appears in the current App Insights query. Do not carry forward the earlier assumption that another successful redeploy restores HTTP service.

Read-only Activity Log11:00–12:48 finds publishing metadata at12:20:34, no matching explicit restart/config/write operation at the11:14–11:15onset. This does not expose internal platform drain actions.

### Corroboration and limits

- Platform HTTP detector returns all5xx in the11:20,11:30,11:35,11:40,11:45,11:55,12:00and12:05buckets:3,8,14,8,2,1,7and7requests respectively. Its later12:20bucket reports5requests/5successful; those responses do not establish business invocation recovery after deployment. A focused12:15–12:32request returns only that12:20bucket, so there is no fresh per-request platform classification after it in this response.
- Timer invocations still complete successfully at12:45UTC,19:45Vietnam. As before, a live timer group does not establish live HTTP serving.
- Last-four-hour exceptions contain aborted request streams and one WorkerTerminate/request-complete error at10:55, but no Node process exit/Redis uncaught signature. Recent trace errors contain one gRPC EventStream failure at12:23:18, after redeployment and long after the initial11:12serving gap. No startup indexing/load failure, Redis fatal event or Temporal decode warning is observed in the current90minute trace query.
- ARM still reports Running/Normal, Node22,4096MB, maximum100instances, HTTP concurrency16, `alwaysReady: []`, update strategyRecreate. This is configuration, not proof of capacity or availability.
- `functionappdownanderrors` gives no specific failure rows. `funcplatcheck` explicitly states Flex Consumption support is not implemented, then emits a generic healthy-running-functions message. Do not use that green message to negate the actual HTTP incident or identify root cause.

Current assessment remains an HTTP-serving drain/no-reactivation/routing incident, not an established Redis/Temporal process crash. Exact cause remains unproven without Azure platform allocation/drain/routing records. Escalate this repeat while active and supply the three instance IDs and11:12–11:15UTC transition, plus the failed12:20redeployment recovery. With operator approval, an HTTP Always Ready instance is a potential containment experiment with baseline cost, not a certified fix. No restart, configuration write, deployment, business request, source edit, permanent test or PR was performed by this investigator for the new report.

## Deep investigation and signed reproduction,12:56–13:12UTC

User explicitly requests deeper investigation to distinguish platform from application code. No production configuration, restart, deployment or business command is authorized or performed by the investigator.

### Exact artifact and startup findings

Fresh production source is `cf00d23cecd17c468125e5546d6f0bfac8f5f1c1`, merge of PR113388/enhance Redis error handling. In-repo `src/utils/redis.js:219–224` now registers an error listener. A new isolated Node replay with the exact deployed factory and matching real Redis SDK observes one error listener, logs the synthetic socket error and exits0/stays alive without a connection. The old fatal replay applied to `bf37e5f0`, not this updated source.

The production lock pins Functions4.15.0, Datadog compat0.18.0, dd-trace6.12.0 and shared API0.0.21. Original local shared API installation is0.0.20, so it is not a complete production dependency replica. Source review and a focused isolated handler probe avoid claiming a full dependency-accurate local host replay.

Independent source review finds no application-owned central startup hook, import-time awaited network connection or startup loop. Redis/Temporal/token/dependency connections are lazy in invocation helpers. Document/Cosmos SDK object construction is synchronous. `src/functions/**/*.js` registrations load normally. SIGTERM handlers clean up and exit only after a shutdown signal; they do not establish who initiated drain.

After the12:20redeploy, HTTP instances `0--47c9ac77-344d-49b0-8648-b09318b457d1` and `0--421b3512-7ca3-4058-b6b8-75986f541547` load151functions, log worker initialized and host started12:21:58/12:22:04. Neither records an Executing event, user log or error before gracefully draining/stopping12:23:32/12:24:26. This materially weakens an application import/indexing blockage.

### Corrected readiness attribution

The platform detector includes `No ScriptHost instance is available`, but correlation identifies the underlying `NoScriptHost` traces on timer groups:

- `0--824837f6-c5a0-459b-b89b-c09ed4ef41ec`: `timerkeepstatecountrysummary`,12:23:08.
- `0--eb504248-2139-4e8a-8dd5-ffae3d3be38b`: `timersyncm3_allocation`,12:25:08.

These are not the two HTTP instances and occur during timer startup transitions. They are not accepted as the HTTP root cause. The detector's dominant Node22EOL warning and WorkerUpstreamStatus's inconsistent100%/zero-error message likewise are not causal proof.

### Healthy-to-failing transition observed directly

Another operator's [same-source deployment457598](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=457598) finishes13:00:56UTC. HTTP invocation telemetry resumes13:02:07, and the authenticated production browser performs real successful read requests against the direct Functions hostname, not APIM. Runtime status through authenticated ARM returns200/Running at13:06:25 on `0--b1841f60-a255-43b6-bac4-9251f2c0b3fa`.

Then four serving HTTP instances drain/stop13:08:05–13:08:07UTC:

- `0--b1841f60-a255-43b6-bac4-9251f2c0b3fa`
- `0--66b7181f-7344-4ecc-acad-c49ed4332db9`
- `0--5d00b745-4216-45fe-8671-6bb10c5f0a05`
- `0--e748dee4-5f9c-4394-8ad5-887c5deb94f9`

Last completed HTTP invocation in the queried transition is13:05:45. The drain follows natural inactivity, not injected failure or an investigator-issued restart. Timers still complete13:10. The subsequent query has zero HTTP group startup traces and zero completed HTTP invocations after13:08:07; trace sampling/ingestion remain limits, but signed live probes independently fail.

### Signed dependency-free probe

`src/functions/outbound.js` rejects an unknown API with400 before `hasAccess` and all service/Redis/Cosmos/Temporal calls. Evaluating the actual handler with synthetic invalid input proves400 and zero dependency calls locally. This is not claimed as a production400.

The authenticated browser's already-captured key bootstrap response supplies only the scoped outbound key, and its successful request supplies a current bearer. The bearer audience matches production and expires14:32:49UTC; the cached response is complete. Credentials remain private/in-memory and are not stored in this note. No new key-refresh request is issued.

| Surface | UTC completion | Observed result |
|---|---|---|
|Signed direct GET `/api/outbound/__http_forensics_invalid__?probe=01231745-b6f0-4f3d-ac79-7a104178e8b9`|13:08:56.989|Client aborts after20seconds without response.|
|Signed direct GET with probe `1531b502-c6ab-4cb7-9230-767737ae6820`|13:11:24.819|DNS/TCP/TLS complete; TLS reached within1.529seconds of probe start; no HTTP response within60seconds.|
|Authenticated ARM `/hostruntime/admin/host/status` in parallel|13:11:10.180|408/RequestTimeout after45.502seconds.|

This reproduces the user's failure on a route that cannot be waiting for the application's downstream services. It also bypasses APIM. It strongly localizes the failure before handler dispatch, in HTTP activation/host transport/EasyAuth/instance state, rather than business logic. It does not alone distinguish an Azure defect from a platform configuration or post-indexing instrumentation interaction.

Azure support correlation IDs:

- Healthy ARM status server request/correlation: `5dd234a4-a08c-40cf-bce7-9e0800771478`, client `8bd41749-1ddf-4447-96e9-8a92f5b7f79c`.
- Failing ARM status server request: `4ce17040-9f80-4d27-9357-a25bc4e69d6a`, client `0af4d03c-c1b9-410e-a717-1ca0010f0106`.

### Configuration, diagnostics and remaining access

EasyAuth is enabled, requires authentication on all paths, and allows the production audience. Anonymous401/redirect responses therefore cannot certify worker health. Public network access is enabled; no private endpoint/client certificate requirement or inbound IP deny rule is observed. All outbound traffic is VNet-routed through `snet-prd-sovops-core-flex`. Reading the subnet/NSG/routes is denied by RBAC (`Microsoft.Network/virtualNetworks/subnets/read`), so that path is not certified.

No diagnostic-settings exports or scale-controller logging setting are configured. Shared APIM resource `api-rip-common-prd-sea` is visible in DNS but not in authorized Resource Graph results across the available subscriptions; its private gateway logs cannot be queried here. The observed frontend and the failing signed probe call Functions directly, so APIM is not required to reproduce the failure.

Returned maximum memory samples for the prior serving HTTP instances are about660–690MB against4096MB configured; they show no sampled memory exhaustion. CPU metric returns zeros and is not treated as reliable proof of no CPU problem. Regional quota API is unsupported, and its detector requires region input, so quota exhaustion is not claimed ruled out.

The Datadog preload syntax matches its [official Azure Functions/Flex instructions](https://docs.datadoghq.com/serverless/azure_functions.md). Dependency-source review finds compat catches synchronous startup errors and does not await child readiness; dd-trace initialization is mostly guarded. Successful worker initialization rules out a universal preload startup block, not every post-indexing instrumentation interaction. No instrumentation is disabled in production.

[Microsoft scale-controller diagnostics](https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring#configure-scale-controller-logs) describes reason-per-worker-count logging in preview with monitoring cost. It is currently absent; platform owners must verify support/applicability to this Flex app before approving diagnostic changes. Production `host.json` excludes Request telemetry from sampling.

### Actionable conclusion

Reproducible failure is before business handler execution after HTTP group drain. The strongest remaining owner is the Functions platform/HTTP activation path, including its EasyAuth/VNet/host transport configuration. No evidence justifies patching Redis, Temporal or endpoint logic to address this specific failure, and the in-repo Redis fatal-event fix is already present.

Next needed evidence is the platform's drain decision and HTTP replacement/activation/dispatch record for13:08–13:11UTC, correlated with the request IDs above, plus permitted subnet/NSG/route inspection. Escalate Azure support/platform owners with this packet. An authorized HTTP Always Ready experiment could avoid the idle-to-zero transition at additional baseline cost, but is not a certified permanent fix. An instrumentation A/B would require a separate approved production change; it is not performed or labeled necessary from these data.

No source edits, permanent tests, PR, deployment, restart or configuration change. Only diagnostic GETs and ordinary authenticated page reads are exercised; no workflow/action/backfill command is submitted.

## Terraform reference repository follow-up

User supplies [tse-references/sovops](https://dev.azure.com/asiandevbank/tse-references/_git/sovops). Read-only source snapshots examined: default `main` at `9db4846d01d0dfa423555fdddaf95ab150dd46d7` and branch `m6` at `16e408581070c8f8a0304719deff4ac4c129b609` (2026-09-11). These are source snapshots, not proof of the Terraform Cloud revision applied to production.

### What this repository actually owns

- `rip/prd/main.tf:4–17` maps remote references, including `m6 = "sovops-m6-prd"`. `rip/common/backend.tf:1–11` reads those workspaces through `terraform_remote_state`, organization `asiandevbank`. This is a consumer of M6 infrastructure outputs, not the declaration of its Function App.
- `rip/common/workflow.tf:516–798` defines the M6 worker environment and CPU/memory; `output "workers"` exports this data at1086–1089. CPU2/memory4Gi here describe worker configuration, not the Functions HTTP hosting configuration. Its PRD `USE_AMR = "false"` and Redis/Cosmos endpoints are consistent with previously observed deployment settings, but do not prove that worker output has been applied.
- `rip/prd/nsg.tf:82–111` exports allow-rule descriptions for M6 Redis6380, AMR10000 and Cosmos443. They are `output "outbound_rules"`, not NSG resources or proof of the rules attached to the live Functions subnet. The PRD/FIX TODO comments alone do not establish incorrect addresses.
- `rip/prd/subnet.tf:3–5` exports `subnet_number = 7`, not the CIDR, delegation, routes, private DNS or effective NSG of `snet-prd-sovops-core-flex`.
- Full source search in both snapshots finds no resource declarations or host configuration for Flex Always Ready, HTTP concurrency, EasyAuth, site update strategy or diagnostics. The visible repository inventory has no separate M6 reference repository; local M6 packages likewise contain no Terraform files. The provisioning source/VCS mapping of workspace `sovops-m6-prd` remains unavailable in the examined sources. Editing `workers.m6` would not establish a change to the Functions HTTP host.

### Fresh Azure configuration evidence

Authenticated ARM reads again return Node22,4096MB, maximum100, HTTP concurrency16, `alwaysReady: []`, update strategy `Recreate`, VNet route-all enabled and integrated subnet `snet-prd-sovops-core-flex`. ARM state remains Running/Normal; this is not a new assertion of HTTP serving recovery.

The deployed package container is `https://sam6fnprdsea.blob.core.windows.net/function-releases`. A new authenticated storage-account read shows `publicNetworkAccess = Disabled`, two approved private endpoint connections and firewall defaultAction Allow. Disabled public access still matters despite defaultAction Allow; successful connectivity depends on the private network path.

[Microsoft Flex documentation](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan#deployment) states that code-package apps retrieve their package on startup. Therefore checking package-storage private DNS, Blob443 reachability and effective routing from the actual Flex subnet is relevant to the unresolved activation failure, even though the safe business handler itself has no downstream dependency. This is an investigation hypothesis, not proof of a storage outage. A new bounded App Insights search12:20–13:15UTC for package-storage, host-storage and DNS-resolution signals returns no matching records; missing activation telemetry does not rule the hypothesis out. DNS resolution from the investigator's workstation returns public addresses through privatelink CNAME chains and cannot certify private DNS inside the Azure VNet.

### What Terraform can help change, and where not to change it

Find the provisioning module/VCS source behind workspace `sovops-m6-prd` and the shared network module owning `snet-prd-sovops-core-flex`; those are the necessary sources for a host/network fix, not this repository's Temporal worker output. No exact provisioning file/variable can be responsibly named from these reference-only snapshots.

An approved HTTP-group Always Ready experiment is relevant to avoiding the observed idle-to-zero transition, but an empty setting is a supported default, not proof of misconfiguration or root cause. [Microsoft documents](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan#always-ready-instances) a minimum of two always-ready instances with zone redundancy enabled and ongoing baseline charges. Choose the count only after checking that setting. It is containment to verify with authenticated idle/reactivation probes, not a certified permanent fix.

Do not change `workers.m6.resources`, switch Redis/AMR, relax EasyAuth or enable public storage access as a substitute for proving the failing activation path. `Recreate` may matter to deployment interruption, but does not explain the separately observed post-idle failure by itself. No Terraform init/plan/apply, source change, PR, restart or Azure configuration write was performed.

### Cosmos configuration location clarification

Follow-up asks whether the supplied Terraform repository can set up Cosmos. Re-reading `main` confirms M6 connection configuration at `rip/common/workflow.tf:535–544`: `workers.m6.environment.COSMOS_ENDPOINT`, with PRD `https://cdb-sovops-m6-prd-sea.documents.azure.com`. PRD outbound-rule descriptions at `rip/prd/nsg.tf:97–110` allow TCP443 to `cosmos-m6-sea`/`10.112.50.51` and `cosmos-m6-ea`/`10.112.50.52`. These configure a consumer endpoint and exported network inputs, not a Cosmos account.

A focused repository-wide search finds no resource declarations, `azurerm_cosmosdb`, `Microsoft.DocumentDB`, consistency policy, autoscale settings or partition-key declarations. Account/database/container provisioning, RU/autoscale, replication regions, backup and consistency settings are not defined in the examined snapshot. The previously mapped workspace `sovops-m6-prd` remains an infrastructure ownership lead, not proof that its unseen source declares Cosmos. No Terraform execution or Cosmos configuration change.
