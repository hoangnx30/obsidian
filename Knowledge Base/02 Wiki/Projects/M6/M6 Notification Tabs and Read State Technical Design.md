# M6 Notification Tabs and Read State Technical Design

Status (2026-11-25): User-selected configured-category priority is implemented. DEV/REG deployment completed through Functions455879 and worker455881; production PRs remain publication-only. Valid configured FYA/FYI wins, otherwise use the final title prefix, otherwise All-only. Optional metadata remains effective for manual classification and future rules. Implementation runtime/regression proof and source reviews pass; deployment CI limitations and exact receipts are recorded in [[M6 Notification Tabs and Read State Ticket 1558449]]. No production deployment or automatic legacy migration. Related history: [[M6 Inactive Task Notifications Ticket 1526724]].

## Goal and exclusions

Implement All/FYA/FYI tabs, Unread filtering, retained history, interaction-based read status, category-scoped mark-all and unread bell. New producers prefer valid configured category, then derive optional category from the final title prefix. Existing data remains with the separate guarded title-prefix backfill utility; no automatic live migration. Do not restore terminal expiry, occurrence bookkeeping, an Inactive/Read tab or task-stage changes.

## Source grounding

Fresh Azure DevOps MCP dev-branch reads2026-11-23, distinct from the older pinned commits recorded in the parent page:

- Frontend `src/app/core/models/notification.ts`: seen/type/title; no category field. `src/app/layout/notification/services/notification.service.ts`: canonical signal, global unread count, read persistence bypasses for type task, start-task/click handling, task response and SignalR mutations.
- Functions `src/functions/notification/getUserNotifications.js`: full recipient feed from workflow/notification, excludes deleted, no pagination/category/read predicate. `updateNotification.js`: verifies notification ownership but accepts client partitionKey and arbitrary operations. `src/services/apfs/apfsNotificationService.js`: persists recipient-specific UUID notification documents with type task; reminder task metadata need not contain the underlying task ID.
- Worker `src/model/notification.ts`, `src/activities/notify.ts`, `src/services/workflow-service.ts`: explicit to/recipient normalization; existing FYI builder, targets.kind, generic header selection/customizations/template overrides, persistence before SignalR. Generic notification persistence currently uses upsert. Stable initial notification identities already exist in some flows; preserve them.

Additional retention paths found: NotificationService.subscribeSpec removes the notification after a successful task response, and notificationCallback removes an existing type-task row on Completed. Both conflict with retained history and must be separated from explicit user deletion. These are source observations, not reproduced runtime defects.

The generic worker MCP response elided its middle; the named complete artifact242 was searched/read for resolveNotify/defaultAppNotification/overrides rather than assuming the omitted code. Source snapshots/artifacts are investigation evidence, not committed application files. No exhaustive producer/caller inventory or fresh authenticated browser execution was performed for this design.

## Invariants and data contract

Keep the existing Cosmos workflow/notification container and one document per recipient. New-record category is optional, with recognized values 'FYA' or 'FYI'. If neither configuration nor title provides a recognized category, omit it rather than storing 'All'. Retain existing id, to, type, seen, createdDate, metadata and destinations.

- type remains task/alert for existing rendering/interaction distinctions; it is not the category.
- Use valid configured FYA/FYI before title wording, including conflicting or unprefixed titles. Missing/invalid category falls back to final title.trimStart().slice(0,3).toUpperCase(). Neither recognized source means All-only. Do not infer from actions or task status. Preserve category after reading/completion.
- seen is initialized false and is monotonic false→true for this feature. No mark-unread capability is introduced.
- read and task actions use different identities. Notification read writes target notification.id; task replies use an actual task reference, never a reminder notification UUID by assumption.
- workflow completion/cancellation and reading never delete/hide a record from the underlying retained feed.
- Preserve current task/stage/workflow context for navigation. No new task-link/occurrence schema is necessary.

