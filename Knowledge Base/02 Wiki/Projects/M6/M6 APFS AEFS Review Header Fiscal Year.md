# M6 APFS AEFS Review Header Fiscal Year

## Symptom and cause

AEFS Review and APFS Review show 2026 for a monitoring record whose `fiscalYearEnded` is 2023. Both review templates omit the `forFiscalYearEnded` input of the shared `ApfsPageHeaderComponent`; that input has a hardcoded default of `2026`. The issue is independent of the runtime environment and is caused by presentation wiring.

## Correction

Each review component exposes `headerFiscalYearEnded`, computed from its existing selected monitoring signal and `fiscalYearEnded` field, with `—` for unavailable/empty values. Both templates bind `[forFiscalYearEnded]="headerFiscalYearEnded()"`. This follows the existing submission/review monitoring pages and uses the selected monitoring record rather than the current calendar year or FA setup. The computed signal reacts to record changes.

## Validation and delivery

Four regression cases were added to the two existing component suites: historical FY2023 then FY2024 after a record change, and null/empty year placeholders. Before implementation, the four tests failed; after implementation, 80/80 focused tests passed in ChromeHeadless on dev. Production build, targeted ESLint and Prettier checks passed. No authenticated deployed-page screenshot was captured.

The fix starts from `origin/dev` on `fix/apfs-aefs-review-fiscal-year`, commit `8cc99abc6`. A separate backport starts from `origin/prd` on `fix/apfs-aefs-review-fiscal-year-prd`, commit `38e78016e`, containing only the same six-file fix. Both dev and prd bases passed 80/80 focused tests and production Angular builds.

- [Dev PR 109014](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/109014)
- [Prd PR 109013](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/109013)

PRs were created through Azure CLI after the Azure DevOps connector stalled. The Codex attachment tool rejected these Azure DevOps PR URLs; direct links remain available.

## Source anchors

- `m6/src/app/features/project/project-detail/aefs/aefs-review/aefs-review.component.ts` and `.html`
- `m6/src/app/features/project/project-detail/apfs/apfs-review/apfs-review.component.ts` and `.html`
- `m6/src/app/features/project/project-detail/apfs/components/apfs-page-header/apfs-page-header.component.ts`

## Related

- [[M6 APFS AEFS Monitoring Display Source]]
- [[M6 APFS Resubmission Review Completion Header Diagnosis]]
- [[M6 Architecture Overview]]
