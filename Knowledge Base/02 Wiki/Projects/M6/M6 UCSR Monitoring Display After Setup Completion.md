---
tags:
  - m6
  - ucsr
  - angular
  - temporal
  - bug-fix
---

# M6 UCSR Monitoring Display After Setup Completion

Azure work item `1490449` reported that [[M6 Country and Reporting Flows|UCSR Monitoring]] fields did not appear automatically after completing UCSR Setup for an `Administration / Active` project. The fields appeared only after a page refresh.

## Root cause

The Temporal Setup workflow starts the first annual Monitoring child from its asynchronous `afterTaskReply` hook. The synchronous Setup completion response can therefore reach Angular before the Monitoring workflow instance is queryable.

The Angular completion pipeline refreshed the UCSR Setup lifecycle and `country-system` rows, but it never refreshed `UcsrMonitoringLifecycleService`. A full page reload did call that service, which explains why manual refresh exposed Monitoring.

### Why `?wait=true` does not remove the race

Angular already calls `updateTaskResponseV2` with `?wait=true` through `FmSetupLifecycleService.complete()`. The Functions endpoint therefore uses Temporal's synchronous `taskReplyUpdate` and waits up to 35 seconds for that update result.

However, `taskReplyUpdate` awaits `applyTaskResponse` only. The definition-driven worker starts `afterTaskReply` and stores its promise in `pendingPromises` without awaiting it before returning the update result. Therefore `wait=true` guarantees that the Setup task/instance transition is persisted, but does not guarantee that the UCSR Monitoring child workflow created by `afterTaskReply` is queryable.

The gap is not merely the `startChild` command itself. Before calling `startChild`, the UCSR Setup hook awaits project-stage validation, current FM team-member resolution, and first-monitoring timing. After Temporal accepts the child start, the Monitoring child awaits its timing activity and snapshot initialization before entering `runDefinitionDrivenWorkflow`, whose start activity creates the Cosmos workflow instance. Angular reads that Cosmos instance, not the Temporal child handle, so it can still observe no Monitoring workflow even after the child start command has been accepted.

Removing the frontend wait would require a wider Temporal contract change, such as a workflow-specific update that acknowledges only after the Monitoring child is started. That change needs replay/backward-compatibility review for deployed workflow histories. Bounded frontend polling is a safer future improvement over a fixed delay if stronger runtime resilience is required without changing the worker contract.

## Fix

After Setup completes for an `Administration / Active` project, `UseOfCountrySystemsService` now polls the Monitoring lifecycle immediately and every 500 milliseconds. It stops as soon as the Monitoring instance signal is populated, or after a five-second wall-clock timeout. `exhaustMap` prevents overlapping lifecycle requests, while the RxJS timeout also releases the completion pipeline when an in-flight request never completes.

Projects outside `Administration / Active` skip Monitoring polling. After polling succeeds or times out, Angular reloads the Setup lifecycle and authoritative country-system rows. A populated Monitoring instance updates `showMonitoringSection`, so Monitoring fields render without a page refresh.

## UI feedback during polling

The existing completion pipeline keeps `ApiService.saving` true until polling plus the final Setup/data refresh completes, so the Project Detail header continues to show its rotating icon and `Saving` label.

While Monitoring polling is active, UCSR reuses the application's existing `ApiService.showLoadingDialog('Loading Monitoring...')` spinner rather than defining feature-specific overlay markup or CSS. The dialog reference is closed in the polling observable's `finalize`, so it disappears both when the first Monitoring instance is found and when the five-second timeout releases a stalled request. It is never shown for Setup completion outside `Administration / Active`.

Polling stops immediately after the first lifecycle load that populates `monitoringLifecycle.instance()`. With the 500-millisecond interval, an instance available at approximately one second is detected on the poll at that time, after which no further polling requests are made.

## Verification

- Regression tests prove polling starts immediately, opens the shared loading dialog, stops early and closes it when the Monitoring instance appears, closes it after the five-second timeout even for a non-completing request, and skips both polling and dialog outside `Administration / Active`.
- Focused UCSR service tests: 27 passed.
- Focused UCSR component tests: 55 passed.
- Angular production build passed; only existing bundle-budget and CommonJS warnings remain.
- The initial local `dev` commit was moved onto `fix/ucsr-monitoring-after-setup`, rebased onto current `origin/dev`, and pushed as `0742b253b` (`fix(ucsr): show monitoring after setup completion`). Active mergeable [m6 PR 101864](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/101864) targets `dev` and links work item `1490449`.

## Related

- [[M6 UCSR Monitoring Confirm Editability]]
- [[M6 UCSR Agency Selection and Reopen Plan]]
- [[M6 Country and Reporting Flows]]