All filtering/counting includes every eligible current-recipient non-deleted record, regardless of category or whether backfill has run. FYI/FYA remain exact category filters. GET retains its complete-feed array contract. Parse title prefixes only at new insertion/producer boundaries and in the explicitly authorized historical utility. Never reclassify old GET/live records on the frontend.

## Creation seam across all producers

Audit producers and their event/template configuration, not only workflow names. Map generic worker notifications, specialized activities, direct FYI/FYA batches, Functions workflow notifications, scheduled reminders, and non-project/country/delegation notifications through their existing creation seams.

1. Extend typed new-notification contracts and package-owned shared category constants; do not introduce a shared package or a second event framework.
2. Keep optional notify.app.category and app-template category fields and forward them into the shared new-record resolver. Valid metadata is authoritative now, not an inert placeholder. Otherwise use the final interpolated title prefix. Preserve deliberate FYI/kind title formatting; never rewrite titles merely to force classification.
3. Initialize new records with seen:false. Missing category is valid and falls back rather than throwing or defaulting to FYI. Invalid metadata is not persisted as a category. Do not reintroduce mandatory-template-category validation or generic action/category inference tables.
4. Preserve existing notification identities/deduplication. When a producer repeats an existing notification ID, creation must not reset seen or change its original category. Use notification-specific insert-once/conflict handling or the equivalent existing Cosmos primitive; do not blind-upsert a new-record seen:false over existing recipient state. This does not authorize a general deduplication rewrite.
5. Persist before publishing; publish the saved document shape, including category and seen. Keep persistence and I/O in existing activities/services, not deterministic Temporal workflow code.

Regression coverage must distinguish valid explicit category over a conflicting/no prefix, prefix fallback for missing/invalid metadata, and All-only when both are unknown. Exercise real producer forwarding, saved-result publication and historical same-ID preservation. A semantic inventory remains deferred; existing explicit metadata supports manual classification without guessing unknown business events.

## Read interface and backend implementation

Implemented read routes:

| Operation | Interface | Outcome |
| --- | --- | --- |
| Load | Existing GET /user/{id}/notifications | Preserve complete-feed array contract and recipient/deleted checks. No new task-terminal filtering. |
| Single read | Reuse PATCH /notification/{id} and its existing operations envelope; permit only /seen=true for this read operation | Server resolves the partition and generates the read patch, then acknowledges notification ID/read state. Inventory all callers before restricting the route; preserve its existing read wire shape so backend-first rollout does not break the deployed frontend. |
| Bulk read | POST /user/{id}/notifications/read with {category:'All'|'FYA'|'FYI',notificationIds:[...]} | Apply only to eligible authenticated-recipient IDs; All accepts any category, including uncategorized history, while FYA/FYI match exactly. Return readIds and failedIds. |

All is a filter option, never a persisted category. Both write routes share recipient/partition resolution, conditional scanned-ETag patching and per-ID results; neither invokes workflow task actions. Legacy read/migration patches preserve a valid createdDate or freeze the pre-patch effective _ts before it advances, without substituting current time.

- Resolve recipient from authentication and check any path recipient matches. Resolve storage partition information server-side, not from an arbitrary client value.
- Reject arbitrary field patches/category changes for the notification read operation. Preserve the current read request envelope instead of introducing a second {seen:true} body during a backend-first rollout; do not trust its supplied partitionKey. Use existing project validation/error conventions rather than inventing a new response framework.
- Single read already true is success. Repeating a bulk request is also safe; setting seen=true needs no new idempotency-key subsystem.
- Notification.id is opaque. Encode the complete ID once with encodeURIComponent when serializing single-notification PATCH/DELETE URL segments: literal %3A must travel as %253A. Never predecode/change stored IDs or encode bulk notificationIds JSON. Native Functions decoding must recover exact identity. This invariant fixes the APFS read404 in [DEV PR112851](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112851); Network/latest-dev investigation and actual Angular-to-Functions-host replay prove it without database access. Existing UUID wire forms and recipient/auth checks remain unchanged.
- Bulk snapshots the selected-category unread IDs from the complete service feed at click time, not just rendered/viewport rows. The server rechecks membership/ownership. Notifications arriving afterward are not silently marked read.
- Cosmos mutations across different notification partitions are not an all-or-nothing transaction. Acknowledge success per record; keep failed records unread in the UI and report partial failure. Do not revert successful writes or claim all succeeded. A user retry may submit remaining failures.
- Never accept another recipient's notification merely because an ID appears in the request. Per-ID responses must not expose another recipient's record details.

