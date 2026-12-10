---
name: m6-shared-ref-doc-guard-scope
description: Shared documents must not inherit APFS/AEFS storage prerequisites
type: project
modified: 2026-12-10
---

`core/ref-doc` stores shared evidence for FMC, FC, FMAP, FSMA and other features, not only APFS/AEFS. The monitoring guard scope is the union of persisted and resulting `apfsMonitoringId`/`aefsMonitoringId`, never a feature-type exemption list. **Why:** unconditional storage validation blocked unlinked document create/upsert/patch/delete with the monitoring-specific 409; exempting just fc/fmc misses other features and can bypass old links. **How to apply:** keep capability/source/guard validation for any old or new link, retain ETag-conditional transactions for all writes, and use account-default consistency for the initial classification query. Preserve reserved guard IDs and the independent Cost Estimates authorized-command restriction. Native/deployed guarantees require separate runtime proof.

[DEV PR114994](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/114994), source `cb29674`, is Completed and merged into dev as `0ac96e19`. DEV verification passed186 focused/4189 full tests with18 existing skips, independent review and HTTP/SDK smoke.

[PRD PR115025](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/115025) backports only the source commits onto prd `e864e010`, as regression `5ad7a102` and head `1141b6df`. Branch `fix/ref-doc-monitoring-guard-scope-prd` is isolated at `/tmp/m6-functions-ref-doc-guard-prd`. Readback confirms Active/non-draft/prd, exact three-file scope and successful merge computation; auto-complete off.

Production common-api-ts0.0.21/Cosmos4.5.1 were installed from the production lock. Focused170, lint/syntax, independent review and parent-rerun actual production HTTP/SDK smoke pass. Full3573pass/21existing skips/one Redis fake-timer timeout; untouched prd reproduces the same timeout. Native emulator is Strong; Eventual rejection and forced-Session negative control are substituted. No PRD merge, deployment, live SSO/provider or CI-green claim.

Related [[M6 Shared Ref Doc Guard Scope]], [[m6-monitoring-cosmos-write-fences]], [[m6-future-monitoring-ref-doc-guard]].
