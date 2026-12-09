# M6 Cost Estimates upload site lookup 1566794

## Incident scope

[Bug 1566794](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1566794#20429346), revision 13, was reopened in comment 20429346 version 2 on 2026-12-08. The reported REG projects are `E-054426-001` with TPY and `1006119-000` with NVF. Both screenshots show a selected upload file and the generic Cost Estimates load/save error. Earlier async-result fixes had been retested successfully on 2026-12-04; this reopened incident must not be treated as another encryption/result-decoding failure without evidence.

The user supplied Graph `itemNotFound`, `Requested site could not be found`, at `2026-12-08T03:13:44`, request ID `ebf63910-bd33-44de-9c50-f9b2af39bcdf`. This is accepted as the observed error. No live successful upload or authenticated request capture has yet been obtained.

Related [[M6 Cost Estimates Requirements Review 1560863]], [[M6 Browser SSO Persistent Profile]], [[M6 SharePoint File Utility Ticket 1554923]], and [[M6 Cost Estimates Document Bug Fixes 1570563 1570135 1570559]].

## Verified source and deployed targets

REG build `20261208.1` loads the SharePoint implementation and nonsecret environment settings from [chunk-QIVW5WIH.js](https://reg.m6.sovops.adb.org/chunk-QIVW5WIH.js). Environment is `reg`, host is `asiandevbank.sharepoint.com`, relative path is `teams`, and an empty library title resolves to `Financial Management`.

Cost physical upload calls `getSharePointConfig(projectNumber)`, then Graph site lookup, drive lookup, folder creation, and upload. The dynamic project argument overrides the configured fallback `prj_57077-001_dev`. The expected requests are:

- `https://graph.microsoft.com/v1.0/sites/asiandevbank.sharepoint.com:/teams/prj_54426-001_reg`
- `https://graph.microsoft.com/v1.0/sites/asiandevbank.sharepoint.com:/teams/prj_1006119-000_reg`

Local `m6/src/app/shared/utils/sharepoint.ts` and worker `src/utils/sharepoint.ts` agree on these REG names. Remote provisioner `m365-create-site`, repository `2ed36bfd-a8a4-405d-8520-201cb434bed7`, commit `22652c8df8c54288f97ed3648499ddf4e01fbf80`, `/Controllers/SPOCreateSiteController.cs`, also constructs project sites under `/teams/prj_` with the request code and environment suffix. It returns the actual URL and passes it onward through `request.attributes.siteUrl`.

No demonstrated source-versus-deployment naming mismatch was found. Agreement between frontend, worker, and provisioner does not establish the intended REG storage model. The later historical-source proof below confirms a previous shared REG site and supersedes any inference that current per-project routing must be correct.

## Read-only runtime probes

- Existing Azure CLI identity receives `403 accessDenied` for Graph site discovery and the known production group's root site. These responses do not establish site existence or the application's delegated permissions.
- Exact directory group filters for `prj_54426-001_reg` and `prj_1006119-000_reg` returned no rows.
- A prefix comparison returned production alias `prj_54426-001` and known debug alias `prj_57077-001_dev`, but no reported REG aliases. Group results are not authoritative SharePoint absence proof.
- The REG provisioner exists as `rip-m365-spo-create-site-reg-sea`, resource group `rg-rip-m365-reg-sea`, with `APP_ENVIRONMENT=reg` and image `acrripm365sea.azurecr.io/v1.0/m365/manage/spo-create-site:20261029.3`.
- Its configured Log Analytics workspace was queried for the reported project identifiers over 30 days. No matching console records were returned. This does not prove provisioning never occurred.
- The persistent-profile Chrome browser reached ADB Modern Authentication. User SSO was requested and remained incomplete at the last check. Existing OMP visible CDP browser had no page targets. A browser wait request timed out without authenticated confirmation.

Evidence and the two downloaded ticket screenshots are in `.audit/cost-upload-1566794/`; selected findings are recorded in `diagnosis.json`. Two read-only research slices checked deployed settings and the provisioner convention; parent independently checked the deployed chunk, remote controller, directory, Azure metadata, and logs.

## Blocker and next action

The user corrected the storage premise: REG does use one SharePoint site per project. Keep the existing per-project routing. The historical shared site below is historical evidence only, not current intended storage. The user also reports that REG upload worked before yesterday's commit; that is the regression baseline. Next capture the exact failing Graph request with the app identity rather than changing routing or provisioning by assumption.

Do not route REG documents into the existing production site or silently fall back to the debug site. Both would change storage ownership and can write to the wrong environment. Do not claim a code fix from a mocked successful site response.

No application code, site/file/permission data, ticket metadata, deployment, or PR was changed for this incident. No production regression suite or application build was run because no source change is justified yet. Historical routing and the exact before/after physical-upload comparison below were executed successfully. The user-visible upload remains unresolved pending the authenticated failing request.

## Historical shared REG site confirmed

The user recalled shared REG storage. Git history establishes that the recollection has a concrete source. Before commit `e59eed021` on 2026-07-10, `constructSPProjectSiteUrl` returned `prj_52286-001_reg` unconditionally. The same commit removed that early return and changed `getSharePointConfig` to derive a project site when a project number is provided. This was an explicit historical change, not a new Cost Estimates-only helper.

`node .audit/cost-upload-1566794/check-reg-routing-history.cjs` transpiles and executes the actual helper from `e59eed021^` and `origin/dev`, rather than copying its implementation. Assertions pass: both reported projects resolve to `prj_52286-001_reg` historically, while current source resolves `E-054426-001` to `prj_54426-001_reg` and `1006119-000` to `prj_1006119-000_reg`.

An exact read-only Graph group query also returns alias `prj_52286-001_reg`, group ID `f5b05c06-399b-433a-8fa7-53d8b6c63bd2`. This supports the historical site identity but does not prove its present folder structure or upload access. A shared site is distinct from putting all project files into one folder.

A read-only query for persisted Cost links in REG `core/ref-doc` was blocked by the Cosmos account's private-network firewall. A SharePoint REST list-layout request using the existing CLI session returned unauthorized/interactive-authentication-required. No firewall, credential, session, or tenant configuration was changed, and the CLI suggestion to log out was not executed.

The earlier reasoning treated matching source conventions as evidence of correct environment intent. That inference is withdrawn. Do not blindly remove `reg` from `PRODUCTION_LIKE_ENVS`: that predicate also selects library and project-folder prefix rules and would currently route REG into DEV shared-site behavior. A correction must align site, library, project separation, upload, and worker cleanup paths from the actual intended REG layout. PRD routing and existing document links must remain intact.

## Exact December 7 before/after comparison

The correct frontend REG artifacts around PR114485 are build462197 (`08d6afc56105e78912d68b37732bfd72ecc983bd`) and build462313 (`b371d6ac08050de7f816936ab003d150d904f5e9`). Both REG deployment stages succeeded, finishing at08:05:24Z and09:22:57Z on2026-12-07 respectively. Artifact existence alone was not used as deployment proof.

`node .audit/cost-upload-1566794/compare-reg-upload.cjs` parses the real compiled artifact settings, transpiles the actual helper and physical-upload methods from both source revisions, and executes them against a fixture Graph transport. SharePoint settings match. Each reported project produces the same eight-request physical upload sequence before and after the commit, including site lookup, library lookup, folders and file PUT. Results and selected deployment provenance are saved in `.audit/cost-upload-1566794/before-after-20261207.json`.

The December7 frontend change affects upload-cache eviction, repeatable Others and preview links, not physical-upload site selection. The worker's new file cleanup is gated by `delete-document` both when preparing and executing the operation; it is not called by a fresh document upload. The diagnostic does not certify SharePoint access, cache/metadata lifecycle or the full user's failing flow, and cannot rule out a wider regression.

The known Graph error still lacks its actual request URL. The persistent browser remains at ADB federation login. Directory lookup is not authoritative SharePoint-site access proof, CLI site reads are403 and Cosmos readback is firewall-blocked. Capture that request through user SSO, or obtain its URL without auth headers; do not ask the user to scan QR merely to repeat static comparisons already completed.

## Requested upload availability UI, December 8

The user requested accurate upload messages and disabled file upload without SharePoint access or before site creation. They supplied another observed response body with Graph code `itemNotFound` and message `Requested site could not be found`. This authorizes response handling, not a routing change, site provisioning or permission repair.

Implementation is isolated in `.audit/sharepoint-upload-availability/m6`, branch `fix/sharepoint-upload-availability`. Original dirty checkouts are untouched. No commit, PR, deployment or tenant change is included.

The shared `SharePointService.checkUserCanUploadToFolder` previously caught every error and returned `false`. The new regression reproduced the loss of the original site404, failing with `Expected null to equal ... status:404 ... error:response`;63 other checks passed. The correction retains the existing create/delete capability probe and boolean contract, returns `false` only for genuine HTTP403, and propagates other errors unchanged.

`SHAREPOINT_UPLOAD_MESSAGES` and `sharePointUploadError` centralize these messages:

- Access denied: "You do not have permission to upload the file to the SharePoint site. Please request your access first."
- The exact missing-site code/message pair: "SharePoint site is pending creation. Please coordinate with the Project Team Leader."
- Other failures: "SharePoint upload access could not be verified. Please try again."

Generic library/folder/file404, network failures and5xx do not imply missing upload permission or a pending site. This UI classification is not authoritative evidence that provisioning is running; the displayed pending-creation wording is the user's requested interpretation of that Graph response.

Cost Estimates owns a checking/allowed/blocked upload state in its service. Checks preserve project, actor, generation and latest-request guards. File selection and new/replacement-file Save stay blocked during checks or failed access, including handler-level attempts. Real physical saves wait for access. Upload-time403 or the exact missing-site response blocks subsequent upload and produces one alert. Cost API403 is not relabelled as SharePoint denial.

External URLs remain independent because Cost Estimates stores a link without copying its contents. Existing uploaded-file metadata and cached-byte metadata retries retain their no-new-physical-upload behavior. The three existing shared-probe dialogs also start disabled and handle propagated failures. Their entered SharePoint links are copied into SharePoint, so their existing URL permission guards remain intact.

Focused321 checks pass. The complete frontend suite passes3397 with17 existing skips, including after formatting. Scoped ESLint and Prettier checks pass. The real application development entry builds successfully.

Native browser proof compiled the actual MatDialog, Cost and SharePoint services, house file upload and all three migrated dialog consumers. Eleven Cost checks cover denied/pending/loading/allowed, native file chooser and completed Save, unknown failures, external-link Save, existing-file metadata Save and upload-time403. Twelve secondary-consumer checks cover loading, denied, pending and allowed in generic/APFS/agency dialogs. External Graph/API and secondary metadata-rule data are fixtures; no tenant writes or authenticated deployed acceptance are claimed. Evidence is `.audit/sharepoint-upload-availability/rendered-smoke.json`, `denied.png` and `site-pending.png`. The preview omits the icon-font resource, so it is not full-shell visual-parity proof.

Independent correctness review reports no findings. No-comments review reports zero deletions, restorations or holds. Fix Root Causes preserved the original shared error; Laziness Protocol reused the existing capability probe; Prove It Works required rendered control and Save evidence beyond unit tests. Related [[M6 Cost Estimates Document View Mode 1573065]] remains a separate original-file permission issue.

Temporary smoke TS, HTML, tsconfig, fixture PDF and compiled preview were removed after proof. The owned preview service and tab were closed; the existing authenticated REG application tab was retained. Permanent behavioral tests, JSON evidence and screenshots remain.

## DEV publication

The user authorized publication. Ready [DEV PR114725](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114725) contains commit `56c561268ade7cd11934d44b50c09a18bbbd6b75` from `fix/sharepoint-upload-availability` into `dev`. The target was unchanged from the implementation base, so no rebase or behavior edit was needed. Deslop found no additional cleanup. No live worktree agents remained before the normal commit and push.

Fresh server readback verifies Active/non-draft status, the exact15-file scope, matching source head, successful merge preview, a35-line Markdown description and both screenshots. Screenshot POST/download bytes match. Both PR workItemRefs and the bug's ArtifactLink contain1566794/114725; the bug remains Active, not resolved. Publication evidence is `.audit/sharepoint-upload-availability/publication.json`.

CI was not queried and publication does not start babysitting. No CI-green, merge-ready, merge, auto-complete, deployment, tenant authorization or provisioning-repair claim is made. Existing local321/3397 checks,23 rendered checks and build/lint/style evidence remain applicable because publication changed no implementation.

## Missing-list pending warning follow-up, December 8

The user supplied another Graph response: HTTP404 `itemNotFound` with message `The specified list was not found`, request ID `0d8f3e27-1288-4579-bd0e-4744d44eaf3d` at09:24Z. The requested behavior is to reuse `SharePoint site is pending creation. Please coordinate with the Project Team Leader.` Existing `sharePointUploadError` matched the missing-site message only. The current implementation baseline already contains availability PR114725 through dev merge13f6a0e59; do not reimplement its state/permission flow or modify the unrelated `costEstimatesError` formatter.

Ready [DEV PR114744](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114744) adds the exact missing-list message to that one predicate. HTTP404 and `itemNotFound` conditions remain. Tests-first commit a84f5f3 adds the raw/wrapped body, Cost preflight and late-upload cases; commit `2f0acf98fc959054de38841b05a6667bd4506f0f` adds the condition and a wrong-code negative case. Exactly three files change: shared helper, helper spec and Cost service spec. Existing APFS, FMA and shared reference-document preflight also consume the helper and receive the same warning for this exact response.

Before the fix, three regressions fail with143 passing; preflight shows the generic unavailable message, and a late missing-list failure leaves the generic Cost error and permits another physical retry. After the fix,147 focused checks pass. Full suite passes3401 with17 existing skips; production build and scoped ESLint pass with existing bundle/component-style budget and CommonJS warnings.

Real Angular `CostEstimatesDocumentDialogComponent` and `CostEstimatesService` were driven in Chromium with only the SharePoint boundary response supplied as a fixture. Before/after rendering confirms the changed missing-list warning. Five rendered cases pass for list/site/file/403/503. Physical selection remains blocked and external URL remains available. The settled screenshot is attached to the PR and downloaded bytes match the local68297-byte PNG. Temporary smoke TS/config were removed, and owned preview services/tabs were stopped.

Fresh PR readback verifies Active/non-draft status, dev target, matching source head, exact three-file scope and successful merge preview. Artifacts are `.audit/cost-sp-list-error-1566794/{decision,red,verification,ui-before,ui-after,publication}.json` and `after.png`. No ticket mutation or work-item association was requested. No CI-green, merge, auto-complete, deployment, live-tenant acceptance, ACL change or provisioning-repair claim is made. The pending-creation wording is the requested classification, not evidence that a provisioning job is running.
