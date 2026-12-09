# M6 FMAP FSMA Supporting Document Audit Trail

## Ticket and scope

[Bug 1410354](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1410354/) reports missing supporting-document uploads in the FMAP/FSMA Monitoring Action Progress audit trail on REG.

Related: [[M6 Repository Overview]], [[M6 FSMA Monitoring Breadcrumb Navigation]], [[M6 APFS Deferment Workflow Audit Trail]].

## Confirmed source contract

- `PapSupportingDocumentsComponent` supplies `pap.id` as the reference document's `itemId` and maps PAP types to `fmap` / `fsma`.
- `RefDocService.addRefDoc` creates metadata via `POST /api/core/ref-doc`. The file itself is uploaded to SharePoint through the document dialog.
- The generic Functions `core.js` POST handler writes `Create` events to database `audit`, container `core-ref-doc`. Audit `itemId` is the document ID; `changes.itemId` is the owning PAP ID.
- Both monitoring dialogs fetch document IDs using project number, document type and PAP ID, then query `core-pap` for the action and `core-ref-doc` for its document IDs through `itemIdsByContainer`.
- Audit ID discovery includes soft-deleted documents and does not replace the service's displayed document list.
- `RefDocProcessor` renders PAP document Create/Update/Delete events. FMAP/FSMA hide document type and actual submission date consistently with the screen.

## Existing fix and verification boundary

The full production source change already exists in frontend commit `8972d620` (`fix #1494370 #1462081`), present in the current checkout. No new production fix was justified by source inspection. Added service regression tests for upload ownership, deleted-document ID lookup, state preservation and empty document scope.

The targeted service, processor and existing monitoring suites pass: 13 tests in ChromeHeadless. A live REG reproduction and its deployment version were not verified; the available DevTools browser was blank. A REG action link was requested to distinguish deployment drift from a remaining runtime defect. Do not mark the ticket resolved solely from local tests.

## REG observation on 2026-10-14

Used the user's Chrome ADB profile on project `10015296-000`, FMAP monitoring action `f7a10085-5bba-41c3-a444-5b33ff40922d`. The page shows no supporting documents and no New Document button for this profile. The audit dialog shows only the action Create event.

DevTools Network confirms that opening the audit dialog requests `core/ref-doc` scoped by projectNumber, type=fmap and itemId=the PAP ID without a deleted filter. It returns HTTP 200 with `[]`. REG then requests `audit/core-ref-doc` with container=ref-doc and itemId in ["-"], also HTTP 200. Thus the deployed page contains the reference-document audit query implementation. This empty action cannot prove that document upload events render correctly. A populated action was requested for further reproduction; no REG records were created or modified.

The earlier statement that the bug was already fixed was premature: source coverage and deployed query presence establish only those portions of the behavior, not a completed upload-to-audit reproduction.
