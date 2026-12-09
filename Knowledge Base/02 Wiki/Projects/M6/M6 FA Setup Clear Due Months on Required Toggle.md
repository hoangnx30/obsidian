# M6 FA Setup Clear Due Months on Required Toggle

## Bug 1534973

[Work item 1534973](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1534973) requires the corresponding APFS/AEFS Months Due after Fiscal Year field to clear when Required is unchecked. Selecting it again starts from APFS 6 / AEFS 12, rather than restoring the previous custom value. This supersedes the original feature implementation's retain-across-toggles behavior.

## Cause and fix

FinancialAccountingSetupService applied defaults for required statements but never removed months for unchecked statements. Checkbox updates therefore saved only the Required flag. In addition, the shared value cleaner omits undefined properties, while calculateDiff examines only updated keys; clearing a UI value alone would leave its old database property intact.

The service now normalizes monthly values on load and update: remove them when Required is not true (including legacy missing/null Required flags), and default missing values only when Required is true. It preserves configured values and validation behavior for selected statements.

Saving retains explicit undefined keys for cleared monthly fields through diff calculation. Existing stored values become PATCH remove operations, avoiding the backend's invalid-null rejection. A missing persisted property produces no remove operation, and the existing serialized save queue/snapshot prevents repeated removals on later saves. New-record payloads are cleaned again so inactive monthly properties are omitted entirely.

No backend changes or database migration were required. The actual installed backend patch helpers and due-month validator accept the generated set-Required-false plus remove-month operations for both report types. No live records were modified during verification.

## Verification — 2026-10-26

Before the fix, the focused service regression suite failed six cases reproducing retained values and absent remove operations. After the fix, the combined setup service, shared validator and existing component regression group passed 63 tests. Angular production build, app TypeScript check, scoped ESLint and diff checks passed. Only the service and its existing logic test file changed. Published in commit `8ce022cd5` and [PR108545](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/108545), targeting DEV from the existing `feature/1513289-configurable-apfs-aefs-due-months` branch. The branch was fast-forwarded to current DEV while retaining the earlier feature commits `82e4da47` and `d423026d` for later production deployment. The same 63 tests and production build passed again on that synchronized branch; repository commit hooks passed. The working tree is clean and no additional worktree was created.

## Related

- [[M6 Configurable APFS AEFS Due Months]]
- [[M6 Project Workflows]]
