# M6 FMAP Complete Setup Ticket 1551107

## Report and scope

[Bug 1551107](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1551107), revision 2, reports a disabled Complete Setup button after filling mandatory FMAP setup fields as G1F. The attached screenshot shows the exact setup `a50a049c-cf09-4e4a-8ac6-2c92c2367598` under project `E-058276-001`, One-time frequency and planned completion date 30-Dec-2026. The screenshot's Last updated label is 12-Nov-2026 03:08 PM. Ticket created at 07:56:23 UTC, last changed at 08:29:10 UTC.

## Verified current DEV behavior — 2026-11-12

- Opened the provided setup link in an authenticated browser. Without impersonation, the current HOI session does not show Complete Setup.
- With `?user=G1F`, Complete Setup is visible and its actual native button has `disabled: false`.
- Navigating from the FMAP Setup list to the same action also gives an enabled button.
- Persisted record has `frequencyType: frequency-type:one-time`, `planCompletionDate: 2026-12-31`, `active: true`, `createdFrom: fma`, no completed setup flag and `_ts: 1794469172`.
- Selected 30-Dec-2026 through the real date picker with a request interceptor blocking backend mutations. The real UI still showed an enabled Complete Setup button and attempted only a PATCH setting `/planCompletionDate` to `2026-12-30`; that PATCH was aborted locally. No validation-error log appeared.
- Reloaded to discard the local edit. The API still returned 31-Dec-2026, unchanged timestamp and incomplete setup; no successful Core/workflow/completion mutation occurred.
- Current served bundle is `main-UVQOBOW6.js`, Last-Modified `Thu, 12 Nov 2026 08:31:34 GMT` (16:31:34 Manila), after both the ticket creation and its latest revision. This proves a newer served frontend asset, not which commit fixed the reported issue.

## Completion conditions in source

`m6/src/app/features/project/project-detail/action-plans/fmap-detail-setup/fmap-detail-setup.component.html` shows the button only when `canEdit() && !isCompletedSetup()` and disables it only when `!fmSetupService.isValidRule()`.

`canEdit()` uses Project Setup Update permission. `FmSetupService` derives `isValidRule` from entity validation errors through `RuleV2Service.validateEntity('fm-setup', data, true, false)`. This button is not gated by loading an active Temporal task. The completion handler itself calls the real complete API, so it was deliberately not clicked during the investigation.

## Conclusion and limits

The reported disabled state was not reproduced in the currently served build, including the screenshot's planned date. Do not mark the ticket fixed or claim a historical root cause from this observation alone. [INFERENCE] An earlier-build or in-session validation state may account for the screenshot; neither is proven. No source changes, persistent tests, deployment, ticket mutation or business data repair were performed. An initial isolated browser harness timed out; the corrected raw-Puppeteer interception completed and furnished the evidence above.

Related: [[M6 Project Workflows]], [[M6 FM Reassessment Revamp Ticket 1535931]], [[M6 Browser Authenticated API Debugging]].
