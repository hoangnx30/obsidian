# M6 Cost Estimates UI feedback 1570672

Fix all three items in [task1570672](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1570672). Verified on2026-12-08 and published in frontend [DEV PR114684](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114684) at `142a56a508298ca9633ca2a4dd8eeaae0fd65896`. No merge, deployment or tenant-data mutation.

Related [[M6 Cost Estimates Requirements Review 1560863]], [[M6 Cost Estimates Document Bug Fixes 1570563 1570135 1570559]], [[M6 Project Workflows]], and [[M6 Operations and Testing]].

## Scope and cause

Isolated frontend worktree `.audit/cost-ui-1570672/m6`, branch `fix/cost-ui-banners-delete-1570672`, DEV base `f9932694616136db6b4a355f46731098c46a4e25`. Unrelated dirty root checkouts remain untouched. Four files change,36 insertions and9 deletions.

The task description requests two banner replacements and uploaded-file confirmation/toast. A ticket comment calls this banner-only, but does not remove the third acceptance item. Native trash click reproduced `dialogs=0, deleteCommands=1`; completed receipt removed the row without a toast.

## Correction

- Pending copy is `Processing update. If the update does not reflect shortly, click Refresh.` The existing Refresh action and receipt reconciliation remain unchanged.
- Historical copy is `Previous document and workflow history are read-only.` The existing current-batch navigation action is labelled `View current workflow`.
- `CostEstimatesComponent.deleteDocument` reuses `ConfirmationDialogComponent`, matching Reference Documents' title, description and Delete/Cancel controls. The modal closes before asynchronous dispatch so pending-state Refresh remains reachable.
- Capture the project before opening; recheck the project and existing document editability after confirmation. Cancellation, dismissal or a changed context sends no delete command. Component destruction completes the modal subscription with a false default.
- Reuse `AlertService` with `Document deleted successfully.` only when the existing service resolves true. That service already requires a matched completed receipt and persisted-view reload. HTTP pending or a failed receipt never produces success.
- Keep command shape, document ETag, provider deletion, recovery, permissions and service ownership unchanged. No new dialog, dependency, API or worker change.

Three old `toContain('pending')` assertions caused six focused-case failures after the copy change. Removed those wording assertions instead of repinning the replacement copy. The81 behavior tests remain, including busy/unresolved completion, receipt correlation, recovery and operation storage.

## Verification

Same source-derived Angular page, actual table, Cost service, shared modal and shared toast passed nine browser checks. Native controls exercise confirmation, Cancel, Escape, pending/no premature success, completed removal/toast, failed receipt, historical read-only/current navigation, editability changes and project navigation during the modal.

Focused service, durable-async and workflow-strategy suites report `TOTAL: 81 SUCCESS`. Production build, scoped ESLint and Prettier pass. Existing bundle/CSS budget and moment/CommonJS warnings remain. Four PNGs show modal, pending banner, success toast and historical banner.

Proof is `.audit/cost-ui-1570672/{before.json,after.json,fix.patch,decision.tsv}`. Rerunnable browser source/checks are retained under `local://cost-ui-1570672-driver/`; temporary workspace scripts are removed after verification.

## DEV publication preflight

The user subsequently requested a PR to `dev`. Fresh DEV remained `f9932694616136db6b4a355f46731098c46a4e25`. Both working and final committed deltas matched the verified four-file `fix.patch` byte-for-byte; no code or base drift required rerunning the unchanged81 tests, nine browser checks or build. No agent held the worktree, and no existing source-to-dev PR was found. Scoped deslop required no further code changes.

## Published DEV PR

[PR114684](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114684) targets `dev` from `fix/cost-ui-banners-delete-1570672`. Server readback verified source `142a56a508298ca9633ca2a4dd8eeaae0fd65896`, exactly the four intended frontend files, Active/non-draft state, successful merge computation and auto-complete off. PR work-item references and task1570672's persisted ArtifactLink both identify the association.

Four PNG attachments show the modal, pending banner, successful deletion toast and historical banner. Each exact Markdown image URL returned HTTP200 and byte-identical content. Initial source/merge-branch build queries, policies, statuses and review threads were empty, not CI-green or independent-review certification. Publication metadata and assertions are retained in `.audit/cost-ui-1570672/publication.json`.

## Limits

API receipts and identity are explicit fixtures. Outer metadata/navigation wrappers and the application's global common-UI/icon theme are omitted. This is behavior and isolated visual proof, not authenticated DEV/REG acceptance or SharePoint deletion certification. Driver-only setup errors were fixed in the fixture. Its reset clears only its own pending-storage key; DOM waits use the main-world helper for application globals rather than an isolated execution context. No application workaround was added for those observation issues. Published for review only, not merged or deployed.

## Screenshot-requested URL tooltip follow-up

This separate user request removes the info icon and tooltip beside URL in Add Document / Link and Edit Document / Link. `FieldInputComponent` generates both from a non-empty placeholder. The scoped change removes only `placeholder="https://"` from `CostEstimatesDocumentDialogComponent`, leaving the label, required marker, control, helper text and validation unchanged. The empty-input placeholder also disappears. No shared-input API, caller, export, CSS, fixture or workflow change is needed.

The application development build and scoped ESLint pass on DEV3a0bf0ae. Actual Angular dialog rendering with original Material/house fields and global styles verifies Add/Edit without an icon or tooltip trigger. Required document type and empty/invalid/unsupported-protocol/credential-bearing URLs still block Save; HTTP/HTTPS allow it. Service ports are fixtures, no save/upload or tenant access is exercised. Temporary preview entry/configuration and bundle are removed, the owned preview tab/service closed. Evidence `.audit/cost-document-url-tooltip/verification.json` and `url-without-info.png`. No new UI unit test or full-suite rerun is needed for the one template-attribute deletion.

The follow-up is published in ready [DEV PR114745](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114745), source `7ec2a1e7e4c3625fef5c3420366e8ba6ef3f252c` from `fix/cost-document-url-tooltip`. Newer upstream changes touch only Cost service tests and shared SharePoint utility/tests, not the rendered dialog/house input/styles; rebasing onto45a86801 preserves the one-line deletion. The full application development build and scoped lint pass again after rebase.

Server readback confirms exactly1file/1deletion, expected source/dev target, Active/non-draft state, successful merge computation, auto-complete off,29-line Markdown briefing and byte-identical screenshot attachment. This screenshot request has no supplied work-item ID, so no unrelated ticket was associated or mutated. Publication proof `.audit/cost-document-url-tooltip/publication.json`. No CI query, merge, deployment or tenant operation.
