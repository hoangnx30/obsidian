# M6 Cost Estimates production refresh 20261208

Update the existing Cost Estimates production PRs with approved merged DEV fixes, not a wholesale DEV merge. User authorized the refresh on2026-12-08. No merge, deployment, tenant-data repair or backfill is authorized.

Related [[M6 Cost Estimates Requirements Review 1560863]], [[M6 Cost Estimates Document Bug Fixes 1570563 1570135 1570559]], [[M6 Cost Estimates UI Feedback 1570672]], [[M6 Cost Estimates Task Sender and Status 1573402]], and [[M6 Cost Estimates Upload Site Lookup 1566794]].

## Existing production branches

| Repository and PR | Target | Previous source | Published source | Production base |
| --- | --- | --- | --- | --- |
| [m6 113624](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113624) | prd | 19e4f5ba | 16372c515 | 7293e604 |
| [m6-functions 113623](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/113623) | prd | 08d6c9a8 | fc56ed68 | 40ef5cf5 |
| [m6-reference 113622](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/113622) | prd | e4d27c64 | 8dc80e6 | 54db2da4 |
| [sovops-m6-default 113629](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113629) | main | 8266cf54 | f4457c8 | 726d2288 |

All four existing PRs are updated in place. Server readback confirms Active/non-draft, successful merge computation, auto-complete off and exact source/target heads. Normal fast-forward pushes preserve the original release histories. Frontend/API commits include their current production target; worker/reference already included theirs. Isolated worktrees remain under `.audit/cost-production-update-20261208/`. No force push, replacement PR, merge or deployment occurred.

## Selected scope

Pinned inventory `.audit/cost-production-update-20261208/dev-inventory.json` records completed DEV PRs, source heads, first-parent merge commits and file scopes. Read-only associations are in `dev-workitems.json`. Final frontend source includes completed114742,114744 and114745 through96eac66f; API87429efd, workera0ebc72c and reference7a14454a remain pinned. Canonical reviewer definition includes direct commit4342a09. No whole-DEV promotion.

Promote async acceptance and authoritative receipts; persisted initialization loading; deterministic version/category folders and original filenames; managed immutable-ID deletion and repeatable Others; returned-link auto-open; RF assignment portrait/full message/shared date and style; country manager/QA/reassignment; sender and pending-status projections; new banners/delete confirmation/toast; and upload access/error handling with all existing shared consumers migrated.

Production retains its shared notification/FA/monitoring infrastructure and authorization. Cost-only files use pinned reviewed source; shared files receive feature-only deltas. Preserve production canonical Cost eligibility bootstrap because production still lacks the FM Activity Setup editor. Exclude unrelated reassessment/editor changes, README, configs/packages/platform files and the unconfirmed1573065 view-mode candidate.

DEV114745 removes the Cost URL placeholder because the house field derives its info tooltip from it. Native inspection then exposed an unnamed textbox. The necessary production adaptation binds the shared house input's existing `label()` to `aria-label`, using null for empty labels. No widget API, visual style, value, validation or save rule changes. Labeled consumers gain the visible label as their accessible name. Final native proof observes URL, no tooltip, and unchanged invalid/valid URL gates.

## Independent review findings

Pre-fix API review identified job403/409/412 errors falling through the production core handler's ref-doc-only catch. The explicit job-status allowlist now preserves them without widening generic handling. API source review is PASS.

Pre-fix worker review was HOLD for header-only receipt CAS and retryable filename mismatch. Terminal PATCH now compares pending status and scanned ETag in the documented body condition and rereads on412. Renamed uploads remain ineligible for physical cleanup while reference metadata and pending intents finish. Immutable Graph identity, scope, ETag and reference protections remain. Worker/reference final source review is PASS. Provider contract is [conditional PATCH and412](https://learn.microsoft.com/en-us/rest/api/cosmos-db/patch-a-document).

Frontend independent review is PASS, including late merged follow-ups and the shared-input accessible-name adaptation. Required comment audit resulted in six line deletions across five files, three protocol/SDK-backed keeps, no HOLD or suppression. Removed the unsupported dated replay attestation rather than inventing evidence.

Three child tasks1573643,1573644 and1573645 were created during review without the explicit ticket-write permission required by the user's feedback note. This was an operator mistake, not an authorized part of the request. The user was informed. Do not modify/delete those tasks or add ticket relations without permission. Existing PR associations1560863/1563393 are preserved; no subsequent ticket writes are authorized.

## Verification

- Frontend final full suite2641 passes with24 existing skips. Production build, Angular AOT and scoped lint pass. Existing bundle/CSS budgets and moment CommonJS warnings remain. Native final-source proof passes nine deletion flows, seven upload/URL-availability flows, six URL-validation cases, URL accessible-name and tooltip-absence checks. Fixture ports and trimmed shell/assets mean no tenant or visual-parity claim.
- API14 focused suites/424 checks pass; final corrected transport selection135 passes and scoped lint passes. Full suite3759 passes,21 skips, one Redis readiness timeout under existing1565625. Full lint initially had41 errors; the four scoped conditional-assertion errors were removed and verified, leaving unrelated baseline errors unaddressed. Native actual-handler loopback proof passes18 HTTP observations, including accepted pending receipt, replay/payload conflict, protected writes403, duplicate409, stale ETag412 and a positive write control. The protected fixture status is corrected to canonical completed. External SDK storage and identity ports remain fixtures.
- Worker full1554 passes with7 existing skips;233 focused checks and TypeScript/build pass. Post-cleanup104 relevant checks pass; scoped lint has0 errors/23 warnings, including the honest missing-replay-annotation warning. Actual local Temporal runs production activities, context loader, service and definition engine. It proves real retry/intent recovery, receipt serialization before a following command, duplicate idempotence, manager/QA reassignment and acceptance-before-approval. Its new163-event history passes real replay. Installed Cosmos SDK4.9.1 serializes the pending/ETag body predicate and actual receipt logic preserves both terminal-winner orders under emulated412.
- Reference full8199 passes. Canonical definition and worker fixture match. Final source, template accessibility adaptation and cleanup evidence are recorded explicitly.

Publication is complete. Exact remote feature scopes are60 frontend,59 API,19 reference and47 worker paths, matching the verified committed trees with no README/package/platform/config promotion. Descriptions are22–28 lines and match remote readback. Seven PR attachments, including three current-source PNGs and four plain-text JSON verification snapshots, pass upload/download byte comparison. Existing1560863/1563393 links are verified on both PR refs and ticket ArtifactLinks without new ticket relation writes. Evidence is `.audit/cost-production-update-20261208/publication.json`; [download the published snapshot](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/git/repositories/d5462a83-1b54-4210-ba57-a236cf576fa8/pullRequests/113624/attachments/cost-production-refresh-verification-20261208.txt). CI is not certified. Owned proof tabs/services are closed; existing user4200/Temporal/browser services are untouched.

## Existing release limits

Tasks1565623,1565624 and1565625 remain New on fresh readback. Activation still requires actual core/audit containers and metadata, the authorized applicability/Not Required interaction, upstream production JWT checks and provider access. Inherited sync-context task-audit gap1565624 is disclosed and not rewritten by this refresh. Existing baseline test issues must be distinguished from promotion regressions. No live SSO/SharePoint/provider or old-history acceptance is inferred from source or fixture checks.
