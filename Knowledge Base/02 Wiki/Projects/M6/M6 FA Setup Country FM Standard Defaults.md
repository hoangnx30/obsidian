# M6 FA Setup Country FM Standard Defaults

## Context

Azure work item `1475631` reported that [[M6 Project Workflows|Financial Accounting, Reporting and Auditing Setup]] left APFS and AEFS accounting/auditing standards blank when an agency was marked required, even though the agency country already had standards in [[M6 Country and Reporting Flows|Country FM Assessment]].

## Behavior

When `APFS Required` or `AEFS Required` is selected for an agency, blank standard fields should initialize from the agency country's Country FM Assessment:

- Financial Reporting Framework -> APFS/AEFS Accounting Standard
- External Audit Standards -> APFS/AEFS Auditing Standard

Existing APFS/AEFS standard selections are preserved and not overwritten.

## Implementation Notes

`FinancialAccountingSetupService` loads Financial Accounting rule lookup maps before applying PFM defaults during FA setup data load. Country FM values are accepted when they already match a rule option id, or mapped from labels using whitespace/case-insensitive matching.

Focused tests cover APFS and AEFS default population, setup load ordering, option-id passthrough, normalized label matching, and preservation of existing manual selections.

## Runtime Race

Browser testing with `?user=L7T` found that FA setup could request lookup options before the rule metadata page finished initializing. That produced empty lookup maps and marked them initialized, so existing APFS-required records with blank standards stayed blank even when Country FM Assessment had current-year values.

`ensureRuleLookupMapsLoaded()` now waits for `ruleService.page().init` before calling `getFieldOptions()`, preventing empty lookup maps from being cached. The regression test verifies that lookup loading does not start until rule metadata is ready.


## UCSR Default Flow

Azure work item 1458376 comments clarified the [[M6 Country and Reporting Flows|Use of Country Systems Reporting]] relationship for APFS/AEFS setup defaults. UCSR Setup displays Financial Reporting Framework and External Audit Standards from Country FM Assessment for the Financial Reporting and External Audit areas. In FA setup, when APFS Required or AEFS Required is Yes, blank Accounting Standards and Auditing Standards should still default from those same Country FM Assessment values.

A UCSR Financial Reporting or External Audit No answer must not block the standard defaults; the comment explicitly says the FA setup fields should still get the default value from Country FM Assessment in that case. Existing manual APFS/AEFS selections remain preserved.

## Related

- [[M6 FA Setup Monitoring Tab Gating]]
- [[M6 APFS Monitoring Last Updated Header]]
- [[M6 Country FM Assessment Pillar Order]]