Existing GET currently returns the full feed, making the client snapshot complete under its present contract. Pagination is not silently introduced here. Retained-history payload growth is a known operational risk, not a measured current bottleneck. If pagination becomes necessary, move complete-scope counts and mark-all snapshot selection server-side as part of that explicit contract change; never reinterpret mark-all as current page only.

## Frontend state and interactions

Reuse existing NotificationService as the server-backed state/read module. It owns canonical records, transport normalization, read operations and reconciliation. UI tab/toggle state remains in the notification panel/host. The selected category must reach the existing NOTIFICATION_META bell bridge; do not leave the old unconditional global unread broadcaster in charge.

Derived state:

- categoryItems = canonical eligible records matching selected category.
- visibleItems = Unread On ? unseen categoryItems : categoryItems.
- bell = unseen count within categoryItems, independent of Unread toggle.

Default proposed UI state: All selected, Unread Off. Preserve selection while the panel is closed within the page session, so the bell still reflects that category. Reload defaults to All; no new cross-session preference storage is proposed. Read acknowledgements do not reorder notifications by Cosmos _ts; use the existing stable createdDate-based ordering.

Interaction contract:

- No-button card click: initiate markRead(notification.id), then existing navigation.
- Button click: initiate markRead(notification.id) at interaction time, then existing dialog/action. Background clicks on button cards do not mark read.
- Read persistence does not wait for workflow success and is not undone by dialog cancellation or workflow errors.
- Do not block the workflow/navigation solely because the read save failed. Keep the item unread/report the read failure rather than pretending the save succeeded. Update seen in canonical state only after persistence acknowledgement; no optimistic rollback machinery is needed.
- Split the shared successful-response handler: a task response keeps the notification and refreshes task context; only an explicit delete operation removes a record. Remove live Completed-based deletion for retained notifications. Existing backend task authorization/status checks remain authoritative for historical action links; a retained FYA is not proof that its task is still actionable.
- Bulk read calls the read module directly, never loops see/respond or opens dialogs.

Reconciliation:

- Merge successful read acknowledgements, GET results and SignalR records by notification ID within the current recipient. Preserve confirmed seen:true against a stale false/missing seen, including producer replays. Do not default an omitted field to false before merging an update.
- Apply the same recipient/non-deleted eligibility to initial feed and live events, including country and uncategorized notifications. Category filtering follows canonical ingestion; only named FYA/FYI tabs require matching categories.
- Protect user changes and overlapping requests with existing RxJS request-lifecycle patterns: stale results from a previous recipient must not populate the current recipient's store. Clear recipient-scoped state on recipient change; do not merge users together.
- Request failures are failures, not authoritative empty feeds. UI cannot claim a bulk success before the server per-ID result.
- No new cross-tab synchronization feature or event bus is required by this design; persisted reload state and existing live events must be correct. Do not claim cross-session immediate read propagation without implementing/proving it.

## Implementation order and source control

Start fresh from current dev in each independent repo, not the withdrawn lifecycle branch. Use one consistent feature-branch name across the three repos, keep follow-up fixes on those branches, and link each PR to both1526724 and1558449. This is a proposed workflow; no branches/PRs have been created for the new design.

1. Agree the field/read contract and inventory all producers/callers. Add focused behavioral checks for invariants and the discovered retention paths.
2. Functions: add narrow/shared read behavior and bulk route; maintain existing feed contract during rollout.
3. Worker and Functions producers: emit and persist explicit category/seen for new records, including retry-safe creation. Carry matching fields in live payloads.
4. Frontend: activate categorized new-data view, read operations, derived counts and retained history after backend/producers are deployed.
5. Exercise actual DEV workflows and browser interactions, then use normal reviewed PR/deployment flow. Do not merge/deploy merely because the design was requested.

