---
name: m6-shared-ref-doc-guard-scope
description: Shared documents must not inherit APFS/AEFS storage prerequisites
type: project
modified: 2026-12-09
---

`core/ref-doc` stores shared evidence for FMC, FC, FMAP, FSMA and other features, not only APFS/AEFS. The monitoring guard scope is the union of persisted and resulting `apfsMonitoringId`/`aefsMonitoringId`, never a feature-type exemption list. **Why:** unconditional storage validation blocked unlinked document create/upsert/patch/delete with the monitoring-specific 409; exempting just fc/fmc misses other features and can bypass old links. **How to apply:** keep capability/source/guard validation for any old or new link, retain ETag-conditional transactions for all writes, and use account-default consistency for the initial classification query. Preserve reserved guard IDs and the independent Cost Estimates authorized-command restriction. Native/deployed guarantees require separate runtime proof.

Published [Functions DEV PR114994](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/114994), head `cb29674`, on `fix/ref-doc-monitoring-guard-scope` from isolated `/tmp/m6-functions-ref-doc-guard`. Regression commit `e24d2d0` precedes the production correction. Fresh ADO readback confirms Active/non-draft/dev and exactly three files. Failing-before3/46, focused186 and full4189 passes with18 existing skips, scoped lint/syntax, independent invariant review and parent-rerun HTTP/SDK smoke passed. Matching m6-reference dev fixtures are required for full-suite runs; do not use an outdated primary checkout. Native emulator reported Strong; unsupported-account behavior and forced-Session negative control used an Eventual substitute. No merge, deployment, live SSO/provider or CI-green claim.

Related [[M6 Shared Ref Doc Guard Scope]], [[m6-monitoring-cosmos-write-fences]], [[m6-future-monitoring-ref-doc-guard]].
