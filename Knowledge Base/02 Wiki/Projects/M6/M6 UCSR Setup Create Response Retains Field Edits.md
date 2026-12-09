# M6 UCSR Setup Create Response Retains Field Edits

## Work item

[Bug 1489810](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1489810/) reports that selecting Planned Extent of Use clears Country Systems to Be Used in the Project in Funds Flow and Treasury Management.

## Confirmed local mechanism

UseOfCountrySystemsService prevents duplicate country-system creation by sharing the in-flight POST and deferring subsequent PATCH requests. However, its create-response handler reconstructed local state from the original POST payload. Edits already applied through updateModel while POST was pending were overwritten until the queued PATCH responses completed.

The regression loop uses real service methods and controlled RxJS Subject responses. Starting creation from Yes, then choosing Partial, reverted the extent to an empty string on the POST response. Starting creation from Remarks, then choosing Yes and Partial, cleared both fields on the POST response. Both tests failed before the fix (2 failed, 27 passed).

This verifies a local data-loss mechanism matching the symptom; the deployed REG page and attachment were not replayed, so exact deployed timing remains unverified.

## Fix

The create-response handler attaches the persisted ID, project number and timestamp to the latest local record. It merges setup and monitoringByYear with the original payload as a baseline, giving the latest local snapshots precedence. This preserves edits while retaining creation defaults such as No implying None. The existing queued PATCH path still persists the later changes.

Source: m6/src/app/features/project/project-detail/fm-setup/use-of-country-system-reporting/use-of-country-systems.service.ts. Regression tests are in the adjacent service.spec.ts.

## Validation

- UCSR focused ChromeHeadless suite: 114 passed, including three added regression cases.
- Production Angular build passed with bundle-size and moment/CommonJS warnings.
- Changed-file ESLint and formatting checks passed.
- Changes remain local; no deployment or work-item state update.

## Related

- [[M6 Country and Reporting Flows]]
- [[M6 UCSR Remarks Stale Validation]]
- [[M6 UCSR Monitoring Display After Setup Completion]]