Backend/read support and both producer deployments precede UI activation. Records created by old producer code during the rollout do not gain a guessed category; no backfill is implied. The new-data contract begins for each producer when its updated code is active, and full workflow coverage is established only after both producer repos have been deployed.

## Verification criteria (original design; execution results below)

- New notification category is correct for generic and exceptional producers and remains unchanged after completion/cancellation/read.
- APFS type-task reminders persist/read using their notification UUID, not a workflow-task assumption.
- Task response and Completed live update do not remove retained records; explicit user deletion remains separate.
- Read on card/action click persists despite later dialog cancellation/task failure; failed read saves do not claim success.
- Read→reload, stale GET, duplicate/missing-seen SignalR and same-ID producer retry preserve confirmed read state.
- All/FYA/FYI × Unread On/Off gives the correct rows and selected-category unread bell, including zero FYA with unread FYI.
- Bulk affects only the click-time selected category/current recipient; does not invoke task actions; partial failures and new arrivals remain truthful.
- A malicious cross-recipient ID or arbitrary patch cannot mutate another user's notification or category.
- Recipient switch discards prior-recipient results. Historical uncategorized records are not migrated or silently classified.
- Existing focused backend/worker logic suites, frontend logic checks and actual authenticated browser/workflow smoke are required during implementation. No new UI-only unit tests just for template wiring.

The initial design review made no source changes. Execution subsequently authorized by the user is recorded below.

## Implemented refinements and evidence

- Original implementation used feat/1558449-notification-read-state in4isolated dev-based worktrees and19 app.category values in6definitions. Prefix-only cleanup removed those fields; the user's subsequent explicit choice restores them as effective optional configuration.
- Functions and worker share configured-category-first semantics with title fallback. Reference category values are preserved, including current DEV pre-closing FYI corrections. Titles, transitions and recipients remain unchanged.
- Updated2026-11-24: one browser POST submits the complete click-time snapshot. The100-ID value is now an internal lookup size, not an HTTP input cap; server batches recipient-scoped queries and keeps at most10conditional patches active. Per-ID results retain successful batches even if another lookup/write fails. Transport errors are no longer converted into empty per-batch successes. Deploy Functions before the frontend. This supersedes the original frontend-chunked100-ID interface.
- Notification-specific insert-only creation returns saved records on same-ID conflicts. Producer retry cannot reset recipient read state or original category/content; saved data is published. FYI/FYA batch insertion is bounded too.
- Existing task-response and Completed-live removal paths were corrected. Action cards read on button click, not background; no-button cards support keyboard navigation. Category selection shared with the bell persists while the panel closes; reload defaults All.
- Full verification: frontend3,065pass/17existing skips and production build; Functions3,626pass/18existing skips; worker1,241pass/12existing skips and build. Scoped lint/format no errors; warning categories and runtime limits are in the parent page.
- Real-source local browser/HTTP smoke, create→read→same-ID-retry proof and a killed category-isolation mutation supplement tests. No authenticated live Azure/Temporal workflow or production-data claim. Isolated browser font requests were aborted, not application exceptions.

Evidence and delivery/commit history are maintained on [[M6 Notification Tabs and Read State Ticket 1558449]]. Original rollout included compatible producers and reference configuration. The legacy follow-up affects only m6/Functions/e2e: deploy backend All-read compatibility before frontend activation, then run explicit migration separately if needed; All visibility does not depend on backfill.

## Implemented legacy utility delta

POST /api/utils/notification-category-backfill uses the existing internal-user authorization and accepts dryRun(default true), pageSize(default100/max500), optional recipientId and continuationToken. Each call consumes one stable non-deleted SDK page; bounded10-way conditional PATCH preserves authored category, read state, identity, destinations and metadata. Prefix-only trimStart/uppercase classification maps FYI/FYA; no marker leaves category untouched and All-only. Timestamp-only enrichment freezes the prior effective sort time where required; no guessed dates or full-document upserts.

