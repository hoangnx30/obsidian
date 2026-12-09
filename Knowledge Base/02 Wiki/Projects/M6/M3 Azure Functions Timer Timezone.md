# M3 Azure Functions Timer Timezone

Related: [[M6 Operations and Testing]], [[M6 Container Apps Jobs and Internal Tools Migration Plan]].

## Verified configuration — 2026-12-03

Read-only Azure CLI inspection found M3 Linux Function Apps `fn-flex-sovops-m3-{dev,tst,fix,reg,prd}-sea`, all Running. None has a `WEBSITE_TIME_ZONE` or `TZ` app setting. Production plan `asp-fn-flex-sovops-m3-prd-sea` is `FC1` / `FlexConsumption`.

**Timer CRON expressions are interpreted in UTC (UTC+0), not Manila time.** Many source schedules manually offset the hour to meet business times in Philippine time (Asia/Manila, UTC+8).

## Deployed production examples

`az functionapp function list` returned these timer bindings directly from `fn-flex-sovops-m3-prd-sea`:

| Timer | CRON | UTC schedule | Manila schedule |
| --- | --- | --- | --- |
| `activity-period-setup-status` | `15 0 16 * * *` | Daily 16:00:15 | Daily 00:00:15 the following day |
| `scheduled-signing-effectivity` | `0 3 16 * * *` | Daily 16:03 | Daily 00:03 the following day |
| `sync-delegation` | `0 0 17 * * *` | Daily 17:00 | Daily 01:00 the following day |
| `quarterly-ppr` | `30 1 0 16 1,4,7,10 *` | Jan/Apr/Jul/Oct 16 at 00:01:30 | Same dates at 08:01:30 |

The first two source examples explicitly document UTC conversion: `../m3-functions-new/src/functions/job/activity-period-setup-status.js:4-12` and `../m3-functions-new/src/functions/scheduled-signing-effectivity.js:21-23`. Delegation declares `1AM PHT` in `src/functions/sync-delegation.js:8-10`.

## Operational constraint

[Microsoft timer-trigger documentation](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer#ncrontab-time-zones) specifies UTC as the default and states that `WEBSITE_TIME_ZONE` and `TZ` are unsupported on Linux Flex Consumption/Consumption. Do not assume setting either is a supported way to change this app's timer timezone. Local date/month/day boundaries must also be converted when writing UTC schedules.

## Verification boundary

Observed live Azure resource configuration and deployed timer metadata; inspected local source comments. Did not invoke jobs, inspect execution history, modify settings, or certify every timer's business-time correctness. Local comments alone are not deployment evidence.
