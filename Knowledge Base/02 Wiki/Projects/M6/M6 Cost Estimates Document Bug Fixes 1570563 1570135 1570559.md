# M6 Cost Estimates document bug fixes 1570563 1570135 1570559

Initial local implementation and verification on 2026-12-07. Scoped DEV PRs were subsequently published at the user's request; publication evidence is recorded below. No deployment, live data deletion, or authenticated SharePoint end-to-end certification.

Related [[M6 Cost Estimates Requirements Review 1560863]], [[M6 Project Workflows]], and [[M6 Operations and Testing]].

## Scope and source

- [1570563](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1570563) reports that deleting a Cost Estimates document leaves its SharePoint upload, blocking same-name reupload.
- [1570135](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1570135) explicitly allows multiple Others uploads or links in the same batch. This refines the older one-document-per-type rule. The five standard categories remain singletons.
- [1570559](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1570559) reports uploaded PDFs opening as `(anonymous)` or `untitled` rather than their filenames.

## Deletion and reupload

The original frontend probe observed successful save and deletion, followed by failed reupload with the exact duplicate-name error. No Graph deletion occurred and the provider file remained.

The worker resolves and validates a readonly `{driveId, itemId}` cleanup target before the existing ETag-fenced pending-intent claim. `CostEstimatesService.finish()` soft-deletes the reference with its Cosmos ETag, then deletes only that fixed provider identity before audit/task completion. The existing pending command remains recoverable if the provider fails. Only provider 404 means cleanup is already complete. Recovery never selects a replacement by resolving the reusable upload URL again.

`src/services/cost-estimates-file.ts` uses existing SharePoint configuration and Graph utilities. It checks the configured project site and drive, resolved file identity, managed draft version folder or `References/Others`, filename, and provider ETag. Active `ref-doc` references of every type in the same project protect shared Graph identities, including URL aliases and `originalLink`.

External URL evidence and files outside managed Cost Estimates folders retain their bytes. Legacy library-root UUID files are skipped before comparing filenames. Pre-cutover pending deletions without a captured target complete metadata/audit/task work without provider cleanup, avoiding a stranded operation or deletion of an unknown file generation. No historical orphan migration is included. Reference protection uses a project-scoped snapshot, not a new cross-container transaction or cross-project scan.

The frontend cache is `Map<uploadCacheKey, WeakMap<File, string>>`. An optional local-only key is persisted/restored with pending operation correlation. A confirmed successful save evicts only that upload key. Failed or unconfirmed metadata saves retain retry caching, including across unrelated project/category save/delete operations. No strong File references or API payload fields were added. Upload collisions still fail; no overwrite or automatic renaming was added.

## Repeatable Others

The dialog exempts the existing `COST_ESTIMATES_OTHERS` constant from disabling occupied types. The worker exempts Others from both save-time and submit-time singleton validation. Others versions stay null. Existing review locking, standard-category versioning, ETags, permissions, and completed evidence rules remain unchanged.

## Filename display

The reported screenshot shows Chrome's native PDF viewer opening a direct SharePoint URL that already contains the actual filename. A local PDF with embedded `/Title (anonymous)` reproduced the same visible mismatch despite a correct filename URL and Content-Disposition.

Uploaded SharePoint documents now use a transient `displayLink` with `web=1`, opening SharePoint web preview. Persisted `link` values and external URL evidence remain unchanged. The URL helper is in `m6/src/app/shared/utils/sharepoint.ts` and does not rewrite non-SharePoint hosts.