The e2e Utils tool supports explicit preview/Execute, automatic bounded continuation, Stop/Resume, original-cursor failed-page retry, scope reset and retry-inclusive reports. Execute never reuses a preview cursor. No live migration is automatic or executed by implementation. Frontend3,072pass, Functions3,689pass, e2e43pass plus focused/runtime/review proof and coverage-baseline limitations are recorded in the parent page. No README edits.

## One-request mark-all follow-up — 2026-11-24

User reports multiple API calls and the partial-read error. Local regressions reproduce frontend fan-out and the same toast on a failed transport; a direct205-ID request is rejected by the old server cap. The original live storage/record failure is not independently identified from this reproduction.

Keep the existing POST route and {category,notificationIds} / {readIds,failedIds} wire shape. Submit one click-time unread snapshot, retaining duplicate-click, recipient-version, category, arrivals and acknowledgement guards. Remove the frontend batching constant and RxJS fan-out. Server accepts the full valid snapshot, deduplicates IDs, resolves partition metadata once, then performs bounded100-ID lookups/10-way writes. A failed lookup affects its batch, not previously saved records or later batches. No task actions, record deletions, category inference, timestamp reset or new retry subsystem.

Actual NotificationComponent/NotificationService/ApiService transport methods → real HTTP → Functions handlers and existing Cosmos helpers ran against an owned in-memory Cosmos-shaped container. A205-item FYA snapshot makes one POST,205writes, lookup sizes100/100/5 and peak10writes; a same-category arrival during the held request, FYI and uncategorized records remain unread and survive reload. A207-item All request with one injected write failure makes one POST,206acknowledged reads and one unread/error; a503 makes one POST, no writes,207unread and a handled error. Final healthy run has no browser/console errors. This is not deployed Azure/identity/storage verification.

Frontend16focused and3,068full tests pass (17existing skips), production build/scoped lint/format pass. Functions33focused and3,689full tests pass (18existing skips), scoped lint/format pass. Existing frontend budget/CommonJS and test deprecation warnings remain. No README or worker/reference changes; same original release branches are retained.

Published [Functions DEV112597](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112597)/source56b1456a3bab234c0ea4401c6723d8816b11c885 and [frontend DEV112598](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112598)/source6b62ce07f479ee319550066c0f16b6db70282fd6. Azure confirms2/3files, exact sources, successful merge previews and no auto-complete. Normal hooks pass; owned scaffolds/build/runtime cleaned. Retain original branches; backend-first deployment, frontend-first rollback. No README, merge or deployment.


## Production compatibility boundaries — 2026-11-25

Use m6/m6-functions/m6-reference prd and worker main as production bases. Keep production-only navigation, regional-focal notifications, audit timestamps and utility controls. Do not import DEV-only pre-closing/final-declaration workflows merely to make a notification patch apply. Retain fourteen configured FYA values across five existing production definitions; they provide explicit classification without changing workflow behavior.

The production Functions patchRecords dependency must enforce ifMatch. Send the scanned ETag through the SDK accessCondition and a server-side predicate; retain existing unconditional request behavior. Consumers still reject missing/wildcard ETags, derive partitions server-side and never trust arbitrary read mutations. Actual installed-SDK tests assert stale412 plus preserved state and successful matching/unconditional writes in both LOCAL modes, without a real database.

Coordinate compatible backend/worker deployment before frontend activation. Definition category values become effective through the normal reviewed reference import, not a Git edit alone; absent metadata still works through prefix fallback. Legacy backfill stays an explicit guarded dry-run-first operation. Local source/runtime proof is not cloud authentication, native Cosmos paging, CI coverage or deployed-history certification. Exact evidence and limitations remain in [[M6 Notification Tabs and Read State Ticket 1558449]].

