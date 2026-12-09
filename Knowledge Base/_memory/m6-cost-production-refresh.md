---
name: m6-cost-production-refresh
description: Existing Cost production PRs, canonical bootstrap and receipt cleanup guards.
type: project
modified: 2026-12-08T11:52:07Z
---

Cost production refresh uses existing frontend113624/API113623/reference113622 to prd and worker113629 to main, retaining release histories and excluding generic reassessment/editor/config changes. **Why:** production lacks the generic FM Activity Setup module and has shared MAIN notification ownership in metadata. **How to apply:** preserve the canonical Cost API eligibility bootstrap and adapt Cost-only ownership to MAIN instead of importing whole DEV infrastructure.

Worker terminal receipt PATCH must carry a body condition comparing the pending status and scanned ETag, then reread on412. If-Match request options alone are not the supported Cosmos PATCH guard. A renamed managed file is ineligible for physical cleanup; preserve its bytes and complete the metadata intent without URL-target adoption. Native local Temporal/replay and installed Cosmos SDK wire proof are recorded in [[M6 Cost Estimates Production Refresh 20261208]], not evidence of tenant-provider or legacy production-history acceptance.

Removing a house text field's placeholder can remove both its derived tooltip and its fallback accessible name. Bind the existing visible label to the native input's aria-label, with null for empty labels; do not add a wrapper API just for Cost. Related [[m6-worker-production-target]] and [[ticket-writes-require-explicit-permission]].

Published2026-12-08 source heads are FE16372c515, APIfc56ed68, reference8dc80e6 and workerf4457c8. Remote exact60/59/19/47-file scopes, original1560863/1563393 links and seven attachment bytes are verified. All four PRs remain Active/non-draft with successful merge computation and auto-complete off. No merge/deploy; activation1565623, inherited audit gap1565624, API Redis baseline1565625 and tenant/legacy-history acceptance remain open.
