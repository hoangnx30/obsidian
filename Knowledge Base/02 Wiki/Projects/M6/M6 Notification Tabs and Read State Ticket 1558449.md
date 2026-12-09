# M6 Notification Tabs and Read State Ticket 1558449

Status (2026-11-25): Four production PRs are published from clean production-based release/1558449-notifications-production branches. Exact scopes and successful Azure merge previews are verified in the production table below. Original feature branches remain intact. Backend/worker and definition import precede frontend activation; no automatic legacy backfill. No merge or deployment. Production-source tests, actual Angular/Functions-host replay and native SDK conditional-write proof pass; the backend coverage command fails global thresholds and its untouched production baseline is checked separately. Related: [[M6 Inactive Task Notifications Ticket 1526724]], [[M6 Notification Tabs and Read State Technical Design]], [[M6 Figma Design Inventory]], [[M6 Project Workflows]].

## Sources and scope

- [Task1558449](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1558449), initially rev1. BA Gladys [20333699](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/workItems/1558449/comments/20333699) answers all six clarification points; final20333941v2 resolves Read-tab wording. Four comments read2026-11-23. Latest description remains the tabs/toggle mock-up.
- [Incident1526724](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1526724), rev37, all9comments read. Nov19 comment20319406 proposes retaining terminal-result notifications until click, then hide or move to Inactive; Gladys agrees in20319681 and links the new mock-up/task in20320663. This supersedes the earlier immediate terminal-hide direction.
- [Figma exact node34168:554767](https://www.figma.com/design/uWdDPjSseMiSylRXae2jY8/M6---Financial-Management?node-id=34168-554767&m=dev), page34168:554649, read through authenticated Figma MCP design-context/screenshot/metadata. Initial static URL403 was not used as design evidence. User explicitly requested MCP rather than web/browser.
- Initial review excluded historical data/backfill and authorized no source or remote writes. The later approved legacy extension and explicit DEV PR request supersede that initial scope; see the dated implementation/publication sections below.

## What the Figma MCP actually specifies

- One frame512x453; All/FYA/FYI tabs, All selected.
- Toggle labelled Unread, visually gray/off with left thumb and x icon. Static appearance does not establish product default or off-state filtering semantics.
- Mark all as read action; it is visible in both Figma and the ticket screenshot, despite not being separately described in the task text.
- Three generic rows with avatar/title/description/date/time. No row action buttons, tab counts or bell badge appear in this exact frame.
- Notifications v2 component documentation: without buttons, clicking any part opens the designated destination; with buttons, only a button click triggers an action, not background/text/avatar.
- Page metadata contains no sibling state frames; comments empty. No executable prototype/read-transition destination was established. Generated row component supports unread styling, but does not specify read timing or retention.

MCP evidence: /tmp/m6-notifications-figma-20261120/frame-34168-554767.png and matching context/metadata JSON. Ticket crops retained under output/notification-tabs-1558449.png and output/notification-toggle-1558449.png.

## Initial business questions — 2026-11-20, superseded by BA response below

1. **Retention and read trigger.** After task Completed/Cancelled, retain the result notification? On opening it, mark read and retain, hide, or move to an Inactive collection? The agreed comment leaves hide/inactive alternatives, while the new read-filter UI suggests history retention but does not prove it. Proposed: retain after completion and after reading; read is separate from task action completion. For a card with buttons, agree whether a button click marks read even if its dialog/action is later cancelled. Mark-all-read must not start/approve/complete tasks.
2. **Unread toggle semantics/default.** Off means all read+unread, or read-only? Proposed: off=all, on=unread-only, initially off. This is a proposal, not a confirmed design default.
3. **Mark all as read scope.** All recipient notifications globally or only the selected All/FYA/FYI category? Does not mean all recipients. Proposed scope for review: selected category (All=global, FYA/FYI=that category). Define it explicitly before bulk mutation.
4. **FYA meaning/classification.** Stable authored purpose at emission, or dynamically current actionable work? For a task completed before the notification is read, does its original FYA remain FYA or become FYI? Proposed: stable category, independent of seen/task status; explicitly classify newly generated unlabelled notification types. Do not infer from the presence of actions or from task completion.

## Current dev evidence and bounded implementation concerns

Remote dev sources inspected, not the stale local original-feature checkouts:

| Repo | Inspected dev commit |
| --- | --- |
| m6 | 6c48c3ef2e1e2687871059097ff5a44cb2760ecf |
| m6-functions | 9835e57693c2771b79f2ea022eaba7fcac2bf200 |
| sovops-m6-default | 12316d80bc8af594b62a76df49009e5f7e3ef79b |

- Frontend Notification model has seen, type and title but no declared shared FYA/FYI category. type task/alert is a storage/rendering distinction, not purpose. Worker generic app notifications use alert for both FYA/FYI; persistFyiNotifications accepts input kind but embeds it in title without storing kind. Current APFS templates can emit new unprefixed titles such as Requested Documents Submitted. New-data-only scope does not eliminate this producer classification issue.
- Frontend NotificationService.see/openAfterNotificationSeen/openAfterApfsNotificationSeen bypass seen persistence for type task. Backend APFS reminder service persists recipient-specific type-task records in workflow/notification with fresh notification UUIDs, so this is not solely a legacy task projection issue. New read filtering must cover these notifications too and must not treat their UUID as workflow task ID.
- Non-task read-patch failure still sets seen locally and navigates. A derived Unread view can lose the row until reload, when it returns unread. Source-grounded risk; no runtime reproduction was claimed in this review.
- SignalR callback replaces a row after deserializing default seen=false when incoming seen is absent. It can reverse a recipient's local read state; country messages are ignored live while GET has no category/subject exclusion. Read/filter correctness needs consistent persistence/reload/live handling.
- Bell count source previously counted all loaded unseen rows. The initial global-count recommendation is superseded by BA2026-11-23: count all unread in the selected category (All/FYA/FYI), independent of whether the Unread-only toggle is on. Do not count the whole visible list when it includes read records.
- GET already retains recipient notification documents and seen state. BA confirms retained read history and stable categories; no terminal-status expiry or occurrence rewrite is justified by these requirements. Business approval is not an instruction to start implementation.

Key paths: m6/src/app/layout/notification/services/notification.service.ts; m6/src/app/core/models/notification.ts; m6-functions/src/functions/notification/getUserNotifications.js and updateNotification.js; m6-functions/src/services/apfs/apfsNotificationService.js; worker src/services/workflow-service.ts, src/activities/notify.ts, src/templates/app/notification.apfs.json and notification.fc.json.

## BA response review — 2026-11-23

Read both current work-item fields and complete comments. Incident1526724 remains rev37/nine comments with no newer reply;1558449 is rev4/two comments and carries Gladys response20333699v1 at03:09:44UTC.

| Clarification | BA-confirmed behavior |
| --- | --- |
| Completion/read visibility | Retain notifications after task completion and after reading; do not automatically hide/delete. Final reply20333941v2 explicitly confirms no separate Read tab. |
| Read trigger | Opening a notification or clicking its action button counts as read independently of workflow success or later dialog cancellation. Existing button-only versus whole-card navigation rules remain. |
| Unread toggle | Off shows read+unread; On shows unread only; default Off; combine with category. |
| Mark all as read | Selected category, current recipient only; no Start/Approve/Complete or other workflow actions. |
| FYA/FYI | Preserve category assigned at creation through unread/read and task-status changes. |
| Bell | BA rejects the global recommendation: All counts all unread; FYA counts unread FYA; FYI counts unread FYI. |

### Final Read-tab clarification resolved

Gladys [comment20333941v2](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/workItems/1558449/comments/20333941), modified2026-11-23T03:21:44.560Z, explicitly answers Yes to all four interpretation statements:

- Reading changes read status without changing FYA/FYI category.
- Unread On hides read items from the filtered view, not storage.
- Unread Off retains/shows read items in their original category.
- No separate Read tab; the Unread toggle suffices.

The ambiguity is closed. Do not add Read/Inactive tabs, automatically delete/hide read records from the underlying feed, or reinterpret Off as read-only. All four current comments were read; no new Figma read was needed to resolve the explicit BA answer.

### Implementation safeguards already identified

These do not need to reopen the BA decisions:

- Ensure every newly generated notification has an explicit, consistent FYA/FYI purpose; type task/alert and task completion are not substitutes. Cover currently unprefixed producer messages.
- Persist recipient read state for all notification types, including task-shaped reminders; handle failed read saves and late SignalR/GET updates without resurrecting unread state. Keep read state separate from task actions.
- Bulk reads must stay within the selected category/current recipient. Derive badge from category-matching unread records, not visible-list length. A selected FYA count may legitimately be zero while unread FYI exists; that is the approved category-scoped behavior, not a bug.

For the bell when the panel is closed, conservative implementation default is All before a category is selected and the current selected category afterward. This is an implementation default, not an additional confirmed BA statement; no persistence-across-sessions requirement has been approved.

Scope remains user-directed new notifications only, no historical-data migration/reclassification. All raised BA requirement questions are now answered; implementation safeguards above remain engineering responsibilities, not open product blockers. No code, tests, builds, ticket/design writes or deployment in this review.

## Proposed technical design — 2026-11-23

User requested implementation approach, not execution. See [[M6 Notification Tabs and Read State Technical Design]] for data/read contracts, producer inventory, monotonic recipient read state, existing task-response/Completed removal paths, retry-safe creation, bulk partial outcomes, frontend derived state and backend/producers-before-UI rollout. Fresh dev-branch MCP reads ground this design; no source changes, tests, branches/PRs or deployments.

## Implementation and verification — 2026-11-23

User approved implementation after the design. Existing dirty/behind root checkouts were preserved; fresh dev-based feature worktrees are `.worktrees/m6-notification-read-state`, `functions-notification-read-state`, `worker-notification-read-state` and `reference-notification-read-state`, all on feat/1558449-notification-read-state.

- Frontend implements All/FYA/FYI, Unread Off by default, category-scoped bell/bulk, retained task response/Completed-live history, button-only reads on action cards and keyboard access. Canonical state preserves confirmed reads through stale GET/live events and recipient switches. Failed saves do not fake success or block navigation. Uncategorized historical records are excluded, not classified.
- Functions adds narrow authenticated PATCH and markNotificationsRead POST. Maximum100 IDs, one parameterized batch eligibility lookup,10 concurrent patches, ordered opaque per-ID results. Frontend chunks the original snapshot sequentially and keeps successes when another batch fails. Single and bulk reads never invoke task actions.
- Both producer packages insert notifications once and publish saved records. Same-ID retries preserve read/category/content. All identified generic, specialized/reminder/country/delegation/covenant producers classified;53 worker app-template event mappings covered. Ordinary cancellation/finalization retains categorized history; explicit reset/retest and user deletion semantics remain separate.
- Reference repo is necessarily included:19 explicit FYA overrides in6definitions, including APFS pre-closing approval. Both legacy Functions and worker recognize notify.app.category; no second top-level override convention. Workflow transitions unchanged.

| Verification | Observed result |
| --- | --- |
| Frontend full suite |3,065 passed;17 existing skipped |
| Functions full suite |3,626 passed;18 existing skipped |
| Worker full suite |1,241 passed;12 existing skipped |
| Builds | Frontend production and worker TypeScript/postbuild pass |
| Scoped checks | Frontend lint/format pass; backend/worker no lint errors; known disabled-test/heartbeat/unused-argument warnings remain |
| Configuration |6JSON definitions parsed;19 explicit app categories; APFS approval FYA |
| Mutation proof | Inverting bulk category isolation caused2 targeted failures; guard restored before passing final full suite |

Actual-source browser + HTTP smoke used real notification component/service/API transport, real Functions handlers/storage helpers and a local stateful Cosmos adapter, plus compiled worker create-once code. Proved durable read→reload, read on action then dialog cancellation, action-card background no-op, retained read/category on Completed update, scoped bulk snapshot, no task-action requests, same-ID worker/Functions retry preservation, foreign404/arbitrary-patch400/oversize400/path-recipient403, and bounded missing-ID lookup. Desktop and390px mobile controls fit; no application console errors. External Google font requests were aborted in the isolated browser; this is not authenticated Azure/Temporal certification.

Evidence: output/1558449-notification-runtime-evidence.json, output/1558449-notification-read-desktop.webp and output/1558449-notification-read-mobile.webp. Owned browser/service closed and throwaway source/config/server removed. Existing root edits untouched. README updated in all4repos.

Before release, deploy compatible read support/producers and import the6reference definitions before UI activation. Git JSON changes alone do not update Cosmos configuration. No historical notification backfill or production migration is included.

### Local commits — 2026-11-23

At the local-commit handoff, all were on feat/1558449-notification-read-state and hooks ran successfully without bypass. Publication was subsequently authorized; see PRs below.

| Repo | Commit |
| --- | --- |
| m6 |8d1d5f83ad12306498db4142a77607bff9472c9a |
| m6-functions |c0d1b80d8f2a65207985278ad7357daa7f8ab88e |
| sovops-m6-default |93f6a4fcd579e77b1690cea211d5f2378f35bb89 |
| m6-reference |7580d6b68c451798d712cd01e62a69a864061a48 |

Related-test hook also passed for Functions. Source/evidence manifests exclude throwaway smoke files, generated builds, environment settings and original user edits. Existing generic workflow GET notification access is a separate pre-existing security concern recorded in lifecycle memory; this feature does not use that endpoint or alter its policy.

### Published DEV pull requests — 2026-11-23

User requested PRs to dev. Pushed the same verified feature commits without rebase/force or new source edits; no behavior checks were rerun just for publication.

| Repo | PR targeting dev | Changed files |
| --- | --- | --- |
| m6 |[112408](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112408) |18 |
| m6-functions |[112409](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112409) |35 |
| sovops-m6-default |[112406](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112406) |35 |
| m6-reference |[112407](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/112407) |7 |

Read back each PR: Active/status1, non-draft, refs/heads/dev target, expected exact source commit, no autoCompleteSetBy and successful merge preview/mergeStatus3. This is preview success, not an actual merge or pipeline certification. All4 PRs link both1526724 and1558449 and contain matching Markdown descriptions, companion PR links, existing verification and rollout/import prerequisites. Missing frontend work-item associations were explicitly repaired and re-read. Frontend includes uploaded desktop/mobile actual-source local smoke screenshots (attachments3e70b3a3-822f-4d09-b87c-cd07ce3567df and6605356e-e65e-444f-9931-c2fb9f9949de).

Publication evidence: output/1558449-notification-pull-requests.json. No merge, auto-complete, pipeline queue/deployment or live Cosmos definition import was performed. Backend/producers and reference import remain prerequisites for frontend activation.

### README-only PR correction — 2026-11-23

User requested removing the README.md updates. Restored all four READMEs to their exact pre-feature contents, including the reference file's missing final newline, and pushed documentation-only follow-up commits to the existing PR branches. Implementation, tests, configuration and PR descriptions were not changed.

Current PR heads: frontend112408=bcd909fad290f219d2b19447e266b09b54317485; Functions112409=b2490dec4d8089e22dd84533dcfac5171cb1e49a; worker112406=392f8b7ca0a3bd476f1a561cd578f445c889ae73; reference112407=a3dbb46a997fdd4857f1ea4e7810a632fb966c8c. Azure DevOps readback confirms README.md absent from all four complete changed-file lists, now17/34/34/6files respectively; all remain Active targeting dev. Normal commit hooks found no matching source tasks. No behavior tests rerun for this documentation-only correction; no merge/deployment. Evidence: output/1558449-notification-readme-removal-evidence.json.

### DEV and REG pipeline triggers — 2026-11-23

User confirmed the four PRs merged to dev and requested both environments. Queued one run per repository with self=refs/heads/dev, DEV=true, REG=true and every other environment=false. No pipeline source edits, stage skips or gate bypasses. Reference uses plan=false for actual Cosmos import and test=true, not its plan-only default.

| Repository | Pipeline | Run | Exact dev source commit | Initial report |
| --- | --- | --- | --- | --- |
| m6 |1636 |[454124](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=454124) |94888afa41cc3e3c8cf615f184a670609199913e |Queued/not started |
| m6-functions |1635 |[454127](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=454127) |c8d55e674c2ef7d4e5d86dc0a7030d10a36b0e86 |Started |
| sovops-m6-default |2359 |[454125](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_build/results?buildId=454125) |4126e75394332166e16fb2dc79e3bd694150374c |Started |
| m6-reference |1948 |[454126](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=454126) |e7b9a1794d3f60b237aaef2c5ea76ef91bc2889f |Started |

Readback verifies the exact requested branch and parameters for all four. Frontend preview could not read devops-templates/shared, but the actual run was accepted and independently read back; do not treat that preview-only error as a rejected queue or bypass SAST. Initial build reports expose no approval blocker; Functions/reference show npm credential-override and/or NodeTool deprecation warnings. These are trigger/initial-state observations, not deployment, reference import, CI success or authenticated feature-smoke certification. Cross-repository completion order is not enforced by the independently queued pipelines. Evidence: output/1558449-notification-dev-reg-pipeline-triggers.json.


## Proposed legacy notification restoration delta — 2026-11-23

User observes old notifications absent from All/FYI/FYA and requests a Functions utility plus internal e2e-app control: infer FYI/FYA from title, and show titles with neither in All only. The observation is accepted; no live-data reads or reproduction were needed. This is a new scope request, not authorization to execute a live backfill.

### Source-grounded concerns

- Frontend NotificationService.isEligible currently requires FYA/FYI before canonical storage (notification.service.ts274–280), so a data-only patch cannot expose uncategorized titles in All. Its existing All filter already returns all canonical records; extend eligibility without inventing persisted category=All.
- Functions notificationReadService.readNotifications66–68 also requires a valid stored category for bulk category=All. All-only legacy records must work with bulk read, unread filtering and selected-category unread counts, not merely become visible.
- Proposed matching: case-insensitive title containment, only for records lacking an authored valid category. Existing valid FYA/FYI always wins. Titles with neither remain uncategorized and All-only. Both-token titles are ambiguous; recommended default is All-only plus explicit ambiguous reporting rather than silently prioritizing FYI/FYA. No runtime title inference for newly authored notifications.
- Preserve seen, recipient/identity, destinations, task/workflow metadata and deletion state. Never reset old seen=true to false, resurrect deleted records, recreate notifications or invoke task actions. Existing unread legacy records can legitimately raise All's bell count after restoration.
- Cosmos PATCH changes _ts. sortByTs uses createdDate || _ts (model24–28), so missing/zero createdDate can move patched old records to the top and change displayed dates. Preserve a stable pre-migration effective timestamp for those records; do not claim _ts recovers an unknown original creation time.
- Reuse the existing internal utility seam: src/functions/internal-dev/utils.js, focused src/utils/internal helper, and internal/e2e-app/app/routes/utils.tsx plus routes/utils module. Existing notification-wf-instance-backfill demonstrates Dry run/Execute, shared bearer/function-key transport and summary/results. Require enforced internal-user authorization, explicit environment, dry-run default, paged bounded processing, conditional/idempotent patches that cannot overwrite newly authored categories, resumability and partial-failure reporting. Never load and rewrite the whole container in one request.
- Only existing non-deleted records can be restored; this does not recover already hard-deleted history or repair obsolete task navigation. No live legacy shape/count audit has been performed.

### Acceptance direction and boundary

Frontend/API compatibility is required in addition to the requested Functions/e2e utility. All includes eligible uncategorized legacy records; FYA/FYI remain exact category matches; single/bulk read and bell counts agree. Migration writes only inferred missing categories plus any agreed timestamp preservation needed to avoid reordering, keeping all unrelated fields unchanged. No worker/reference changes or README updates proposed. This entry records concerns/recommendations, not approved implementation, tests or executed migration.


## Exact BA All-tab wording versus legacy extension — 2026-11-23

Re-read current ticket1558449 revision19 description and all4comments through MCP. Description explicitly says: “All - reflects all notifications (FYA and FYI)”; FYA/FYI each reflect their respective notifications. BA20333699 confirms All covers all categories for mark-all-read and counts all unread regardless of category (FYA/FYI); toggle Off=read+unread, On=unread, default Off. Final BA20333941v2 confirms retained read notifications and no separate Read tab.

Distinguish provenance: the BA wording establishes a combined All view, not an uncategorized-only tab. It does not explicitly settle historical records with no category or no FYI/FYA marker, nor a title-based migration rule. The current user's All-only legacy fallback and title inference are a new extension, not an explicit BA instruction. Earlier exclusion of uncategorized history was the engineering interpretation of the user's new-data-only boundary, not a BA requirement to discard old notifications. Single-marker legacy title classification is clear under the user rule; both-marker precedence remains unagreed. No application or live-data changes.


## User confirms inclusive All behavior — 2026-11-23

User explicitly confirms All must show all notifications, so frontend changes are required. Recipient ownership and deletion rules still apply; absence of FYI/FYA category must not exclude an otherwise eligible notification. All visibility must not depend on running the legacy title-category utility first. FYI/FYA tabs retain exact category matching; backend All bulk-read must include uncategorized notifications consistently. The utility enriches missing categories but does not gate visibility. This confirms the All behavior of the legacy extension; no source changes or live migration executed in this clarification.


## Approved legacy classification rules — 2026-11-23

User accepts all previously raised concerns/safeguards and clarifies titles always put FYI/FYA at the beginning. Match only the prefix after removing leading whitespace, case-insensitively; do not scan later title text. FYI prefix maps to FYI, FYA prefix to FYA, neither remains uncategorized and visible only in All. A later occurrence of the other marker is irrelevant, so no both-marker precedence question remains. Retain existing valid authored categories.

Inclusive All and consistent backend All bulk-read, preserved read/deletion/identity state, stable legacy timestamps and authorized dry-run/bounded repeat-safe utility execution remain the accepted direction. No additional classification clarification is needed. This turn confirms requirements; no application implementation, tests or live migration execution performed.


## Legacy restoration implemented and verified — 2026-11-23

User requested implementation after approving all safeguards and the prefix-only rule. Reused the clean feature worktrees, created common fix/1558449-legacy-notification-categories branches from current dev (frontend94888afa41cc3e3c8cf615f184a670609199913e, Functionsc8d55e674c2ef7d4e5d86dc0a7030d10a36b0e86), and preserved original root-checkout work. This follow-up affects only frontend2files and Functions/e2e11files; no worker/reference changes.

### Behavior and operation

- Frontend recipient/non-deleted eligibility no longer requires FYA/FYI. All displays categorized and uncategorized history immediately; named tabs remain exact category filters, with no runtime title guessing. Initial feed/live events, unread badge and All read snapshots agree. A refresh adopts a newly backfilled category without undoing confirmed read state.
- Functions All bulk-read accepts any category while keeping recipient/deletion checks,100-ID limits and per-ID acknowledgements. Shared notificationTimestampOperations freezes the pre-patch effective _ts into createdDate when no usable createdDate exists; it is used by both legacy reads and migration. No current-time fallback or reset of seen.
- New operation: POST /api/utils/notification-category-backfill behind the existing internal-user guard. Body defaults to {"dryRun":true,"pageSize":100}; optional recipientId and opaque continuationToken, maximum pageSize500. One SDK page per call, stable non-deleted population,10bounded writes, real partition resolution, scanned ETag conditions and partial per-row outcomes. Invalid options/cursors400; missing/unauthorized callers401/403; partial failures remain structured200 with success=false.
- Existing valid FYA/FYI categories always win. Otherwise infer only title.trimStart().slice(0,3).toUpperCase(); no prefix leaves the category unchanged/All-only. Timestamp-only legacy enrichment is allowed where needed, including no-prefix records. Unsafe missing timestamps/ETags are reported, not guessed. No full upserts, notification resend or task actions.
- Internal e2e app: Utils → Notification Category Backfill. Dry run default, explicit Execute confirmation, optional recipient/page size, opt-in all-page continuation, Stop after current page, Resume and failed-page Retry. Failed pages keep their original cursor; environment/recipient/mode/page-size changes invalidate progress, and Execute cannot inherit a dry-run cursor. Counts explicitly include retry attempts. Refresh main M6 after applying; outcomes/cursors are session-local and can be copied before leaving.

### Verification and known gates

| Surface | Exercised result |
| --- | --- |
| Frontend |4expected RED failures before fix;15focused tests pass; full coverage run3,072pass/17existing skips; production build and scoped lint pass. |
| Functions |Missing migration/legacy-read RED failures before implementation;100focused tests pass; full coverage run272suites/3,689tests pass,18existing skips. Scoped lint passes; no build script. |
| e2e app |All43logic tests pass, including4new paging cases; typecheck and production build pass. |
| Reviews |Backend security review: no required findings. e2e code review: approved, no required findings. |

Functions coverage command exits1 because global thresholds already fail on the untouched c8d55e6 dev baseline. A clean disposable detached worktree reproduced the same gate failure with3,626baseline tests passing. Thresholds were not changed:

| Metric | Untouched dev | This change | Existing threshold |
| --- | --- | --- | --- |
| Statements |74.64% |74.73% |80% |
| Branches |64.11% |64.28% |70% |
| Functions |77.72% |77.80% |80% |
| Lines |75.95% |76.03% |80% |

Existing frontend bundle/APFS CSS budget and Moment CommonJS warnings remain. e2e commands also warn that installed Node22.14 is below the React Router requirement and about deprecated envFile; commands still pass.

### Actual-source runtime proof and limits

Actual Angular notification component/service and ApiService transport methods, built React e2e route, real Functions dispatcher/auth/read/migration handlers and real Cosmos query/patch helpers ran against a local stateful Cosmos SDK adapter with synthetic principals. Browser proof showed8legacy/authored rows in All before migration,5unread, only1authored row per named category, retained single/bulk read history and unchanged order/time after reload. e2e preview processed4two-row pages without writes; real conditional apply stopped on a synthetic storage failure at cursor:6, retried the same final page and completed. Refresh yielded FYA2/FYI3/All8 while preserving seen, identity, metadata, destinations, deletion state and effective timestamps. Repeated Execute made zero additional writes; actual Stop/Resume completed remaining pages. Seven real local HTTP guard cases proved401/403/400/404 behavior.

Desktop utility pixels were captured/inspected at output/1558449-legacy-utility-desktop.png. Both surfaces were explicitly measured at390px with no horizontal overflow; mobile/full-page native capture timed out, so no mobile screenshot certification. Only an intentionally blocked external Google Inter stylesheet request occurred in the e2e browser; no application exceptions. This is local actual-source proof, not authenticated Azure Cosmos/Entra/Temporal certification. Evidence: output/1558449-legacy-notification-runtime-evidence.json. Owned browser tabs/services, throwaway smoke source/config and disposable coverage baseline were removed/stopped after proof. No live backfill, deployment, source push or PR creation.


### Local legacy delivery commits — 2026-11-23

Both commits are on fix/1558449-legacy-notification-categories: m6 **2757d5874** (2files), m6-functions including e2e **40a8206d** (11files). Normal hooks passed: frontend scoped lint/format and Functions related Jest/lint/format; no hook bypass. Exact commit outputs exclude README and smoke scaffolds. Delivery metadata is appended to output/1558449-legacy-notification-runtime-evidence.json. Not pushed; no follow-up PR, deployment or live migration run.


## Legacy DEV follow-ups on the original feature branch — 2026-11-23

User requested new DEV PRs and explicitly requires original feature code plus all follow-up fixes on one retained branch per repo for eventual production promotion.

| Repo | Active DEV PR | Exact published source |
| --- | --- | --- |
| m6 | [112463](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112463) |4ad6df3675deb83b5062c79e60034b0ed520778d |
| m6-functions including e2e | [112464](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112464) |24af72be15f0141f11a13c2c520a190716e0609a |

Both use refs/heads/feat/1558449-notification-read-state → refs/heads/dev. The old remote branches had been auto-deleted by completed PR112408/112409; preserved local tips exactly matched Azure's lastMergeSourceCommit. Restored them and cherry-picked only legacy fixes: frontend2757d5874→4ad6df367; Functions40a8206d→a1a2a7ca. Functions24af72be then relocated the equivalent legacy-only submit suppression to the default-submit branch, avoiding a textual conflict with the independent task-action tool newly added on dev. No wholesale dev merge, force push or unrelated tool code imported.

Azure confirms both PRs Active, mergeStatus3/succeeded, exact source commits, refs#1526724/#1558449 and reciprocal companion links. Local merge-tree into current dev preserves independent target changes and yields exactly2frontend files /11Functions-e2e files; no README. Normal pushes restored the original source branches.

Fresh verification on the actual restored source: frontend3,068pass/17existing skips, production build and scoped ESLint/Prettier pass; Functions272suites/3,689tests pass/18existing skips; e2e43logic tests, typecheck and production build pass. The frontend count differs from the earlier dev-based3,072run because the original feature baseline is intentionally retained. Prior coverage failure/baseline evidence remains applicable and thresholds unchanged; no claim of passing that gate.

Built e2e source-branch runtime smoke verifies zero shared submit buttons for the legacy tool, one Sync Cache submit on the default tool and both Dry Run/Run Reset submits on the reset tool, without invoking any operation. Desktop pixels captured/inspected at output/1558449-original-branch-utility-desktop.png. The only browser error is the deliberately blocked external font; no application exception. Owned smoke tab and service were closed/stopped. Full earlier migration/read runtime evidence remains in output/1558449-legacy-notification-runtime-evidence.json; PR112464 includes the actual utility desktop image.

Auto-complete is off. Explicit delete-source-branch=false and no-fast-forward merge options were requested through Azure CLI after MCP did not persist completion options; readback confirms autoCompleteSetBy absent and mergeStrategy1 but omits the false deletion field. PR descriptions instruct keeping the source branches during manual completion. They already inherit their original historical dev baseline: retaining the same branch does not certify a clean direct production merge. Audit production-target scope/dependencies at promotion; no new production PR or deployment was requested here.


## Legacy follow-up dev → DEV/REG pipeline triggers — 2026-11-23

User requested triggering dev-branch deployments after follow-up PRs merged. Azure confirms PR112463 completed at09:09:13Z with merge373a91d2d and PR112464 completed at09:24:18Z with merge71aa4112e. Fetched dev heads and verified each contains its published feature fix before queueing; Functions dev has subsequently advanced to29450a6c.

| Repository | Pipeline | Accepted run | Exact dev source | Initial report |
| --- | --- | --- | --- | --- |
| m6-functions |1635/m6-backend |[454300](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=454300) |29450a6cc7651cef10e73c69b2e89d1180760beb |Build Started |
| m6 |1636/m6-frontend |[454301](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=454301) |373a91d2d25383a5f0e8f84c1d6e67a1714fe5dc |Build Started |

Both self resources are refs/heads/dev pinned to those commits, deploy_to_dev=true/deploy_to_reg=true and deploy_to_tst/deploy_to_fix/deploy_to_prd=false. Actual dev YAML and live pipeline definitions were read; no pipeline edits, skipped stages, gate bypasses, definition/worker re-import or live backfill. Backend queued first; separate runs do not enforce cross-repository completion order. Existing backend REG depends on build, while DEV depends on test; this request does not change that topology.

Read-back run resources/parameters and initial build reports match. Backend initial report has only existing npm credential-override and NodeTool deprecation warnings; frontend initial report has no issue listed. These are queue/start observations, not completed deployment, passing coverage/SAST or authenticated feature-smoke certification. Evidence: output/1558449-legacy-notification-dev-reg-pipeline-triggers.json. Backfill remains explicitly operated and defaults to Dry run; deployment does not invoke it.


## Full-height notification sidebar correction — 2026-11-23

User reported that the notification sidebar no longer fills the DEV project-task screen: https://dev.m6.sovops.adb.org/tasks/project-tasks?user=HC7. Authenticated Chrome inspection reached that exact route after selecting Project FM Tasks (initial app navigation defaults to country tasks). Read-only geometry and screenshots show a1534px drawer but a533px notification card, with its list capped at440px and996px unused below.

Cause: notification CSS retained popup-style600px/440px maxima and a5px top margin, while the host/tab-group wrappers did not propagate the drawer's available height. The drawer's fixed512px width also clips narrow viewports: live window resize requested390px but Chrome imposed500px minimum, yielding x=-12; actual390px local reproduction yielded x=-122.

Fix commit **ffdd21f8f** is on **feat/1558449-notification-read-state**, retaining original feature and legacy fixes. Only2CSS files changed (23insertions/3deletions):
- src/app/layout/notification/notification.component.css: full-height block host, flex container and scoped tab-group/content flex chain, min-height:0, no popup caps/top margin, nonshrinking controls and one list scroller.
- src/app/app.component.css: max-width:100% on the existing end drawer; desktop remains512px and narrow screens fit their available container.

| Measurement at1200×1598 | Before | Corrected local source |
| --- | --- | --- |
| Available drawer height |1534px |1534px |
| Notification panel height |533px |1534px |
| List height |440px |1441px |
| Unused area below panel |996px |0px |

Verification uses actual Angular NotificationComponent, project-notification items, M6TabGroup and Material MatSidenav, actual app-shell CSS/global styles and synthetic records; not a copied static UI. Initial dense desktop/mobile assertions fail before source edits. Corrected source passes7font-loaded dense viewports (1200×1598,1440×900,1024×768,768×1024,390×844,320×568,1440×320), plus4empty/sparse cases. Lists fill the remainder, drawers fit the viewport, controls do not clip and the outer drawer does not scroll. Actual wheel scroll reaches the final row at list scrollTop6337 while drawer scrollTop remains0 and heading/tab positions stay fixed. FYI/FYA/unread filters and keyboard tab switching work. Final font-loaded browser has no errors.

Production npm run build, scoped CSS Prettier and normal ESLint/Prettier commit hooks pass. Existing4.16MB initial bundle,19.80KB APFS CSS and Moment CommonJS warnings remain; no thresholds or logic changed. No permanent UI unit tests added per repository convention. Owned throwaway source/config/server, generated smoke build, service, local tabs and authenticated probe were removed/stopped/closed after proof.

Evidence: output/1558449-sidebar-layout-evidence.json. Live before pixels: output/1558449-sidebar-dev-before.png; corrected actual-source fixture pixels: output/1558449-sidebar-after-desktop.png and output/1558449-sidebar-after-mobile.png. No README, source push, new PR, deployment, live CSS mutation or notification/task write controls invoked for this UI request.


### Sidebar DEV PR on the same source branch — 2026-11-23

User requested publication to dev using the same branch. Normal push restored the original remote feat/1558449-notification-read-state branch (previously auto-deleted after merge), retaining feature/read-state, legacy and sidebar fixes without importing later dev history.

- Active non-draft [m6 DEV PR112510](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112510).
- Source refs/heads/feat/1558449-notification-read-state → refs/heads/dev; exact source ffdd21f8fc1e7f87794f65e73554cf9b01daff3b.
- Azure read-back: mergeStatus3/succeeded, exactly app.component.css and notification.component.css, associated#1526724/#1558449; no README.
- PR includes before/after geometry and previously exercised runtime/build proof, plus uploaded actual-component synthetic-fixture [desktop](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/attachments/e6716b34-9bec-4437-93c7-328e0e0edfa8?fileName=1558449-sidebar-after-desktop.png) and [mobile](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/attachments/40bced08-75aa-4f8d-a018-a6bc9525ed90?fileName=1558449-sidebar-after-mobile.png) images. No real notification contents uploaded.
- Auto-complete off; requested delete-source-branch=false/no-fast-forward through Azure CLI. Read-back omits the false deletion field and confirms mergeStrategy1/autoCompleteSetBy absent; retain source branch during manual completion.

No source changes beyond the already verified CSS commit, new merge, deployment or data mutation. Publication metadata appended to output/1558449-sidebar-layout-evidence.json.

## MKL FM Team Nomination card correction — 2026-11-23

Authenticated DEV /tasks/project-tasks?user=MKL → bell → FYI reproduced the reported issue. The FM Team Nomination payload uses the legacy-format project renderer: its Material list row is fixed at88px, with the title, subHeader and time competing for that height. The note extends beyond the row and project code is never rendered. This is a payload-format distinction, not a notification-age filter. No live notification was opened/deleted or task action invoked.

Replace only the legacy MatListItem template with the existing content-sized card shell, without changing version detection or modern rendering. Show a16px title, project code from meta.subject.code, authored subHeader with meta.subject.name fallback, escaped multi-line previewText and timestamp. Missing context/note produces no invented details or empty context block; long unbroken text wraps. Native task actions remain filtered and in-flight-disabled; task cards have no Delete, while alert Delete has an accessible label and48px control. Remove unused MatListModule, obsolete fixed-row CSS and the old bare creation test.

Actual-source browser RED measured88px and clipped note/no project code. GREEN: all five representative legacy cards, including complete/partial/absent metadata, plain literal markup and task actions, fit at1440×1000,1024×768,768×1024,390×844 and320×568. First card grows257px→277px→297px as available width falls. Native mouse/Enter/Space checks prove3read events,2keyboard deletes and2task responses remain isolated; pointer Delete adds only Delete. The modern FYA card still renders its rich project context. Final page and console errors are empty.

Keyboard guard detail: return undefined, not false, when a child control receives Enter/Space. Angular treats an event-handler false result as preventDefault; an && guard would suppress the native Delete/action button click. The actual native-key smoke caught this before delivery.

Existing focused component tests4/4, final production build, scoped ESLint/Prettier pass. Existing4.15MB initial bundle,19.80KB APFS CSS and Moment CommonJS warnings remain. No new permanent UI tests per repository convention. Owned smoke entry/config/server, generated build, service, local tab and authenticated DEV probe were removed/stopped/closed after proof.

Evidence: output/1558449-nomination-ui-evidence.json; corrected actual-component synthetic-fixture screenshots output/1558449-nomination-after-desktop.png and output/1558449-nomination-after-mobile.png. Live baseline output/1558449-mkl-nomination-before.png. No real notification contents uploaded, README edit, source push, PR or deployment for this request.

Local commit m6/c4ddb5327: fix(notifications): show complete legacy nomination cards;4files,101insertions/143deletions. Normal ESLint/Prettier hooks passed. Source stays on feat/1558449-notification-read-state without importing later dev history. Temporary live-payload copies removed; evidence and synthetic screenshots consolidated in workspace-root output/. No push, PR or deployment.

### Nomination UI DEV PR on the original branch — 2026-11-23

Normal push restored the auto-deleted original source branch without force or importing later dev history. Current dev comparison has only the verified c4ddb5327 correction.

- Active non-draft [m6 DEV PR112531](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112531): feat/1558449-notification-read-state → dev.
- Exact source c4ddb5327799af266361b02f9bb39cf8ff2cdaaa; DEV target a91601bbbd839dcd254ac4a7f23b1fca4eabf173.
- Azure read-back: mergeStatus3/succeeded; exactly project-notification component CSS/HTML/TS/spec; associated#1526724/#1558449; no README.
- PR contains prior actual-source browser,4test/build/lint proof and uploaded synthetic-fixture [desktop](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/attachments/8614cf34-916c-481a-95cd-8abf838d9d70?fileName=1558449-nomination-after-desktop.png) and [mobile](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/attachments/c138e947-dad1-4a5b-9a6c-78c7cb0dc2d0?fileName=1558449-nomination-after-mobile.png) screenshots. Real notification contents were not uploaded.
- Auto-complete disabled; no-fast-forward and delete-source-branch=false requested. CLI read-back confirms active, autoCompleteSetBy=null and mergeStrategy=noFastForward; false deletion field is omitted/null. Retain the original source branch when completing manually.

No new source edits, merge, deployment or test rerun during publication; prior exercised verification is explicitly identified in the PR. Metadata recorded in output/1558449-nomination-ui-evidence.json.

### Remove the trash control for consistency — 2026-11-23

User requested no trash icon on these cards, matching other notifications. Remove the legacy Delete button, its icon-only CSS, and the alert-only empty footer. Render the footer only for visible task actions; keep project context, escaped full note, time, read activation and public task actions. No backend delete API, expiry/lifecycle rules or notification data changes.

Actual ProjectNotificationComponent with synthetic legacy FYI, actionable task and modern records runs at1280/390/320px. No Delete control or empty FYI footer; supplied project/note/time fit. Mouse, Enter and Space produce3reads/3task responses/0deletes without cross-activation after waiting for Angular's DOM update. Final browser/console errors empty. Four existing focused tests, production build, scoped ESLint/Prettier pass; existing budget/CommonJS warnings remain. No new permanent UI tests. Cropped actual-component screenshots: output/1558449-nomination-no-delete-desktop.png and output/1558449-nomination-no-delete-mobile.png; proof appended to output/1558449-nomination-ui-evidence.json. Temporary source/config/server removed and owned browser/server closed/stopped.

Committed/pushed follow-up32a696b5f4470adde49247488faa504166f29e0c (2files,1insertion/27deletions) with normal ESLint/Prettier hooks. Updated the existing [DEV PR112531](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112531), not a new branch/PR. Azure read-back confirms exact source, Active, targetdev,4total changed files, mergeStatus3 and auto-complete absent. PR description now reflects the no-trash decision and replaces outdated previews with current synthetic-component [desktop](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/attachments/80df48fb-cfab-450c-86f7-4955a2bda1ab?fileName=1558449-nomination-no-delete-desktop.png) and [mobile](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/attachments/906cbbfd-e889-484c-9199-c27d279b10b3?fileName=1558449-nomination-no-delete-mobile.png) images. Owned smoke build removed. No merge/deploy.

## One HTTP request for mark-all — 2026-11-24

User reports multiple requests and Some notifications could not be marked as read. Local failing regressions prove client100-ID fan-out and transport errors being collapsed into empty acknowledgements; the old backend also rejects a205-ID snapshot outright. Updated frontend sends the full click-time category snapshot through one existing POST, while Functions internally bounds100-ID lookups/10-way conditional writes. Only acknowledged IDs become seen; new arrivals, other tabs, previous-recipient results and genuine failures retain their existing protections. No retry layer, task action, record cleanup, category or timestamp-policy change. The exact original deployed storage failure is not established by the local reproduction.

Actual-component/real API-method HTTP smoke reaches the actual Functions handlers and existing Cosmos helpers with an owned in-memory fixture container, not real Azure. Success205 → one POST/205writes/peak10; other-category, uncategorized and during-request arrivals stay unread on reload. Partial207 → one POST/206reads/one failure;503 → one POST/zero writes/207unread. Final healthy browser has no errors. Frontend16focused/3,068full pass with17existing skips and production build/lint/format; Functions33focused/3,689full pass with18existing skips and lint/format. Existing warnings remain.

Earlier UI PR112531 is confirmed Completed. New follow-up publication uses the same feat/1558449-notification-read-state branches in both repos, without merging later dev history. Functions must be deployed before the new frontend because the old endpoint rejects snapshots larger than100. No deployment is triggered. Implementation/evidence: [[M6 Notification Tabs and Read State Technical Design]] and output/1558449-single-request-read-evidence.json.

### One-request DEV publication — 2026-11-24

Normal commits/hooks and non-force pushes restore the original auto-deleted source branches; no later dev history imported:

- [Functions DEV PR112597](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112597), source56b1456a3bab234c0ea4401c6723d8816b11c885, exactly notificationReadService.js and its endpoint regression test. Commit2files,95insertions/65deletions.
- [Frontend DEV PR112598](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112598), source6b62ce07f479ee319550066c0f16b6db70282fd6, exactly notification constants/service/read-state spec. Commit3files,42insertions/55deletions.
- Both are Active/non-draft, targetdev, associated1526724/1558449, mergeStatus3/succeeded and autoCompleteSetBy absent. CLI requested no-fast-forward/source retention; deletionfalse is omitted/null in readback. Keep both original source branches during manual completion.
- Both descriptions cross-link the mandatory Functions-first deployment; rollback frontend first if restoring the old server cap. Frontend PR includes labelled [actual local-panel success screenshot](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/attachments/d1b53504-eb64-474f-a37f-0e4ff5b837fa?fileName=1558449-single-request-read-success.png) with synthetic data, not a DEV deployment.

Evidence output/1558449-single-request-read-evidence.json includes red/green, full-suite and actual HTTP outcomes plus exact PR/source metadata. All owned temporary sources/config/servers, generated smoke build, services and browser were removed/stopped/closed. No merge/deployment, real notification writes or new README.


## APFS first-notification read404 — 2026-11-25

The user requires notification evidence from browser Network responses and comparison against latest dev; no direct Cosmos access. Investigation used dev254fac574d131cff5e0731593fe7a49e7f30bc57. No Cosmos data was read.

- GET269 returns the LJA feed; the first record is FYA APFS Submission Acceptance/Rejection Letter Returned. Its opaque ID contains literal %3A sequences.
- Clicking that record produces PATCH369 /api/notification/{id}, returning404 Notification is unavailable. The impersonated recipient matches the feed record. APFS monitoring/page requests remain valid; the destination is not the failing resource.
- Raw path interpolation lets native Functions route decoding replace literal %3A with colons before exact-ID resolution. Encode the complete ID once using encodeURIComponent in single-notification PATCH/DELETE URLs. Do not decode stored IDs or encode bulk JSON notificationIds.

| Verification | Before fix | After fix |
| --- | --- | --- |
| Actual Angular notification click replay through an isolated real Functions host | PATCH404, unread1, error shown | PATCH200, unread0, no error |
| Opaque ID after native Functions route decoding | Literal percent sequence lost | Exact captured ID restored |
| Focused API regression suite on latest dev | 2failed,21passed | 23passed |

Native Azure Functions Core Tools4.14.0 also verifies both PATCH and DELETE route identities; the isolated host has no database dependency. The click replay uses the real notification components/service/ApiService method and the captured Network ID, with local feed/auth/router adapters. It is not a corrected-live-DEV success claim.

Latest-dev full suite:3,086passed/17existing skips; production build and scoped ESLint/Prettier pass. Independent contract review approves the HTTP boundary and unchanged raw identities, bulk JSON, ownership/impersonation and navigation. The original release branch separately passes23API tests, production build and scoped lint/format; existing bundle/CSS budget and Moment/CommonJS warnings remain.

Normal-hook regression2a9df2140 and fixda03bcd7e were cherry-picked as5bc6eaed2 and9506af7d8 onto the original branch, without importing later dev history. [DEV PR112851](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112851) is Active/non-draft, source9506af7d80346cecee7d59c47932019f4a38c75f, targetdev, both tickets linked and exactly api.service.ts/api.service.spec.ts changed. Azure succeeds its merge preview against target6f3518b98094f3f878fa8a737d7da3542036114a. Auto-complete is off; no-fast-forward/source retention requested. Deletionfalse is omitted/null in readback, so the PR explicitly requires keeping the source branch at manual completion.

No backend/workflow/producer, stored data, bulk payload, APFS URL or README changes. No merge/deployment. Owned smoke sources/configs/build, host, services, browser tabs, full-feed capture, preliminary probe and clean integration worktree were removed/stopped/closed; the original release worktree and scoped local evidence remain. Evidence: output/1558449-notification-opaque-id-evidence.json and labelled local replay screenshot output/1558449-notification-opaque-id-after.png.


## Complete notification production promotion — 2026-11-25

The user requests production PRs for the complete notification feature and its fixes. Original feat/1558449-notification-read-state branches inherit unrelated DEV history, so direct production PRs would broaden scope. Retain those branches and backport only approved notification patches onto clean production targets.

| Repository | Production PR | Target | Exact source | Files |
| --- | --- | --- | --- | --- |
| m6-functions | [112876](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112876) | prd | f26eaa6fccd0b208c83afe35e4d216b1000ad634 | 43 |
| sovops-m6-default | [112873](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112873) | main | 9cc88c719c2572763df427404c0a69f30e1a3cd2 | 31 |
| m6-reference | [112874](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/112874) | prd | ec5635038892a5d4192d08ea97adcd02e6e36e1b | 5 |
| m6 | [112875](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112875) | prd | 6c0fe319ed8b0c854606509a5fa1557921c4364a | 21 |

All are Active/non-draft with mergeStatus3, no auto-complete, reciprocal companion links and both work items associated. The worker's initially missing cross-project associations were repaired and re-read. Normal commit hooks and non-force pushes passed. No-fast-forward/source retention requested; Azure omits/nulls deletionfalse, so descriptions explicitly require keeping the source at manual completion. No README, package, pipeline or platform changes.

### Production-specific decisions

- Baselines are frontend0805e5b757b2389e6aaadf3b10850202e1a70d89, Functionsbcd19825a0048f0a5f61d521575cdb915990e12e, workerae90f17ecfa3c04d1c6d9be534454420b6ba6e83 and reference62c2a1a8834e4cd450642a5fdff289beae45774e. Worker main matches its pipeline trigger and deployed-PRD-tag lineage; a separate prd ref is not silently substituted.
- Preserve production regional-focal notifications, audit timestamps, existing utility submits and navigation. DEV-only APFS pre-closing/final-declaration modules and definition do not exist on these production baselines and are not imported. Existing five definitions receive only fourteen notify.app.category additions; recursive comparison proves all other JSON values unchanged.
- Production patchRecords previously ignored ifMatch. Dedicated compatibility commitea332680 adds SDK accessCondition and a server-side ETag predicate without changing unconditional callers. Native-SDK state regressions replace payload-shape assertions. The feature rollup is separate commitf26eaa6f.
- Retain the approved no-trash UI. The independent review's sole Delete-control finding was withdrawn after the explicit user instruction and source32a696b5f were supplied. Both source reviews and the independent proof/test-isolation audit approve. Reviewers used GPT6.1sol; runtime cannot select a different family, so no cross-family review is claimed.

### Exercised production-source proof

Frontend55focused/2,253full tests, Functions99focused/3,285full tests, worker1,132tests and utility43logic tests pass. Frontend/worker/e2e builds, e2e typecheck and scoped ESLint pass. Skip counts are21/18/7 for frontend/Functions/worker. Normal source Prettier hooks pass; whole-file cosmos.test.js formatting also fails on untouched production, while the new native regression block is formatted. A range-only attempt changed nothing; no unrelated restyle or style commit was made.

Actual production Angular components/API methods run through Core Tools4.14.0 and the actual production Functions single/bulk handlers with a stateful isolated SDK adapter. Opaque-ID click returns200 with exact restored ID; one205-ID FYA POST produces bounded100-ID lookups/10writes, and206 read records survive reload. FYI/uncategorized records remain unread; All includes uncategorized history. Font-loaded desktop/390px drawers fill available height, full legacy context is visible and no Delete control returns. A driver-generated invalid-selector error is acknowledged separately, not presented as an application defect.

Compiled worker and backend create-once persistence preserve saved read/category/content after same-ID conflicts. The actual backfill helper previews without writes, classifies only trimmed case-insensitive prefixes, preserves timestamps/read state, repeats without writes and reports a concurrent-category conflict without overwrite. The built utility defaults to Dry run and retains its independent paging controls plus existing Sync Cache/Reset buttons; no UI operation is submitted.

The installed Cosmos SDK with a synthetic HTTP transport proves the untouched helper omits the conditional guard; the new helper rejects stale writes with412 and preserves state, then permits matching/unconditional writes in both LOCAL modes. No cloud/database connection, live Entra certification or native Cosmos continuation guarantee is claimed.

Synthetic local screenshots are attached to the PRs. Owned smoke sources/configs, generated smoke bundle, temporary host/SDK script, services and tabs were removed/stopped/closed. Release worktrees remain. Deploy compatible backend and worker, import only the reviewed reference definitions, then activate frontend. Backfill remains separately authorized and never automatic. No merge, deployment, live import or live backfill.

Evidence: output/1558449-production-pull-requests.json, output/1558449-notification-production-runtime-evidence.json and output/1558449-production-decisions.tsv.


### Inherited production CI limits

Ran npm test -- --runInBand --coverage on the actual published Functions source and a clean detached worktree at untouched production bcd19825a0048f0a5f61d521575cdb915990e12e. Assertions pass on both,3,285feature/3,115baseline with18skips each, but both commands exit1 on the same global coverage gate:

| Coverage metric | Untouched production | Notification release | Existing threshold |
| --- | --- | --- | --- |
| Statements | 72.21% | 73.05% | 80% |
| Branches | 61.75% | 62.48% | 70% |
| Functions | 74.77% | 75.97% | 80% |
| Lines | 73.42% | 74.27% | 80% |

No threshold, exclusion or policy bypass. PR112876 explicitly reports this limitation and the inherited whole-file cosmos.test.js formatting warning. The new regression block is formatted; its range-only formatter attempt changed no bytes and created no commit. Existing frontend bundle/CSS/CommonJS, worker heartbeat/unused-argument and e2e Node-version/envFile warnings remain. The coverage-baseline worktree was removed cleanly. PR publication and successful merge preview are not CI-green or deployment certification.


### Production PR refresh — 2026-11-25T06:05Z

User requests updating the existing production PRs. Fetched all four repos and compared retained notification tips with the published snapshots. No additional approved notification code is missing. Updated descriptions of112875/112876/112873/112874 with fix provenance, unchanged source snapshots and an explicit statement that prior verification applies; no new tests or code commits.

New DEV reference correction16cd83a62b345be1e37fb10de4e4fd923285761e, merged through [PR112856](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/112856), changes Approved/Declined APFS pre-closing notices from FYA to FYI. It modifies only workflow/definition/apfs-pre-closing-monitoring.json. That definition is absent from current origin/prd, so this notification-only refresh does not import the new business workflow. PR112874 records the boundary; carry this correction with the separate#1545433 workflow promotion.

Read back all four descriptions and verified exact expected text, unchanged sources/targets and21/43/31/5-file scopes, both ticket links, Active/non-draft state, successful merge previews and auto-complete off. Existing coverage/format limitations remain disclosed. No merge, deployment, live data operation or live backfill. Receipt: output/1558449-production-pull-requests.json → refreshes.

## Earlier untagged-category concern, superseded by BA20355589

Read all six ticket comments and current rev54 through Azure DevOps MCP. Gladys [comment20354164v2](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/workItems/1558449/comments/20354164), modified2026-11-25T05:26:59.030Z, preserves existing FYA/FYI tags. Without a tag, action-required notifications should be FYA and informational notifications FYI. All notifications also belong in All. Her planned inventory/cleanup next year is not an approved automatic deletion schedule.

The review raised the business meaning of “action involved” and historical scope. User explicitly confirmed new-only scope; existing data stays with the approved backfill utility. Later20355094v2/20355589 replace action inference with prefix-only classification, so the business-action question no longer blocks implementation.

Sources at that review: apfsNotificationService.js:288-317 built task reminders with authored statusConfig.category and no active actions property. notification.js:21-32 required explicit category at creation. notificationCategoryBackfill.js:77-96 preserved authored categories and recognized trimmed case-insensitive title prefixes. notification.service.ts:73-77 already included uncategorized records in All. The producer category requirement is superseded below; legacy utility behavior remains unchanged.

Executed the actual production `createNotifications` function with synthetic uncategorized input, both with and without an action. Both reject the missing category before storage access. Storage/date imports were isolated and unused; this proves only the existing creation boundary, not an API/database integration. An initial native import could not resolve `dayjs` in the retained worktree, so no full runtime or suite success is claimed.

That review proposed business-event classification while preserving category after reading/completion. The proposal was not implemented and is superseded by the subsequent prefix-only approval. See [[M6 Notification Tabs and Read State Technical Design]]. The review itself made no code/PR/ticket changes, deployment or Cosmos data access.

## Approved prefix-only categorization update, 2026-11-25

Read all eight ticket comments through Azure DevOps MCP. Hoang [20355094v2](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/workItems/1558449/comments/20355094) proposes final title prefixes and All-only for untagged notices. Gladys [20355589v1](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/workItems/1558449/comments/20355589), created2026-11-25T06:52:03.900Z, approves that recommendation. No action-based fallback or semantic inventory is required now. Scope remains newly created notifications only.

Backend normalizeNotificationCategory and worker src/utils/notification.ts:resolveNotificationCategory derive optional category from final title.trimStart().slice(0,3).toUpperCase(). Recognized FYI/FYA maps directly; missing prefix omits category and appears in All. Existing deliberate title composition stays unchanged. Draft/config categories and actions cannot force classification. Insert-once conflicts return stored title/category/seen unchanged; saved resources feed caches, collectors, audit and SignalR. Generic backend workflow/create/notification now shares the insertion boundary. Historical utilities, e2e controls, frontend, README and workflow actions stay unchanged.

Removed obsolete authored-category validation/inheritance/types and feature-added app-template/reference category metadata. Production reference cleanup removes14 fields from5files, restoring exact baseline bytes. Retained feature cleanup removes19 fields from6files after fast-forwarding to latest reference DEV c599dd9; approved/declined pre-closing FYI titles survive. This eliminates the category-only reference promotion dependency. Production and retained feature trees remain separate.

Verified backend189focused in each context, full3324production/3728feature with18existing skips each. Worker full1172production/1280feature with7/12existing skips; both TypeScript/postbuilds pass. Scoped lint passes; worker heartbeat/unused-argument warnings remain. Initial new Jest readonly-tuple errors were corrected, obsolete authored-category assertions deleted and conditional test assertions replaced without suppressions. Independent correctness review approves; scoped comment review finds no new comments/dead APIs.

Executed actual backend source and compiled worker insertion services in all four trees using JSON-roundtrip stateful adapters. Mixed-case/leading-whitespace prefixes, misleading supplied categories, action-bearing untagged titles, middle tokens, empty/missing titles, historical conflict preservation and invalid writes pass. No cloud SDK client, socket, Cosmos or Entra access. Evidence output/1558449-prefix-category-smoke.json and output/1558449-prefix-category-evidence.json. A fresh production coverage run passes all3324assertions but exits1 on inherited global thresholds; no policy/exclusion changes. No merge, deployment or live backfill.

### Prefix-only publication, 2026-11-25T07:30Z

Normal commits/hooks and non-force pushes retain release/1558449-notifications-production plus the original feat/1558449-notification-read-state branches. New DEV PRs use the same original feature branch names, not replacement feature branches.

| Repository | Target | PR | Source | Files | Readback |
| --- | --- | --- | --- | --- | --- |
| m6-functions | dev | [112925](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112925) | b3e158417fd393c0e7f17d54257af8df29d64d73 | 13 | Active, successful merge preview |
| sovops-m6-default | dev | [112924](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112924) | 03adf63232eda9834cd569ab31f98c607da87a87 | 20 | Active, successful merge preview |
| m6-reference | dev | [112923](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/112923) | 6cabe542bba06cb22dc6ad3ca700f776f0d50ede | 6 | Active, successful merge preview |
| m6-functions | prd | [112876](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112876) | 38a14b95c6e7122bafbb0a106e64bfac7306005a | 43 | Active, successful merge preview |
| sovops-m6-default | main | [112873](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112873) | 22fa909363e6781769c5a718c19cb3c3a1ab84d1 | 27 | Active, successful merge preview |
| m6 | prd | [112875](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112875) | 6c0fe319ed8b0c854606509a5fa1557921c4364a | 21 | Source unchanged, metadata dependency corrected |
| m6-reference | prd | [112874](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/112874) | e54bc3c4e735c31b01bafa80cd128911daa96bf9 | 0 | Abandoned, obsolete category-only promotion |

Read back exact source heads/targets, file scopes, descriptions, non-draft status and no auto-complete. Original production PRs retain both1526724/1558449 links. All three DEV PRs link1558449; explicit sequential repair restored missing backend/worker links, including the cross-project worker relation. Frontend source stays unchanged. Retired reference112874 is not a release dependency. Deploy prefix-capable producers before importing DEV category-metadata cleanup. No merge/deployment performed.

| Current production backend coverage | Measured | Required |
| --- | --- | --- |
| Statements | 73.06% | 80% |
| Branches | 62.48% | 70% |
| Functions | 75.97% | 80% |
| Lines | 74.28% | 80% |

Coverage exits1 at source38a14b95 despite all test assertions passing. Untouched-production threshold failure was already independently measured earlier; thresholds and exclusions remain unchanged. Do not label CI green or merge-ready. Normal commit hooks pass. Scoped independent review approves; no live agents or owned services remain. The temporary smoke script was removed; JSON proof and exact updated release receipt remain in output/1558449-prefix-category-evidence.json and output/1558449-production-pull-requests.json.

## User-confirmed configured-category priority, 2026-11-25

User objected to removing category configuration and explicitly selected “Ưu tiên category cấu hình”. This supersedes prefix-only classification as the sole authority. New notifications use valid uppercase FYA/FYI configuration first, then the trimmed/case-insensitive first-three-character final-title prefix, then absent category/All-only. The category field is effective now, not retained as unused future metadata. Historical records and the existing backfill contract remain unchanged.

Restored optional notify.app.category/template fields and their forwarding in both producer packages. Backend normalizeNotificationCategory preserves a valid supplied category before prefix fallback. Worker resolveNotificationCategory now takes one named {title,category} input; every caller migrated without an overload/shim. No mandatory category gate, action inference, extra public category API or title rewrite. Existing recipient/read validation, partitions, real errors and saved-resource publication remain.

Exact metadata restoration was independently compared to each tree's own earlier source. Backend restores25 values in2configs per tree. Worker restores53 values in4app templates per tree. Reference restores14values/5production definitions and19values/6feature definitions, preserving the current DEV Approved/Declined pre-closing FYI corrections. All other JSON and bytes match restoration sources f26eaa6f/56b1456a,9cc88c7/392f8b7 and ec56350/c599dd9 respectively.

Verified backend234focused per tree, full3369production/3773feature with18skips each; worker44focused storage cases per tree, full1229production/1337feature with7/12skips, both builds/postbuilds and scoped lint. Initial failures were a superseded prefix-overrides-metadata delegation assertion and a test-only unknown-category type assignment; corrected without weakening production types or suppressions.

Actual backend source and compiled worker insertion services pass category-first, invalid/missing metadata fallback, All-only, input immutability and historical-conflict cases in all four trees, using isolated JSON-roundtrip storage adapters. No SDK/cloud/database connection. Evidence output/1558449-category-first-smoke.json and output/1558449-category-first-evidence.json. Production coverage still exits1 despite all3369tests passing; current statements73.07%, branches62.49%, functions75.97%, lines74.28% remain below unchanged global thresholds.

Fresh independent correctness and comment/slop reviews approve after the initial provider-capacity failures and full600000ms cooldown. Normal commit hooks and non-force pushes pass. Final Azure readback verifies exact heads, unchanged targets, allowed file scopes, work-item links, successful active merge previews and no auto-complete. These are not a claim that CI coverage is green.

### Category-first publication, recorded 2026-11-25T08:45:09.948Z

|Repo|Target|PR|Source|Files|State|
|---|---|---|---|---:|---|
|m6-functions|prd|[112876](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112876)|2d4757fc|45|Active|
|sovops-m6-default|main|[112873](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112873)|c7f299a3|32|Active|
|m6|prd|[112875](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112875)|6c0fe319 unchanged|21|Active|
|m6-reference|prd|[112874](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/112874)|eaa0d10|5|Active|
|m6-functions|dev|[112925](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112925)|8bd6fdfd|9|Active|
|sovops-m6-default|dev|[112924](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112924)|f25f8049|16|Active|
|m6-reference|dev|[112923](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/112923)|b7c3306|0|Abandoned|

Production reference is reactivated because optional metadata is required and creates a real delta. Its DEV counterpart is retired because restoration cancels the earlier removal and leaves an empty PR. Frontend source remains unchanged; its description/dependency links are corrected. Production PRs retain both1526724/1558449 links and DEV PRs retain1558449. All original source branches remain, with no history rewrite or branch deletion.

The post-commit isolated insertion smoke passes at2026-11-25T08:34:35.024Z. Temporary runner removed after proof; JSON evidence and output/1558449-production-pull-requests.json retain the exact receipt and prior prefix-only history. No merge, deployment, live-data access or backfill; no frontend/README/e2e utility code changes.

## Category-first DEV and REG deployment, 2026-11-25

User reported the new DEV PRs merged and authorized deployment from dev to DEV/REG. Queued only the two changed application repositories, pinning exact current branch heads. Parameters enable DEV and REG and explicitly disable every other environment, including worker SIT/UAT defaults. No source/pipeline edits, skipped-stage overrides, gate bypasses, production deployment or notification backfill.

|Repository|Pipeline|Run|Pinned dev source|DEV|REG|Overall|
|---|---:|---|---|---|---|---|
|m6-functions|1635|[455879](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=455879)|9c8546042bab5dbeca7abacad6a04b74a5016907|succeeded|succeeded|succeeded|
|sovops-m6-default|2359|[455881](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_build/results?buildId=455881)|88bde409d30781c3d00d737cc0fefe422c970969|succeeded|succeeded|partiallySucceeded|

Final selected stages completed successfully, recorded2026-11-25T09:20:28.765Z. Independently read back exact source pins/parameters via MCP and actual build/timeline outcomes via Azure CLI. Other existing environment stages are skipped; production is not enabled. Per-run observations and final receipt remain in output/1558449-category-first-dev-reg-deployment.json and output/1558449-category-first-deploy-455879.json /455881.json.

Frontend/reference have no new DEV delta in this follow-up and were not queued again. The latest existing frontend455705 at current dev f344f5d3 and reference455552 at current dev c599dd91 both have completed/succeeded DEV and REG stages, verified directly from Azure timelines. Avoid a redundant frontend deployment or whole-reference import. Frontend's overall prior result is partiallySucceeded; selected deployment stages succeeded.

Worker SAST is succeededWithIssues, explaining its partiallySucceeded build; do not call the whole CI green. Backend test stage is succeeded, but its actual “Install dependencies and run tests” task is skipped by the existing pipeline. No quality/test setting or gate was changed. MCP pipelines_run returns numeric result1 for both builds despite the worker's partial Build result; inspect Build/timelines rather than that numeric field alone.

No authenticated notification business-flow smoke or direct Cosmos query was performed. Deployment proof is limited to exact artifacts and successful selected stages. No independent cross-family audit of the deployment trail is claimed. Both bounded observers exited; temporary observer script removed, immutable inputs and JSON evidence retained. Production PRs remain outside this DEV/REG operation.

## Regional focal FYI click downloads current page, 2026-11-26

User reported “FYI | New Regional Focal Assignment” downloads instead of behaving as a notification. Regional-focal reference-update code emits a plain informational alert without a task/destination. The delegation card calls see→markRead→open. Notification.url defaults to an empty string, and region-focal-update has no generated workflow route. Previously open('') invoked ApiService.openLink, producing href='' and download=null. Chromium resolves the empty href to the current page and stringifies the attribute to 'null', downloading null.html.

Fix the first incorrect dispatch in NotificationService.open. A missing/blank/whitespace destination is a legitimate informational state: keep read acknowledgment and skip route/download dispatch. No title matching, invented project/My Tasks route, producer/schema change or broad ApiService rewrite. Existing nonblank internal/query/external/file destinations and task actions remain unchanged.

Failing-before proof uses actual extracted see/open/openLink methods in Chromium with a synthetic producer-shaped record. It downloaded null.html with one read attempt and one anchor. The actual Angular service regression also failed as predicted, two failures/eighteen passes, with “Expected spy ApiService.openLink not to have been called.” The same browser clicks now show one read attempt, no anchors/routes and no new download in both retained trees. The Angular feed regression separately verifies acknowledged read state.

DEV44notification and3,090full tests pass,17existing skips. Production33notification and2,255full tests pass,21existing skips. Both Angular builds and scoped ESLint/Prettier pass with existing bundle/CSS-budget and CommonJS warnings. The first production test run exposed a missing openLink provider spy; corrected without weakening assertions. Independent correctness/comment reviews approve the final changes.

|Context|PR|Source|Latest delta|
|---|---|---|---|
|DEV|[113094](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113094)|a922395eb|2files from devd8803582e|
|Production|[112875](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112875)|f1e2a3949|2files atop retained release6c0fe319e; full feature remains21files|

Regression-first commits815a18ba3/0f525244b precede the fixes. Reused the original feature branch name and retained production release branch; normal hooks/non-force pushes passed. The DEV remote branch had been deleted after merge and was recreated by normal push under the same name. Exact Azure heads, targets, work-item links, Active/non-draft state, merge previews and no auto-complete verified. No merge or deployment.

Authenticated DEV feed remains unverified: managed browser reaches ADB SSO, relay extension is disconnected, and Chrome MCP has no authenticated app page. Replay is not a live network-response capture, and no direct Cosmos access was used. No README, backend/worker, migration or business-data change. Owned tabs/server and temporary harness source removed after proof. Exact evidence output/1558449-regional-focal-download-evidence.json and updated output/1558449-production-pull-requests.json.

## Requested Documents Submitted category removal, 2026-11-26

User requested removing FYA from “Requested Documents Submitted” and creating a DEV PR. Removed only the three explicit FYA keys in worker app templates: APFS audited-financial-statements-review/upload-additional-documents, APFS deferment-request-approval/upload-additional-documents and AEFS audited-financial-statements-review/upload-additional-documents. Kept title, text, recipients, timing and transitions unchanged. Since the title has no FYI/FYA prefix, new notifications have no category and appear in All only, not FYI. Other explicit categories and shared resolver precedence remain unchanged.

Updated the three existing producer behavior expectations. Before removing template fields, those three cases failed with actual category FYA while114other cases passed. After removal, full worker suite1,399tests/123suites passed with12existing skips. Build/postbuild, scoped ESLint and Prettier pass. Runtime smoke uses actual compiled resolver and built template assets; all three entries resolve to absent category. JSON comparison proves every other value unchanged. No storage/cloud client or direct Cosmos query.

Created [DEV PR113150](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113150), source28045ebc on the same feat/1558449-notification-read-state branch name, based on current dev23265361. Exact three-file scope, source/target,1558449 link, Active/non-draft state, merge preview and no auto-complete verified. Normal hooks/non-force push pass. No production backport, merge, deployment, README change or historical notification patch. Evidence output/1558449-requested-documents-category-evidence.json.

User subsequently authorized updating the existing production PR. Cherry-picked only DEV28045ebc as04c11d272cb2a82eec9bf03e430bab3aa55778fd onto release/1558449-notifications-production and updated [worker production PR112873](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112873) targeting main, its existing production target. No DEV merge, unrelated DEV ancestry, new PR or changes to the other three repositories. Overall production PR remains the same32files.

Fresh production full suite1,229tests/112suites passed with7existing skips; build/postbuild, scoped ESLint/Prettier and actual compiled resolver/built-template smoke pass. The same three notices are All-only and JSON comparison confirms every other configuration value unchanged. Full run artifact1248. Normal non-force push and PR description update complete; exact04c11d27source, main target,1526724/1558449 links, Active/non-draft status, successful merge preview and no auto-complete verified by readback. Prior category-first reviews are identified as inherited, not a fresh independent review of this mechanical delta. No merge, deployment or historical-data mutation. Updated canonical output/1558449-production-pull-requests.json and requested-document evidence.


## PRD category-backfill router regression — 2026-11-27

User reports `POST /api/utils/notification-category-backfill` returns `400 "Bad request"` on `fn-flex-sovops-m6-prd-sea`. This is not evidence of invalid migration options: the current production dispatcher has no matching branch.

- Freshly fetched `origin/prd` is `bf37e5f0157161198f8b193633b161522b032bdf`. `src/utils/internal/notificationCategoryBackfill.js` survives, but its import and dispatch block are absent from `src/functions/internal-dev/utils.js`. After authorization and JSON parsing, this operation reaches the generic fallback at line2068.
- [Notification PR112876](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112876) is now Completed, merge `422a3276`. First-parent pickaxe history shows that merge introduced the route and [release PR113213](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/113213), `release/prd-26-nov-v1` → `prd`, removed it in `bf37e5f0`. This supersedes the earlier dated Active/publication-only snapshot; the feature was merged and subsequently lost from the dispatcher.
- [Backend run457329](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=457329) pins exactly `bf37e5f0`, with only PRD deployment enabled. Timeline reports PRD stage and AzureFunctionApp task succeeded; log22 lines63–69 identify `fn-flex-sovops-m6-prd-sea`, production slot. Overall build is partiallySucceeded, not universally green; the test stage is skipped.
- Executed the actual production handler initializer in isolation with an allowed-user guard and valid `{"dryRun":true,"pageSize":1}`. It parses the body once and returns exactly `{status:400,jsonBody:"Bad request"}`. No external requests, Cosmos access or business writes. This is router proof, not live authentication or database certification.

Smallest repair: restore the existing helper import and guarded `notification-category-backfill` dispatch before generic body parsing, preserving the newer APFS routes and monitoring authorization. Do not replace the whole utility file with an older version. Deploy the corrected Functions artifact, then verify an explicitly scoped dry-run before separately authorized execution. Changing page size or retrying cannot repair a missing route. No source fix, PR, deployment or live backfill was performed for this investigation. Related contract: [[M6 Notification Tabs and Read State Technical Design]].

### Authorized focused production backport

User requests a PR from the DEV implementation into `prd`. Fresh DEV/PRD comparison confirms identical migration helpers, so the accepted design restores only the DEV helper import and dedicated dispatch after the existing production authorization guard. A whole-file replacement would overwrite newer APFS routes and monitoring cleanup authorization and is rejected. No signature, schema, migration algorithm, partition, ETag or category-priority change is needed.

Branch `fix/notification-category-backfill-prd` starts from production `bf37e5f0` in an isolated worktree. The existing endpoint regression suite was entirely skipped, and its shared mock setup was commented out. Restoring that setup and enabling the existing nine behavioral cases yields four failures and five passes before the source fix: default preview and partial execution return400 instead of200, malformed JSON escapes, and storage outages return400 instead of500. The existing helper and callers are retained. No live backfill is authorized by this PR request.

### Verified focused backport

The restored dispatch is an exact AST-extracted text match to DEV `82eef72cca5ffd482c92cfec6f77bb0cf18cf00f`. The source diff adds only the existing helper import and operation branch, after the unchanged production authorization check. Boundary Discipline keeps parsing/error mapping at the HTTP boundary and reuses the existing migration helper unchanged. The source adds no application comments, options or abstractions.

- Re-enabled nine existing endpoint cases. The failing-before regression is committed as `6818973`; no tests are added just to assert forwarding.
- Focused backfill/helper/authorization run:47 passed,2 existing skips. All internal-dev utility suites plus migration helper:35 suites,271 passed,2 existing skips. Node syntax, scoped ESLint and source/test Prettier checks pass.
- Full suite:3493 passed,21 skipped,1 failed. Initially the disposable worktree lacked its required sibling `m6-reference` checkout. With the sibling checked out from `origin/prd`, the remaining failure is the existing UCSR notification-copy assertion in `m3ProjectDataService.test.js`: expected app metadata omits the real `category: "FYA"`. The same targeted assertion fails identically in an untouched Functions `origin/prd` worktree with the same reference checkout. It is not changed or hidden in this backfill PR; no full-suite-green claim.
- Nine real loopback HTTP scenarios exercise the actual handler, migration, notification, date and concurrency source with synthetic authorization and stateful isolated storage. Default preview returns200/one planned/zero writes; fixture-only execution preserves read state and timestamps; repeat execution adds no writes; unauthorized403 precedes parsing/scanning; malformed JSON/options/cursor400; outage500; unknown operation retains400/Bad request. No cloud requests or live writes. The initial Bun worktree import could not resolve dayjs; the passing replay evaluates the actual self-contained date parser declaration instead of replacing date behavior.
- The existing utility guide documents production availability, guarded operation, scoped dry-run, continuation and explicit execution. No frontend, worker, migration algorithm, dependency or pipeline changes. The loopback server is closed. Production remains on the broken artifact until a separately authorized merge/deploy.

### Production hotfix PR113377 published

Created [PR113377](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/113377), `fix/notification-category-backfill-prd` → `prd`, source `bb7d8ce2b2d47a23bf173c7ac26afc13418665c3`. Regression-first commit `6818973` precedes the restoration. Normal commits and non-force push succeeded.

Azure readback confirms Active/non-draft state, successful merge preview against `bf37e5f0`, work item1558449, and exactly three files: dispatcher, its existing regression suite, and `REAME.UTILS.md`. The published Markdown description includes full verification and the independently reproduced inherited UCSR failure. PR policy evaluations and merge-ref build queries are empty at publication; no remote CI-green claim. Auto-complete is not configured. No merge, deployment or live backfill.