Microsoft documents the direct-PDF `?web=1` preview behavior in its [accepted answer](https://learn.microsoft.com/en-us/answers/questions/5302683/link-to-sharepoint-file-to-open-pdf-in-adobe-docum). The actual tenant's viewer title still needs authenticated verification; the local check does not prove the provider's rendered title.

## Exercised verification

- Final frontend Cost Estimates specs and shared SharePoint utility specs passed, 206 checks; production build and scoped lint passed.
- Final worker service, file-cleanup, destructive-race and activity suites passed, 110 tests. Worker TypeScript build and scoped lint passed.
- Production Angular build and worker TypeScript build passed. Angular emitted bundle/CSS-budget and CommonJS warnings.
- Actual-module worker smoke passed stale-ETag preservation, provider-failure pending recovery, one physical delete, and same-name reupload retaining version 1.
- Actual frontend service probes passed both same-File and new-File reupload after confirmed worker cleanup. These are separate provider-boundary probes, not a live frontend-to-worker integration test.
- Actual Angular dialog and real document-link template rendered in an isolated browser run. Existing Others remained enabled, an occupied standard type stayed disabled, and selecting another Others URL enabled Save. Uploaded standard/Others links opened web preview, external URL evidence stayed unchanged, the filename label was correct, and stored links were unchanged.

Two final independent reviewers approved the corrected scoped changes with no actionable findings. The initial findings were the destructive stale-attempt race and overly broad cache invalidation. Both now have deterministic actual-module before/after proof. Stale preparation, delayed cleanup, legacy completion and provider recovery retain replacement bytes; project/category/restored-operation cache interleavings preserve unrelated retries. Concurrent reviewer-role edits were preserved; a private notification-helper parameter was narrowed to the fields it consumes, and affected activity fixtures were aligned with their existing live country-reviewer source and provider ports. Temporary UI/probe scaffolds were removed after verification.

Authenticated tenant execution, the tenant viewer's actual title, and historical orphan cleanup remain unverified. Publishing the PRs below does not certify those paths or authorize merge/deployment.

## Published DEV PRs

The user requested PR creation after the local report. Each patch was ported into a separate worktree from the current `origin/dev`, preserving unrelated root changes.

| Repository | PR | Source commit | DEV base | Files | Linked bugs |
| --- | --- | --- | --- | --- | --- |
| m6 | [114485](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114485) | `9cdfecf1a36f4885e93a5e7c570c9ad55595e343` | `08d6afc56105e78912d68b37732bfd72ecc983bd` | 6 | 1570563, 1570135, 1570559 |
| sovops-m6-default | [114486](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/114486) | `2f69d980f614952eb94b0a28dc05bf18a8e8dc34` | `185d843026d41651fa5a559d1abfe5761eef3df7` | 7 | 1570563, 1570135 |

Both PRs are Active, non-draft, target `refs/heads/dev`, cross-linked, and have auto-complete disabled. Azure readback verified exact source commits, complete changed-file scopes, bug associations, and successful merge previews. Initial parallel PR linking left two frontend bug associations missing; sequential per-work-item linking repaired them, and final reads verified both PRs' complete associations.

The isolated publication artifacts passed 200 frontend checks and 141 worker tests, both package builds, scoped lint, and a fresh independent review for each repository. A standalone actual-worker smoke confirmed provider-error recovery, one deletion of the captured original, preservation of replacement bytes, multiple null-versioned Others submission, and standard-category duplicate rejection. These counts refer to target DEV artifacts, not the earlier dirty-root snapshots.

Frontend PR114485 includes the [native isolated Angular smoke screenshot](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/git/repositories/d5462a83-1b54-4210-ba57-a236cf576fa8/pullRequests/114485/attachments/cost-estimates-native-smoke.png). Azure rejected WebP; conversion to PNG succeeded, and download readback matched all 92,190 uploaded bytes. The screenshot is not an authenticated tenant run. The dialog bytes and changed document-link markup match the exercised source; unrelated target action markup is intentionally retained.

No validation builds were found under either PR merge ref or source branch at publication readback; policy evaluation lists were also empty. This is not a CI-green claim. No merge, deployment, ticket comment/state transition, historical orphan cleanup, or live provider deletion was performed. Concurrent reviewer/QA, notification/FA, local environment, API/job/workflow, and README changes were excluded. Temporary smoke scripts, converted upload image, and the untracked worker dependency symlink were removed after verification.
