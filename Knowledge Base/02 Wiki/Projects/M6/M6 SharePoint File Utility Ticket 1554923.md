# M6 SharePoint File Utility Ticket 1554923

## Status and intent

Dev PRs111670/111671 and PRD PRs111778/111779 are Completed. The user corrected the Temporal release target to `main`; new worker PR111796 is Active/non-draft, six code/test files with no README. Functions remains on `prd`. The earlier worker `prd` merge was not reverted. No merge or deployment of the new main PR, or live file repair, was performed by this work.

[Ticket 1554923](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1554923) revision 7 and both comments were retrieved read-only through Azure CLI after the MCP request timed out. The incident requests replacing an incorrect transmittal letter with the correct APFS acceptance letter for `E-045371-007`. The linked production monitoring record is `e95376cc-3e57-447b-a4b5-b7ca50664b71`. Attachments include `L3662_2026 APFS Acceptance Letter.pdf` (316,193 bytes) and a screenshot. Attachment contents and the current production SharePoint target were not inspected.

## Agreed scope and implementation

The user accepted exact destination replacement, explicitly deferred Blob cleanup, requested happy-path-only ad-hoc implementation, confirmed JWT signatures are checked at the API Gateway, approved existing nonproduction debug-project behavior, and requested synchronous waiting. “Defer deletion” was interpreted and disclosed as deferring Blob cleanup; the original SharePoint file-delete operation remains supported.

- E2E **Utils → SharePoint Files** submits multipart fields `operation`, `projectNumber`, `folderPath`, exact destination `fileName`, and `file` for uploads. The local source filename does not select the destination.
- Functions `POST /api/utils/sharepoint-file-operation` preserves the existing internal developer guard and function key. It dispatches multipart before the shared JSON parser; no authentication redesign.
- Upload stages bytes at `/sovops/fm-docs/v1/apfs/{projectNumber}/temp/sharepoint-utils/{operationId}/{encodedFileName}`, then starts `sharepointFileOperation`. Delete stages/downloads no Blob.
- Worker activity directly PUTs content to the exact destination (no delete-first), preserving MIME, or resolves and deletes an exact file item ID. Folder deletion is rejected. No document-reference, monitoring, notification or business-workflow repair.
- Temporary blobs are deliberately retained. No lifecycle policy, cleanup retries, operation locks, cross-request deduplication, or recovery framework was added. Each submission gets its own operation ID; the activity makes one attempt with a two-minute timeout.
- Workflow input/results contain metadata only. Download and upload occur inside one activity.

## Existing APFS/AEFS destination mapping

- DEV/TST/local: debug DEV site `prj_{SP_DEBUG_PROJECT_NUMBER}_dev` (default `prj_57077-001_dev`), library `Projects`, path `{projectNumber}/Financial Management/{folderPath}/{fileName}`.
- REG: actual normalized project site `prj_{project}_reg`; PRD/FIX: actual normalized project site `prj_{project}`. Financial Management/FM library; no project-number or Financial Management folder prefix inside that library.
- APFS files use `Administration/APFS_REV/APFS`; AEFS files use `Administration/AEFS_Rev/AEFS`. Their acceptance/rejection letters use the corresponding `EAIA_Comms` folder.
- Worker shared `buildSharePointFilePath` owns the prefix; existing `buildUploadFilePath` delegates to it without changing feature/legacy-PPRA behavior. The new utility does not reuse the old upload helper's hardcoded DOCX MIME.


## Synchronous completion and code anchors

- Backend: `m6-functions/src/utils/internal/sharepointFileOperation.js`, dispatcher `src/functions/internal-dev/utils.js`, mapping/time limit in `src/services/temporalService.js`.
- UI: `internal/e2e-app/app/routes/utils.tsx` and `routes/utils/sharepoint-file-operation.tsx`. Native confirmation includes environment/project/folder/exact filename; pending and actual result states are rendered.
- Worker: `sovops-m6-default/src/activities/sharepoint-file-operation.ts`, `src/workflows/sharepoint-file-operation.ts`, normal activity/workflow index exports, shared `src/utils/sharepoint.ts`.
- Functions waits on Temporal execution metadata for approximately 120 seconds, then reads the activity's small `core/job.result` by operation ID. This follows existing completion polling and avoids decoding worker-only encrypted results. Success includes actual site/path/Graph item ID/webUrl, workflow/run IDs and retained Blob URL. Failed workflows or missing persisted results do not produce success.
- No new job-progress framework or Redis cache was introduced; one successful result record is upserted. If HTTP waiting expires, the workflow may continue; inspect its ID before manually resubmitting.
- `APIM_URL` overrides the origin on both sides; PRD defaults to `https://apim.adb.org`, other environments to their prefixed APIM origin. Gateway signature validation is user-confirmed, not independently tested.


