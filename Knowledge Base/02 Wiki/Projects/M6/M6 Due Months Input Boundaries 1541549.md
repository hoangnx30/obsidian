# M6 Due Months Input Boundaries 1541549

Related: [[M6 Configurable APFS AEFS Due Months]], [[M6 APFS AEFS Due Date Reconfiguration Concerns]].

## Request and evidence — 2026-11-04

Read ticket 1541549 description and both comments (no further page). Latest Gladys comment requires APFS default6, AEFS default12, both min6/max12; decreasing below6 returns6. Prior Renz comment describes previous behavior allowing invalid values with red validation and blocked completion. User requested implementation, not publishing a ticket comment or PR.

## Local fix

Shared rule-backed FieldNumberComponent previously hardcoded native min0 and no max. Added configurable min/max (existing min0 retained by default) and opt-in clampToRange on change. Enabled min6/max12/clamping only for APFS/AEFS months columns using existing FINANCIAL_ACCOUNTING_MONTHS_DUE constants. Native spinner/arrow stepping stays at bounds; committing manual below/above-range input clamps to6/12. Empty input stays empty for existing required validation; fractional values retain existing integer-validation behavior. Existing defaulting APFS6/AEFS12 and backend validation unchanged. No CSS, reference data or workflow changes.

## Validation and status

Regression-first ChromeHeadless tests failed in3 cases before implementation (native bounds and manual5/13), then35 focused tests passed across numeric-field behavior, financial-accounting validation and setup-service defaults. Angular production build passed; ESLint/Prettier/diff checks passed. First sandbox test build aborted, rerun with2 build workers outside sandbox succeeded. No authenticated full-page browser test or REG mutation. Four frontend files modified on user's current feature/1535931-fm-reassessment-revamp checkout; no branch switch, commit, push or PR. Other repo changes untouched.


## Commit and PR — 2026-11-04

User authorized PR into dev. Moved only the four fix files from current reassessment branch to existing feature/1513289-configurable-apfs-aefs-due-months, preserving production feature history without unrelated dev commits. Commit585263bbe48b9ea498f67365fee4a324b8d1948b pushed normally; remote branch was recreated with the same name. Created [m6 PR109821](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/109821), source feature branch and target dev, linked1541549. No merge/deploy. Requested deleteSourceBranch=false and retained source branch. Revalidated35 ChromeHeadless tests, production build, ESLint/Prettier/diff checks on feature branch; normal commit hooks pass. Local frontend checkout clean; removed only own transfer stash. Codex artifact attachment attempted but rejected ADO URL.
