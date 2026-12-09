# M6 FA Setup Reset Monitoring Options

## Behavior — 2026-10-22

The Financial Accounting Setup page offers **Reset Financial Accounting Setup** to the current project's primary or alternate FM Team members once the lifecycle is completed. The original **Reset FA Workflow** test action stays inside developer-only controls.

The reset preserves Financial Accounting setup records, resets/restarts the FA workflow through the existing lifecycle API, and optionally cleans/recreates FY2025 APFS/AEFS monitoring items. Candidates are scoped to fiscal year `2025` and records linked to workflow instances. Completed eOps submissions are excluded from reset options and reported in the confirmation dialog. Only explicitly checked APFS/AEFS types are reset.

Monitoring cleanup reuses `cleanApfsMonitoringItem` / `cleanAefsMonitoringItem`, followed by the corresponding monitoring creation API. AEFS recreation includes the existing force-start-year option. The page reloads lifecycle state immediately and after a short delay following success.

## Source and validation

- `financial-accounting-setup.component.ts` / `.html` under the FM Setup financial-accounting-reporting-auditing components.
- `AuthService.isCurrentUserFmTeamMember()` and the existing FA lifecycle reset API.
- Included in the user's complete local code publication to dev PR 108138 / prd PR 108125. Full development builds and relevant existing tests passed; no live reset was executed.

## Related

- [[M6 APFS AEFS Monitoring Delete Action]]
- [[M6 FA Setup Reset Alternate Resolution]]
- [[M6 FM Team Nomination Published Retry]]

## Ticket 1506811: deleted FY2025 records — 2026-10-23

Read the current description and all 11 comments of [APFS/AEFS Setup Reset](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1506811). Neither explicitly requires restoring a manually deleted FY2025 monitoring record after resetting and completing FA Setup. This requirement interpretation is separate from the optional FY2025 cleanup/recreation implementation described above.

- The description requires retaining existing historical eOps monitoring records. Retaining existing records does not establish restoration of deleted records.
- For agencies without historical monitoring, the description starts generation at the current year and excludes past years from effectivity-date backfill.
- Eden's 12 October comment confirms the future-only rule for migrated agencies previously Not Required in eOps and newly marked Required in SovOps; past eOps reviews remain visible. New projects retain existing behavior.
- Eden's 16 October clarification uses FYE to identify past periods. Her 17 October clarification starts with the fiscal year containing the current date.
- Phu's 22 October questions about reset scope and when monitoring changes take effect have no later answer among the retrieved comments.

Conclusion: ticket 1506811 alone does not support a universal expectation that deleted FY2025 records must automatically reappear. For a 2026 reset under its newly-required migrated-agency scenario, FY2025 is a past period and is not required to be regenerated. Other cases (previously required agencies or new projects) need their own rule or clarification.

Related: [[M6 APFS AEFS Monitoring Delete Action]], [[M6 Migrated FA Setup Reset Concerns]].
