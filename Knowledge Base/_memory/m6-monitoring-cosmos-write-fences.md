---
name: m6-monitoring-cosmos-write-fences
description: Fresh scoped ref-doc guards supersede abandoned global fence restoration
type: project
modified: 2026-11-25T00:41:24Z
---

## Current scope — 25-Nov-2026

The user selected fresh dev implementation with concurrent-upload protection after abandoning the
prior full restoration. Only the focused same-partition ref-doc guard protocol is current.
Incoming links require an authoritative source in the exact project. Guard ETag revisions and the
reference mutate in one transaction. Deletion acknowledges a partition Session horizon before
querying any exact refs. Confirmed cancellation can reopen its guard; deleted guards stay permanent.
**Why:** a read-before-delete check cannot protect a concurrent reference insert.
**How to apply:** preserve this boundary in shared, bulk, import and maintenance persistence; never
restore the former global source/task/notification framework based on the historical notes below.

The audit ETag CAS `cleanupStarted` must precede the first irreversible effect, including Temporal
termination. Eligibility can cancel before that boundary, not afterward. Native proof exercised
delayed uploads, lost acknowledgements and overlapping cancellations. SDK Item.read can resolve404
without a resource; accept only that confirmed absence. Production account metadata remains fail-closed.
The SDK localhost metadata omission and authenticated raw transport observation below remain valid.
Related: [[m6-future-monitoring-ref-doc-guard]], [[M6 APFS AEFS Audited Core Deletion Feasibility]].

## Historical full framework — not the current implementation

**Latest scope override — 24-Nov-2026:** the user explicitly selected the original full implementation before simple. Original Functions8716a92d/worker648871b3 deltas are restored in PRs112787/112785 as`a9dc5254`/`2489babd`; frontend112786 already matched original. Full fences/reservations/manifests/visibility/recovery and maintenance guards are current, not excluded historical experiments. Advanced-dev fixes preserved, README unchanged, no force-push/merge/deployment/live cleanup. Actual restored native smoke passed40 checks, including permanent creation fence, rejected deleted-ID recreation and rejected deleted-source reference admission. Earlier simple race tradeoff is historical. Real Azure identity/topology/deployed histories still require rollout validation. See [[m6-future-monitoring-ref-doc-guard]] for current receipt.

The local Cosmos vnext emulator ignored transactional-batch PATCH `ifMatch`; the proven server-side fence is `resourceBody.condition: FROM c WHERE c._etag = '<escaped raw SDK ETag>'`, using single-quoted SQL. A stale native probe returned 412/424 without inserting its child. **Why:** accepting a batch option is not proof that its precondition is enforced. **How to apply:** keep the body predicate, freeze source claim ETags before publishing admission, and verify delayed sends against the actual SDK/runtime rather than mock echoes. Do not reopen permanent source-ID fences or age-steal unresolved write ownership.

Native metadata inspection for this workspace found workflow/notification partitioned by `/id`, not its recipient `/to`; source and related core containers used `/projectNumber`. **Why:** business ownership fields are not reliable partition metadata. **How to apply:** resolve conditional target/audit partitions from the actual SDK container definition; preserve missing Cosmos None (`{}`) separately from null/false/0 and never substitute `record.id` for a missing configured field. These observations are local, not certification of Azure deployment configuration. Related: [[m6-future-monitoring-ref-doc-guard]], [[M6 APFS AEFS Audited Core Deletion Feasibility]].

Source leases do not by themselves make another client's cross-container Session query current. Ticket1535924 obtains successful harmless control CREATE/conditional PATCH acknowledgements in every physical range, then uses explicit Session queries on that SDK client. READ probes only discover routing; never claim primary/latest visibility from a failed read-only batch. Every invocation needs fresh acknowledgements; concurrent callers may reuse discovered addresses but not a completed horizon. **Why:** Required/ref-doc/child absence drives destructive choices. **How to apply:** require actual single-writer Session-or-stronger account metadata, keep writers fenced, bound topology/probe capacity and fail closed. Existing Azure account policy is unchanged; DEV/TST/REG/FIX management metadata showed Session/one East Asia writer.

The SDK omits localhost region arrays from normalized account metadata. Use its public authenticated `httpClient` transport to observe the real root response; never fabricate Session or bypass auth. Shared local vnext8081/8083 report Eventual. A disposable classic HTTPS18081 account reported Session and passed actual control-write/native lifecycle proof. Its public CA must be trusted using `NODE_EXTRA_CA_CERTS`, and native SDK clients must pin public `connectionPolicy.enableEndpointDiscovery:false` so advertised8081 endpoints cannot reach shared services. Local proof is not Azure replication/deployed-history certification. Related: [[m6-future-monitoring-ref-doc-guard]], [[M6 APFS AEFS Audited Core Deletion Feasibility]].
