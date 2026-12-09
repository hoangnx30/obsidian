---
name: m6-cost-estimates-activation
description: Worker cannot call m6-functions; activation needs metadata, cache and worker/API readiness.
type: feedback
modified: 2026-11-26T02:23:00Z
---

The operator explicitly forbids Temporal worker → m6-functions calls. The earlier Cost Estimates internal HTTP context/ensure/sync endpoint and shared credential design was invalid. **Why:** this network direction is not allowed in M6. **How to apply:** Functions may call Temporal; worker activities read live Cosmos through their own services, reuse permitted M3/reference helpers, and start or synchronize workflows through Temporal. Never replace live actor/applicability/closure checks with an API/browser snapshot. Remove the obsolete internal route and credential rather than leaving a fallback. The same correction requests removing every feature-introduced README change from all four dev PRs.

Activation still requires reference definition/document metadata, explicit cache warm or invalidation and matching API/Temporal worker readiness. Existing frontend FM environment gates stay unchanged. A healthy empty metadata hash does not discover new records automatically. Follow reference → worker → Functions → frontend readiness. Local proof does not replace live SSO, SharePoint or deployed-history replay. Production backfill requires separate approval. See [[M6 Cost Estimates Requirements Review 1560863]] and [[m6-cost-estimates-requirements-precedence]].