## Read-only remote endpoint investigation

- `m6-functions/src/functions/pubsub/topic-fm-docs-processing.js:218-226` already builds deeply nested APIM fm-docs paths and uploads JSON with `axios.put`, `Content-Type`, and `Bearer` from `getAPIMToken()`.
- The worker already has shared Graph/SharePoint utilities in `sovops-m6-default/src/utils/sharepoint.ts` and APIM file-transfer code in `src/activities/disbursement.ts`.
- A non-mutating unauthenticated `OPTIONS https://dev.apim.adb.org/sovops/fm-docs/v1/apfs` returned HTTP 404. This does not establish that upload is unsupported; OPTIONS may not be configured.
- A non-mutating unauthenticated GET to `/sovops/fm-docs/v1/apfs/E-045371-007/temp/sharepoint-utils-contract-probe/nonexistent.txt` returned HTTP 401. This does not prove authenticated GET, PUT, DELETE, or backend Blob access works.
- `az resource list --resource-type Microsoft.ApiManagement/service` returned no resources in the selected subscription. APIM policy and authenticated Blob DELETE were not inspected; neither blocks the approved implementation because cleanup is explicitly deferred.
- No remote PUT/DELETE was attempted. Existing GET/PUT source patterns were reused; deployed service access remains unverified.
- [Microsoft Graph upload/replace documentation](https://learn.microsoft.com/en-us/graph/api/driveitem-put-content?view=graph-rest-1.0), read during this review, documents `PUT /drives/{drive-id}/items/{item-id}/content` for replacing an existing item's bytes, simple-upload support up to 250 MB, and a limitation: replacing a sensitivity-label-protected file is not supported with app-only authentication. The incident target's protection status is unknown; worker access alone does not prove it can replace that target. End-to-end upload limits may be lower than Graph's limit.

## Scope boundaries

One file per operation; upload/replace and file-only delete. No folder deletion, batch repair, workflow restart, automatic Audit Genie run, business-state changes, or implicit Cosmos reference updates. The tool itself does not resolve the incident until the correct production target and replacement bytes are verified.

## Verification — local only

- Final Functions PR candidate from dev63557bd: 264 passed suites, 3,484 passed tests; one suite/18 existing skips. Scoped ESLint passed; normal commit hooks passed. Inverting the completion predicate killed two focused tests, then restored code passed all five.
- Final worker PR candidate from dev6028210: 118 passed suites, 1,129 passed tests; four suites/12 existing skips. Build passed. Scoped lint: zero errors, four cancellation-signal advisories; no suppression. Normal commit hooks passed.
- E2E typecheck and production build passed. Toolchain warns Node22.14 is below React Router's required22.22 and that envFile is deprecated.
- Isolated real Temporal server/worker plus actual backend helper and activity: upload bytes, replace same item ID, exact destination independent of local filename, PDF MIME, delete without Blob staging and deliberately retained blobs all passed. Graph/Blob used local HTTP substitutes and Cosmos an in-memory boundary substitute, not remote services.
- Initial actual E2E browser flow exercised multipart upload through the backend/Temporal chain, synchronous rendered results, delete with no file selector, and confirmation dismissal without submission. Five completed local operations; zero remaining fake SharePoint files, three retained fake blobs, zero Blob DELETE requests.
- Browser had no recorded page errors. Desktop screenshot and390px layout checked; no horizontal overflow at390px. Dedicated browser/runtime services and throwaway scripts were removed after verification.
- Backend/E2E README and utility documentation retained; worker README update removed at the user's request on2026-11-18. No permanent UI tests added.
- Final PR-code smoke after shared-helper consolidation: three real isolated Temporal executions through the actual Functions helper and worker activity; encoded missing-folder creation, replacement bytes/MIME and same item ID, delete, two retained Blob objects and zero Blob DELETE calls passed against local external-service substitutes.

## Dev pull requests

- [Functions/E2E PR111670](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111670): `fix/1554923-sharepoint-file-utils` → `dev`; commit `81ebc6dc3094978c0386393a2147ed86479ddce4`, exactly eight changed files.
- [Temporal worker PR111671](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/111671): same source branch name → `dev`; original implementation `bfe7fb0697903c235dc34bc0a5b2d5bc8e787872`, latest source `5289ff5802266d4df2bca258202ed4b01ded47c5`; exactly six code/test files after removing README changes.
- Initially read back Active/non-draft with ticket1554923 and no auto-complete; on2026-11-18 both dev PRs read back Completed. Markdown descriptions cross-link the companion PR; Functions PR embeds the verified local upload-result screenshot (attachment `70db0af6-dd37-4b57-ac6c-5d6fa48956f5`).
- Original checkouts and unrelated work were preserved. One Functions import conflict with newer dev was resolved additively. Standards/spec reviews approved after moving duplicate encoded-folder logic into canonical SharePoint utils. Deploy the worker before using the Functions/E2E operation; deploy both.
- 2026-11-18: Removed the eight-line worker README addition from the PR and original checkout. Published follow-up `5289ff5` through normal hooks; remote PR readback confirms no `/README.md` and six remaining code/test files. No runtime source changed, so tests/build were not rerun for this documentation-only correction.

## PRD pull requests — 2026-11-18

- [Functions/E2E PR111778](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111778): `fix/1554923-sharepoint-file-utils-prd` → `prd`, base `bd9ce805`, commit `073211e216416e6b3f93b6ffa1f41e61524f3d5a`; exactly eight scoped files from devPR111670.
- [Temporal worker PR111779](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/111779): same branch name → `prd`, base `9d4dafb`, commit `ee491dc355177962448df232c22deb7ba84400f0`; exactly six code/test files from devPR111671, no README.
- Initially read back Active/non-draft with clean merge status, exact file sets, ticket1554923, companion links and no auto-complete; before the subsequent target correction both PRs read back Completed into `prd`. Functions PR embeds the PRD-candidate local screenshot (attachment `10e7d23f-47d0-4290-82f1-c5822dc12547`). Both standard/spec reviews approved; normal commit hooks passed. The sole UI conflict retained all PRD labels while adding SharePoint labels.
- Functions full suite:248 suites/3,076 tests pass,18 existing skips; scoped ESLint passes. E2E typecheck/build passes with existing Node22.14/React Router22.22/envFile warnings.
- **Worker full suite is not green:**899 pass,1 fail,12 skip (101 passed suites,1 failed,4 skipped). `src/__tests__/activities/fm-review-manager.test.ts:304` expects missing qaId but receives `new-reviewer`. The test and `src/activities/fm-review-manager.ts` are byte-identical to the PRD base: blob hashes `5aec62e3ad0b32877301a54e9035a39d04d06709` and `c3daa67cc842a8250a0aa6ec781a7b53f1667d17`. The activity imports only activity logging and Cosmos, not SharePoint. No unrelated fix, test skip, re-pin or rerun was made. This failure is explicitly disclosed in both PR descriptions. Worker build passes; scoped lint has zero errors/four cancellation advisories.
- Real isolated Temporal smoke and actual PRD-candidate browser action under `APP_ENVIRONMENT=prd` prove site `prj_45371-007`, no debug prefix, encoded folder creation, binary/MIME and same-item replacement, delete, synchronous results and confirmation cancellation. Five completed fake-service operations, zero remaining fake SharePoint files, three retained fake Blob objects, zero Blob DELETE requests, no browser page errors. Graph/Blob used local HTTP substitutes and Cosmos in-memory; no deployed service proof or live mutation.
- Isolated worktrees preserve other branches and unrelated changes. Owned smoke services/browser and throwaway files removed. Deploy the worker before using the companion endpoint; both packages are required. Blob cleanup remains deferred.

## Temporal target corrected to main — 2026-11-18

- User correction: Temporal worker release PR must target `main`; Functions remains `prd`. Worker PR111779 was already Completed into `prd` (`cc2a86daff75fe95a6d9042e18149157dab949f0`) and cannot be retargeted. No automatic revert or reopening was attempted.
- [Corrected worker PR111796](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/111796): fresh `fix/1554923-sharepoint-file-utils-main` → `main`, base `335265f6`, source commit `f03960d65b29374d64601fb040d58ce1758d9964`. Scoped six-file patch only; no README, unrelated PRD commits, dependencies or platform changes.
- Remote readback verifies Active/non-draft, targetmain, six exact code/test files, ticket1554923 association, clean merge status and no auto-complete. The main PR links to Functions111778 and explains the historical completed workerprd PR.
- Main candidate full suite:110 suites/1,037 tests pass,3 suites/7 existing tests skipped. Build passes; scoped lint zero errors/four cancellation advisories. Normal commit hooks pass. The earlier PRD FM Review Manager failure is not a failure of this main candidate.
- Three real isolated Temporal executions run the actual main workflow/activity with local HTTP Graph/Blob and in-memory Cosmos substitutes. Production site `prj_45371-007`, no debug prefix, binary/PDF MIME preservation, same-item replacement, file delete, result persistence and zero Blob DELETE calls pass. No remote service/file mutation or deployed-environment proof.
- Functions111778 independently read back Completed with targetprd and source073211e2 unchanged. Azure DevOps rejects editing its completed description with TF401181; instead added informational Closed thread638324 linking the corrected main PR and documenting that the earlier workerprd merge remains. No Functions code or target changed.
- Owned smoke server and throwaway files removed. New main PR is not merged or deployed by this work.




## Production HTTP 500 diagnosis — 2026-12-02

Read-only App Insights investigation confirms five `POST /api/utils/sharepoint-file-operation` failures between `04:51:54.6549074Z` and `04:58:02.4397144Z`, or 11:51–11:58 Vietnam time. Every correlated exception reports `No number after minus sign in JSON at position 1 (line 1 column 2)` at `/home/site/wwwroot/src/functions/internal-dev/utils.js:290:16`. The latest operation ID is `f99bbc0c34759c327841e45033cff1f2`; invocation ID is `d95a3119-0e2e-482c-bf40-e9a507320c9f`.

The cause is missing dispatcher wiring, not an observed Graph or Temporal failure. The E2E caller builds `FormData` and deliberately removes JSON Content-Type so fetch supplies the multipart boundary. Production invokes `await request.json()` before dispatching this operation. Multipart starts with `--`, which the JSON parser rejects. The pinned dispatcher contains no `sharepoint-file-operation` branch or helper import.

[Production build 458002](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=458002) pins Functions source `78b6faae11952df6dd75ac6a9c9e97de1c67f4f9`. The PRD stage and AzureFunctionApp task succeeded on November 30; its test stage was skipped. The dispatcher retrieved from that exact commit matches the runtime stack's line 290. Subsequent history tracing identifies the earlier removal below.

Runtime proof executes the complete pinned dispatcher in an isolated Node VM with a real Fetch `Request`. Authentication is allowed by a local boundary substitute; unexpected project dependency calls throw. Multipart reproduces the exact production parser message and source line, with zero external dependency calls. A JSON `{}` control reaches the fallback `400 "Bad request"`. Final assertions exit 0. Changing Content-Type or resubmitting cannot repair the missing route. The installed Azure Functions package was unavailable in the current checkout, so this proof uses the Fetch request boundary rather than the Azure HttpRequest wrapper.

Required correction is to restore the existing `runSharepointFileOperation` import and guarded multipart dispatch using `await request.formData()`, before the generic `request.json()` call. Keep the existing internal developer guard and function key. Verify malformed input, valid multipart dispatch and unchanged JSON utilities before releasing. The helper and worker implementation already exist; no new upload protocol is needed.

These five invocations fail before Blob staging or starting the file-operation workflow. No production request was replayed, no file operation or configuration was changed, and no application source, PR or deployment was created. Worker deployment/readiness and actual SharePoint permissions remain unverified after this earlier failure is removed. Related operational context is [[M6 Operations and Testing]].

## Regression provenance — 2026-12-02 follow-up

The user confirms this operation previously worked. Git history identifies [commit a186c8e3](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/commit/a186c8e3240042532bb8f3b20a932ce59d361551), `implement #1545433 - apfs due date change`, as the direct removal. Git records Phu Truong as both author and committer. Its author timestamp is November 13, but its committer timestamp is November 26 at 16:23:50 Vietnam time. Do not use the old author date as the release date.

The exact `utils.js` diff removes the `runSharepointFileOperation` import and the complete `if (name === 'sharepoint-file-operation')` branch that called `await request.formData()`. It introduces the APFS pre-closing branches and leaves the generic JSON parser as the next applicable path.

[PR113213](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/113213), `Release/prd 26 nov v1`, carries that commit from `release/prd-26-nov-v1` into `prd`. Azure DevOps records Phu Truong as creator and completer. It completed November 27 at 13:22:36 Vietnam time with merge `bf37e5f0157161198f8b193633b161522b032bdf`. The retrieved discussion contains only the system completion notice, with no explanation for removing the SharePoint route. Attribution is to the recorded change, not evidence of intent or a particular conflict-resolution mechanism.

[Build457227](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=457227), requested for Phu Truong, deploys that exact merge to PRD. Its AzureFunctionApp task finishes successfully at 13:31:07 Vietnam time on November 27; the PRD stage finishes at 13:31:11. Its test stage is skipped. Later November 30 production source retains the defect.

Isolated runtime comparison executes the unchanged parent and removal-commit dispatchers with the same multipart Fetch request. The parent parses multipart and reaches the existing helper boundary; the removal commit throws the exact production JSON SyntaxError without reaching that helper. Both assertions pass with exit 0. Authentication and the file-operation helper use local boundary substitutes; no external service or production mutation occurs.

## Local restoration — 2026-12-02

At the user's request, restored the original helper import and multipart dispatch in `m6-functions/src/functions/internal-dev/utils.js` on the existing local `prd` checkout. The route remains after the existing developer authorization check and before shared JSON parsing. No helper, UI, Temporal worker, authentication rule, signature or request/response contract changed. Other untracked E2E files were left untouched.

Added `__test__/functions/internal-dev/utils.sharepointFileOperation.test.js` using real multipart Fetch requests and the real helper, with existing external-dependency mocks. Before the fix, three cases failed with the exact production JSON SyntaxError and two authorization cases passed. After restoration, all five pass. Focused route/helper/authorization/notification-backfill checks report 28 passed and two existing skipped tests across four suites. Final ESLint and Prettier checks pass.

A throwaway local HTTP smoke uses the actual Azure `HttpRequest`, restored dispatcher and real file-operation helper. It verifies binary upload bytes, encoded destination and PDF MIME, delete without Blob staging, unsafe filename 400, authorization-denied 401/403, failed workflow 500 and an existing JSON `getIp` request. Blob staging reaches a loopback HTTP server; authentication, Temporal and Cosmos use explicit local boundary substitutes. The smoke exits 0 and closes its server. No production operation or external Graph request occurs.

The full backend run is not green: 264 suites pass, two fail and one is skipped; 3,508 tests pass, two fail and 21 are skipped. `__test__/services/m3ProjectDataService.test.js` expects a notification object without the returned `category: FYA`. `src/utils/redis.test.js` times out after 5,000 ms in its not-ready-client case. Neither file was modified for this fix; no baseline rerun or unrelated test change was made.

Updated the existing `REAME.UTILS.md` with the multipart-parser failure signature and dispatch ordering. No commit, PR, push or deployment was requested or performed. Local routing recovery is verified; production remains unchanged and full remote SharePoint/worker readiness is not claimed.

## Restoration PR published — 2026-12-02

Created [Functions PR113839](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/113839), `fix(utils): restore SharePoint multipart dispatch (#1554923)`, from `fix/1554923-restore-sharepoint-dispatch-prd` to `prd`. The isolated branch starts at freshly fetched production base `78b6faae11952df6dd75ac6a9c9e97de1c67f4f9` and publishes commit `a8ac4e4c0ccf6d2638b6e18160d7f8068ce90129`.

Remote PR readback confirms Active, non-draft, target `prd`, successful merge calculation, linked work item1554923 and no auto-complete identity. Exactly three changed files are `src/functions/internal-dev/utils.js`, `__test__/functions/internal-dev/utils.sharepointFileOperation.test.js` and `REAME.UTILS.md`. The original checkout, its unrelated untracked E2E files and its local repair edits are preserved.

The isolated PR candidate repeats the 28-passed/two-skipped focused suite, ESLint, Prettier and actual HTTP/Azure HttpRequest/handler/helper smoke successfully. Its Markdown description discloses the earlier full-suite result of 3,508 passed/two failed/21 skipped and the local external-service substitutes. Commit and push completed without bypass flags. CI results and reviewer approval are not claimed. No merge, auto-complete, deployment or production file mutation.

## Link-only download operation — 2026-12-02

Added `download` to the existing Utils operation, API helper, worker activity and E2E selector. The multipart request needs only `operation=download` and `sharepointUrl`. The API and activity validate an absolute HTTPS link on `asiandevbank.sharepoint.com` without embedded credentials. Upload/delete contracts and the existing guarded multipart dispatcher remain unchanged.

The activity reuses `resolveDriveItemFromUrl`, fetches Graph file metadata, rejects folders, downloads the content and stages it through APIM at `/sovops/fm-docs/v1/apfs/sharepoint-utils/temp/{operationId}/{encodedFileName}`. Graph owns the filename and MIME type. Download follows the linked site, not project/debug-site mapping, and does not require a project number.

Temporal results and `core/job.result` contain metadata and `sourcePath`, never binary content. After completion, Functions validates the exact operation-scoped staged path, fetches its bytes and adds `download: { contentBase64, contentType }` only to the HTTP response. E2E displays **Save {filename}**, decodes the bytes into a Blob and saves the actual file. Staged download blobs are retained under the existing deferred-cleanup policy. Files are buffered in memory and returned as base64, not streamed.

Two implementation workers used separate repository worktrees after the parent fixed the shared input/result contract. The parent integrated both patches without touching unrelated local edits. The initial worker fixture annotation failed TypeScript narrowing inside a closure; changing it to `satisfies SharePointFileOperationInput` fixed the test fixture without changing production behavior.

Verification passed with 79 focused worker/shared-SharePoint tests, 35 Functions helper/dispatcher tests and four E2E logic tests. Worker compilation and E2E production build passed. Scoped formatting and Functions ESLint passed; worker ESLint has zero errors and seven cancellation-signal advisories. E2E full typecheck is blocked by existing unrelated untracked `operation-artifacts.server.ts` and `operation-artifact.ts`, which reference absent `validateOperationsApiBaseUrl` and `operationsApiBaseUrl`. Those files were preserved. Node22.14 also produces the existing React Router22.22 minimum-version warning.

A real isolated local Temporal server executed the actual workflow, activity and Functions helper against loopback Graph/Blob and in-memory Cosmos/auth substitutes. The actual Utils browser action completed another execution, offered Save, and Chromium saved `Báo cáo # 2026.pdf`; its seven binary bytes matched the source exactly. No browser page errors were recorded. At390px width, only the link was required and the result had no horizontal overflow. Temporal history and persisted results contained no base64 field. Owned services, browser and temporary smoke scripts were removed afterward.

At the end of initial implementation, no live SharePoint request, deployment, commit, push or new PR had been performed for download. Publication followed below. The existing restoration PR113839 is a separate change. Deploy the updated worker and Functions before using download. Related [[M6 E2E App Shared Access Tokens]] and [[M6 Operations and Testing]].

## DEV download PRs published — 2026-12-02

Created two non-draft companion PRs targeting `dev` from isolated `feat/sharepoint-download-dev-20261202` branches:

- [Functions/E2E PR113875](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/113875), source `e2dcd8de6d37aba0e524664241faa46868e092f1` on DEV base `30b15d322f615c3f0a604d6ad0a6345fd59b0281`. Seven utility/API/UI/test/documentation files.
- [Worker PR113874](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113874), source `494f22651fa84397fcfeded8c111977bc25a8742` on DEV base `f0a7d5659d9e4146ed958802143280770821ec93`. Only the activity and its behavior tests; no worker README or Cost Estimates changes.

DEV already contains the guarded multipart dispatcher, so the separate PRD restoration, its route test and diagnostic documentation are excluded. Original checkout changes, unrelated untracked artifact files and Cost Estimates edits remain untouched.

Fresh PR candidates passed 30 Functions helper tests, 79 worker/shared-SharePoint tests and four E2E logic tests. Worker compilation, E2E full typecheck and production build passed. Unlike the original checkout, the isolated candidate contains none of the unrelated untracked artifact files that caused the earlier typecheck errors. Scoped Functions lint passed; worker lint retains seven cancellation-signal advisories and no errors. Node22.14/React Router22.22 and envFile warnings remain. Full suites were not rerun.

At opening, remote readback verified both PRs Active, non-draft, target `dev`, exact source revisions and seven/two-file scopes, successful merge previews and no auto-complete. The Markdown descriptions cross-link both PRs and disclose buffered/base64 transfer, retained Blob staging and local-only runtime proof. Commits and pushes used no bypass flags. Isolated publication worktrees were removed; remote source branches remain.

No CI-green, independent reviewer approval, live SharePoint access, merge or deployment is claimed. This request opened PRs only; it did not start CI babysitting.

## DEV and REG deployment completed — 2026-12-02

The user subsequently authorized deploying `dev` to DEV and REG. Remote reads showed both download PRs already Completed; the assistant did not merge them. Functions DEV was `f804ecbb82679ee4cf9391a204c74181b6f7486a` and worker DEV was `a5d1b8d1bd5b827a40eb90274746ba5596a22a55`. Both queued runs pinned these exact self versions and enabled only DEV/REG. No frontend, TST, SIT, UAT, FIX or PRD deployment was requested or performed in this run.

| Component | Pipeline run | DEV | REG |
| --- | --- | --- | --- |
| Functions | [459502](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=459502) | `dev` succeeded, OneDeploy `11ccb633-f0ce-432b-8933-257741e0a187` complete/active | `reg` succeeded, OneDeploy `a079d28c-deb4-40ba-bd45-12a48d750b2c` complete/active |
| Temporal worker | [459503](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_build/results?buildId=459503) | `deploy_to_dev` succeeded, ready revision `step-sovops-m6-dev-sea--0000443` | `deploy_to_reg` succeeded, ready revision `step-sovops-m6-reg-sea--0000522` |

Functions deployment tasks used `/home/runner/work/1/drop/459502.zip`. The Azure task reported success before OneDeploy had completed, so verification read each exact platform deployment ID. Both reached `status=4`, `complete=true`, `active=true`; platform logs confirmed package upload and FDM completion. The DEV platform deployment finished09:22:10Z and REG09:21:36Z. Both Function Apps report ARM stateRunning.

Functions overall result is succeeded, but its actual test/coverage commands were skipped by the existing `NODE|22 != node` condition. Both deployment tasks logged403 only for Application Insights `Annotations/write`; these did not block package deployment. Read-only deployment-status responses included complete JSON followed by an HTML Runtime Error page; raw and extracted records are preserved. No claim of clean business/API health is based on that response.

Worker actual Build result is partiallySucceeded because current Snyk OSS policy validation reports108 high and6 critical findings and is marked succeededWithIssues. The deployment stages still succeeded without gate changes. Pipeline unit tests passed1,525 tests with12 skipped and126 suites passed/four skipped. Token replacement warned about missing `DOCKER_FILE_NAME` and `LANGUAGE`; deployment tasks succeeded.

Independent final ARM checks verified image `acrripsovopssea.azurecr.io/v1.0/sovops/workflow/m6/default:459503-20261202-01` on both workers, matching latest/ready revisions, provisioningSucceeded and runningRunning. The worker verifier additionally observed active, Healthy/Provisioned revisions with one replica. Build push logs record digest `sha256:8efaa5e85c15f487cd7f423b3ab38cca5e46015f94b52c6ae71e2ef55fa08f91`.

Two read-only operational verifiers inspected separate timelines/task logs, and the parent verified saved records and ARM state. Evidence is `local://sharepoint-deploy-functions-final.json`, `local://sharepoint-deploy-worker-final.json`, `local://sharepoint-deployment-arm-final.json` and `.audit/sharepoint-download-deploy-20261202.tsv`. No retry, requeue, approval bypass, gate modification, repository edit or production deployment was needed.

Unauthenticated GET `/api/status` returned401 from both Functions hosts. This proves a response, not authorized API health. Live Temporal polling and authenticated SharePoint download remain unverified. Cross-family trail review was not performed; the configured cloud models were one provider family. Related [[M6 Operations and Testing]].

## Related

[[M6 Architecture Overview]], [[M6 E2E App Shared Access Tokens]], [[M6 Internal Dev Caller Authorization Helpers]], [[M6 APFS Monitoring Developer Actions]], [[M6 Project Workflows]].
