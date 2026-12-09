# M6 Ruth Production Notification Visibility 2026-12-01

## Finding

The inspected production code does not lack the loading or display behavior needed for Ruth's existing notifications. Production stores 11 nondeleted notification records addressed to `b3ab3a1d-1d66-4136-854b-8fb31e1621ab`. The deployed UI renders all 11 in a browser response replay. The cause of Ruth's own reported empty session remains unconfirmed because the available SSO session belongs to the internal operator, not Ruth.

Related: [[M6 Notification Tabs and Read State Ticket 1558449]], [[M6 Notification Tabs and Read State Technical Design]], [[M6 Inactive Task Notifications Ticket 1526724]], [[M6 Regional Focal Resolution]].

## Scope and source

User asks whether production is missing code and explicitly requests the already signed-in Chrome for Testing session. Investigation is read-only. No code fix, PR, deployment, notification read-state update or backfill is authorized or performed.

| Package | Inspected production revision | Deployment evidence |
| --- | --- | --- |
| Frontend m6 prd | `da5cf5e92fbcb0618225e6d0ab8d1b7d9981b83c` | [457226](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=457226), PRD stage succeeded, overall partiallySucceeded from SAST issues |
| Functions prd | `78b6faae11952df6dd75ac6a9c9e97de1c67f4f9` | [458002](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=458002), PRD/build succeeded, test stage skipped |
| Worker production candidate | `726d2288159fa09d5498f6ae98c36f1cf834759b` | [457225](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_build/results?buildId=457225), PRD=true; no new container-image inspection in this investigation |

Fresh comparison refs include frontend dev `5e9f21e343f96d190622d7b43f158a2467bea39c`, Functions dev `4a1583f7de61519d3dd001cb46a6fbf59495aeaf`, and worker dev `f6ff7f64c5e89dfd5eec7d40d151caa82604a6e8`. Worker origin/main advanced after the isolated production-candidate snapshot; do not confuse its newer ref with the inspected/deployed candidate.

## Actual production data

The existing captured production user directory identifies the supplied ID as Ruth S. Farrant. An authenticated, recipient-filtered GET through the existing generic workflow read endpoint returns HTTP200 and 11 records. The query is `to eq 'b3ab3a1d-1d66-4136-854b-8fb31e1621ab'`; no unscoped notification query is made.

All 11 have category FYA and title `FYA | APFS Deferment Submitted for Approval`. All have an exact matching `to` and no deleted flag. Their `seen` field is absent, which current client merge logic treats as unread. They cover 7 distinct projects. Preserved createdDate spans 2026-09-18 through 2026-11-19. Their later Cosmos timestamps do not establish new notification creation dates.

Examples include projects E-059002-001, E-055049-001 and E-057245-001. No original notification payload, bearer or function-key value is stored in this note.

## Source behavior and comparison

- Frontend `src/app/layout/notification/services/notification.service.ts:119–157` loads the effective recipient's feed and rejects stale responses.
- `isEligible` at242–245 requires an ID, exact `to` match and `deleted !== true`. It does not require category or active task status.
- Category All includes every eligible record. FYA and FYI use exact category equality. The global header/panel are outside the route outlet, so `/projects` does not suppress the panel by role or project.
- `src/app/layout/notification/notification.component.ts:36–40` applies only the selected category and optional unread filter.
- Functions `src/functions/notification/getUserNotifications.js:16–35` rejects mismatched path/authenticated IDs, then selects `c.to = @id` with the shared nondeleted condition. It applies no category, task-status or age filter. This file is unchanged between the inspected prd and dev refs.
- Functions specialized recipient resolver is unchanged between prd and dev. APFS worker recipient resolver, notification activity and app template have no diff between candidate726d2288 and the inspected dev ref.
- Frontend differences concern APFS pre-closing click/read handling and reassessment destinations, not omission of these 11 APFS rows. Functions legacy workflow difference concerns reassessment URL construction.

The scout identified differences between Functions and worker recipient implementations, including qaId fallback and legacy regional-focal handling. Those differences are not established as missing prd-versus-dev changes or causes of this case. Do not promote them as the diagnosis.

## Chrome for Testing proof

Connected to the already signed-in headed Chrome for Testing instance. Its SSO user is the internal operator `3a3dacc6-527d-4f7d-8c6f-095147d0b8e9`, not Ruth. The operator's own production feed returns zero notifications. That is not evidence about Ruth's feed.

A separate owned tab loads the actual deployed `https://fm.sovops.adb.org/projects` application. Network interception replaces only the operator's GET notification response with copies of Ruth's 11 records, remapping only `to` to the current operator for this client-side replay. No Ruth JWT, impersonation header, auth bypass, production record change or notification click is used. Business writes are blocked during replay.

| View | Rendered rows |
| --- | --- |
| All | 11 |
| FYA | 11 |
| FYI | 0 |
| All with Unread enabled | 11 |

The drawer is confirmed visible, not merely present in hidden DOM. A screenshot is visually inspected. No page errors or attempted blocked business writes are observed during replay. FYI displays `No notifications.` as expected for a dataset containing only FYA. This proves current deployed UI compatibility with the captured record shapes, not Ruth's real authenticated request.

## Ruth-specific request telemetry

Seven-day App Insights query for `/user/b3ab3a1d-1d66-4136-854b-8fb31e1621ab/notifications` returns two completed requests:

- 2026-11-27T07:41:27.948894Z, HTTP200, operation `579104c7e865c80287f121f7b8a1ce1b`.
- 2026-11-25T07:36:05.8172588Z, HTTP200, operation `78ba76c9a6f5a02226fe9797a0f9342d`.

No exception joins to those operations. These historical200s do not prove a current request from Ruth returns the same 11 records. No newer Ruth-specific request is present in the returned window. Cosmos public network access is disabled, so no direct data-plane workaround or network/security change is attempted.

## Remaining boundary and recommendation

Do not patch recipient, category or legacy visibility logic on these data. Existing notifications already satisfy the current contract and render successfully. A fresh request from Ruth's actual session must distinguish an empty/wrong-recipient API response, an auth/transport failure, a stale client bundle, or FYI being selected. FYI selection is an observed way to obtain an empty panel from this dataset, not an established explanation of Ruth's report.

Needed artifact is Ruth's notification GET URL/status/response plus selected tab and client error, or access to her already authenticated browser session. Do not request credentials or forge her identity. No unit tests or builds are added/run for this read-only investigation. Original user checkouts and unrelated sessions are preserved.
