# M6 APFS reconciliation Excel SharePoint URLs

## Finding

On 2026-12-07, investigated the production-branch replacement Excel upload for APFS disbursement reconciliation. The user supplied a `Doc.aspx?sourcedoc=...&file=FY2025%20Recon.xlsx&action=default&mobileredirect=true` link on site `prj_54196-002`.

The production source saves Microsoft Graph's `driveItem.webUrl` unchanged. It does not construct the Office browser URL. This shape alone is not evidence of malformed persistence. Graph defines `webUrl` as the URL that displays the resource in a browser, not a raw-content URL. The existence, permissions and current target of the supplied production link were not checked live.

## Source scope

Fetched `origin/prd` and created detached investigation worktrees at `.audit/apfs-recon-sharepoint-prd/m6` and `m6-functions`. Frontend revision `da5cf5e92fbcb0618225e6d0ab8d1b7d9981b83c`; Functions revision `a5ab3f7ec046323db5c23dfbf3836f51c07e2776`. Branch source is not proof of the deployed revision. The original notification-linkage checkout and its uncommitted notification work were preserved.

## Upload and persistence

All source paths below are relative to the frontend package.

1. `src/app/features/project/project-detail/apfs/disbursement-recon/disbursement-recon.component.ts:756-778` opens `ReplaceReconciliationDialogComponent` with the project number and `APFS_EVIDENCE_SHAREPOINT_PATH`.
2. `src/app/features/project/project-detail/apfs/constants/apfs-evidence.constants.ts:10` defines the relative path as `Financial Management/APFS Monitoring`.
3. `src/app/shared/components/dialogs/replace-reconciliation-dialog/replace-reconciliation-dialog.component.ts:44-51` selects project-specific SharePoint configuration. Production does not prepend the project number to the file path.
4. `src/app/shared/components/file-upload-sharepoint/file-upload-sharepoint.component.ts:50-91` resolves the site and configured document-library drive, then uploads directly through Graph. The upload bytes do not pass through a Temporal workflow or a Functions upload endpoint in this path.
5. `src/app/core/services/sharepoint.service.ts:191-210` issues `PUT /drives/{driveId}/items/root:/{filePath}:/content`.
6. `src/app/shared/components/file-upload-sharepoint/file-upload-sharepoint.component.ts:103-110` assigns Graph's returned `id` and `webUrl` to the selected file.
7. `src/app/shared/components/dialogs/replace-reconciliation-dialog/replace-reconciliation-dialog.component.ts:67-72` returns only `{ url: file.url, name: file.name }`. Drive/item IDs are not retained in this result.
8. `disbursement-recon.component.ts:729-750,772-777` sends the value to `updateCore('apfs-disbursement', recordId, projectNumber, ...)` with a set operation on `/reconFile`. No URL normalization occurs.
9. `disbursement-recon.component.html:203-205` opens `reconFile.url` directly in a new tab.

The supplied query identifies the Office document using `sourcedoc`, names the file using `file`, and requests the default Office launch using `action=default`. Do not remove the query or treat `Doc.aspx` as the workbook's filename. `deriveFileNameFromLink` already prefers the `file` query parameter.

## Verification

Ran a temporary Node smoke against transpiled actual production TypeScript modules for the upload service, upload component, replacement dialog, reconciliation component, SharePoint helpers and patch-operation model. Actual RxJS operators were used. Angular construction/event emission, Graph HTTP and the Core API were local boundary substitutes. The Graph fixture returned the user's exact URL; it was not a captured production response.

The smoke passed. It verified site normalization from `E-054196-002` to `prj_54196-002`, the exact upload path, filename extraction as `FY2025 Recon.xlsx`, and unchanged URL propagation into the `/reconFile` patch and local record. With the fixture library title `Financial Management`, the path relative to that drive was `Financial Management/APFS Monitoring/FY2025 Recon.xlsx`. The deployed library title remains unverified because source contains the `__sharepoint_list_title__` deployment placeholder.

An initial smoke failed because its `Operation` substitute was bound to the wrong import. The corrected smoke loaded the actual `@core/models/operation` module and passed. This was a smoke setup error, not an application failure.

No production upload, database mutation, source fix, permanent test, commit, PR or deployment. The temporary smoke script was removed after execution. No authenticated browser interaction or current-link accessibility proof.

## Risks and recommendation

Keep `webUrl` for opening the workbook in a browser. Use Graph content APIs if a later requirement needs file bytes; do not replace persisted browser links with temporary `@microsoft.graph.downloadUrl` values.

The destination uses the original filename without monitoring-specific isolation. Graph's default PUT conflict behavior is replacement, so two uploads to the same drive and path can replace one file. This is a separate source-level risk, not evidence that this incident overwrote data.

## APFS and AEFS comparison

The follow-up compared the actual APFS and AEFS submission-document upload paths on the same pinned frontend PRD revision.

Both submission screens use `UploadUrlWidgetComponent`, whose template contains the same `FileUploadSharepointComponent` used by replacement reconciliation. Its `uploadFile` assigns `sharepointFile.webUrl` without reconstructing a folder URL. `AddRefDocDialogComponent.onSave` assigns `result.link = file.url || file.link`; `RefDocMonitoringService.addRefDoc` persists `doc.link` in `core/ref-doc`. The URL-input/copy branch also uses the returned Graph `webUrl`.

The actual destination mappings differ. For administration-stage main statements, APFS resolves to `Administration/APFS_REV/APFS`, AEFS resolves to `Administration/AEFS_Rev/AEFS`, and replacement reconciliation uses `Financial Management/APFS Monitoring`. These are paths relative to the resolved drive, not complete absolute SharePoint URLs. The URL format does not reveal whether that destination was selected correctly.

A temporary Node smoke executed the actual PRD folder resolver, shared upload method, dialog `onSave` and `finishSave`, and `addRefDoc` persistence. For each APFS and AEFS case, both a folder-shaped URL and the user-supplied Office URL were preserved unchanged into `ref-doc.link`. All assertions passed. Angular construction, validation, date/empty-value helpers and external APIs were local substitutes. These URL fixtures were not captured production Graph responses. The temporary script was removed.

Source anchors are `shared/components/upload-url-widget/upload-url-widget.component.html:18-31`, `upload-url-widget.component.ts:138-168`, `features/project/project-detail/apfs/components/add-ref-doc-dialog/add-ref-doc-dialog.component.ts:244-280`, `components/ref-doc-monitoring/ref-doc-monitoring.service.ts:72-88`, and `shared/utils/sharepoint-document-path.ts:31-46,256-310`.

The user's observation of folder-shaped APFS/AEFS links is consistent with this code. The application does not enforce that shape. Office-specific browser URL behavior can explain the Excel contrast, but the exact production Graph response and a matched PDF-versus-Excel provider comparison remain unobserved.

## References

- [Microsoft Graph driveItem contract](https://learn.microsoft.com/en-us/graph/api/resources/driveitem?view=graph-rest-1.0) defines `webUrl`, ID/path addressing, temporary download URLs and PUT replacement behavior.
- [Office launch documentation](https://learn.microsoft.com/en-us/sharepoint/dev/embedded/build/open-office-files) describes Office browser URL query parameters. Its examples concern SharePoint Embedded; the generic Graph contract is the basis for the browser-link conclusion here.
- [[M6 Project Workflows]]
- [[M6 SharePoint File Utility Ticket 1554923]] covers a separate utility/Temporal upload path, not this direct frontend upload.
