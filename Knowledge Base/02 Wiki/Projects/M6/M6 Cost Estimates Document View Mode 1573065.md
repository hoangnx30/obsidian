# M6 Cost Estimates Document View Mode 1573065

Related [[M6 Cost Estimates Requirements Review 1560863]], [[M6 Cost Estimates Document Bug Fixes 1570563 1570135 1570559]] and [[M6 Browser SSO Persistent Profile]].

## Goal and observed failure

[Bug1573065](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1573065) reports REG uploaded Word, Excel and PowerPoint files can be edited and saved directly. Expected opening is view-only, with updates uploaded as new versions. Ticket screenshot shows Word in Editing mode.

## Cause and local correction

`m6/src/app/shared/utils/sharepoint.ts#getSharePointPreviewUrl` sets only `web=1`. An existing Office `action=default` or `action=edit` survives; absent action leaves the provider default. The only production caller is `CostEstimatesService.documentRows` for uploaded documents. External links and stored document links are unaffected.

The isolated candidate adds `action=view` through URLSearchParams in that helper, preserving `web=1`, sourcedoc, filename and fragment. No upload, workflow, persistence or SharePoint ACL changes. Branch `fix/cost-documents-readonly-1573065`, worktree `.audit/cost-readonly-1573065/m6`. The original dirty `m6/` checkout is untouched.

Microsoft documents [action=view for read-only Office viewing](https://learn.microsoft.com/en-us/sharepoint/dev/embedded/build/open-office-files). This is a launch-mode setting, not permission revocation. Existing edit rights can still matter. Do not treat it as proven enforcement against switching to Edit or direct SharePoint editing.

The [Graph driveItem preview API](https://learn.microsoft.com/en-us/graph/api/driveitem-preview?view=graph-rest-1.0) also cautions that previews execute with the caller's permissions. Adding an asynchronous preview API with a write-capable identity would not establish a read-only authorization boundary.

## Verification and outstanding gate

- Before candidate change, focused ChromeHeadless suite reports `3 FAILED, 87 SUCCESS`. The new assertions observe edit/default/missing actions rather than view.
- After candidate change, shared URL and Cost Estimates service suites report `TOTAL: 111 SUCCESS`.
- Retained PDF browser preview, Office identity and external-link checks pass locally.
- Authenticated REG page loaded after user login. Its actual Word and Excel links retain `action=default&web=1`, confirming the live launch-mode mechanism. Both the original Word URL and candidate `action=view` URL reach SharePoint AccessDenied/403 for the current identity. The user confirms they have no SharePoint access. Office read-only selector behavior and ability to switch back to Edit remain unverified; this is an authorization prerequisite, not an M6 SSO failure. The ticket is not yet certified resolved.
- No commit, PR, deployment, original-document edit or ACL change performed. The authorized ticket comment below is the only ticket write.

## Permission-gap comment on 2026-12-08

At the user's request, posted [comment20431888 version1](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/workItems/1573065/comments/20431888) and tagged Gladys Bautista. A separate list-comments readback confirms the saved text and a parsed Person mention targeting her verified identity.

The comment presents preventing original-file edits as the user's current interpretation, awaiting BA confirmation, rather than claiming a newly approved requirement. It distinguishes action=view from permission enforcement, records the current account's SharePoint403 and lack of permission-management access, and asks Gladys to coordinate the site owner/admin or an appropriately authorized service identity. Required restrictions must preserve the M6 upload/new-version flow. The bug is not claimed resolved; no ticket state or assignment changed.
