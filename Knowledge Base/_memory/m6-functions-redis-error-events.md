---
name: m6-functions-redis-error-events
description: Redis error events kill Node; distinguish HTTP scale outages by UTC
type: project
modified: 2026-11-27T09:01:58Z
---

At production snapshot `bf37e5f0`, M6 Functions Redis factories could create clients without an `error` listener. Actual-source/real-SDK replay on2026-11-27 proves the unhandled event terminates Node with exit1 despite caller promise catches. Production later advances to `cf00d23c` through PR113388: the in-repo factory now attaches a listener, and a fresh isolated replay stays alive/exits0. Shared API dependency advances from0.0.20to0.0.21; its new implementation was not replayed. **Why:** EventEmitter errors and promise rejections differ. **How to apply:** check the deployed revision before reusing the earlier fatal-Redis diagnosis, cover every shared factory and retain legitimate command errors/Cosmos fallback; never use global uncaughtException suppression.

Do not attribute every HTTP outage to that defect. On2026-11-27 Redis-fatal logs end02:08UTC, while afternoon HTTP serving gaps occur07:03–07:36,07:44–08:07 and08:24–08:55UTC. Those have graceful HTTP-host DrainMode/stop sequences, platform5xx and continuing timers, with temporary recovery following deployment. Temporal encrypted-result warnings are caught/Cosmos fallback and may appear as earlier console context inside a Redis worker-exit exception. Match UTC, instance and exit mechanism before claiming causality. See [[M6 PRD HTTP Function Outage 2026-11-27]] and [[M6 PRD HTTP Function Outage 2026-11-24]].

Later check at12:47UTC finds HTTP still absent since11:12:45 despite same-source redeploy457576 succeeding at12:20. Earlier temporary redeployment recovery is not a reliable mitigation or proof of a healthy HTTP group. Match deployment success with fresh completed HTTP invocations and authenticated serving evidence; timer/ARM green alone is insufficient.

Deeper signed probe on the same day reproduces failure after13:08UTC natural HTTP drain even though current Redis factory fix is present. Valid production bearer plus scoped outbound key targets an invalid-API branch that returns400 before all downstream dependencies; actual request stalls beyond60seconds after TLS, with parallel authenticated ARM runtime status408. HTTP startup/import had succeeded, no replacement HTTP-start trace appears, and timers continue. Distinguish pre-handler Functions activation/transport/EasyAuth/config state from business code. NoScriptHost warnings were correlated to timer startup, not HTTP; do not use them as the root cause. Exact Azure drain/reallocation reason and VNet inspection remain platform-owner/RBAC evidence gaps.
