---
type: fix-note
status: active
created: 2026-08-14
updated: 2026-08-14
tags:
  - knowledge-base/project
  - m6/country-reporting
  - m6/country-fm-assessment
---

# M6 Governance Indicator Display Order

Azure work item `1466523` reported that FIX/PRE-PROD displayed Country FM Assessment governance indicators in a different order from Production after prod-data migration.

## Expected Order

The production sequence is:

1. Control of Corruption
2. Rule of Law
3. Government Effectiveness
4. Corruption Perceptions Index
5. Budget Transparency

## Implementation Note

Country FM Assessment indicator config records are admin-configurable and may arrive from the `config` reference container in environment-specific order. The UI should therefore apply an explicit governance indicator display order before rendering the Country FM Assessment indicator table and overview governance indicator card.

The shared ordering helper belongs in `m6/src/app/shared/utils/country-assessment.ts` alongside other country assessment display-order utilities. Unknown or future admin-added governance indicators should remain after the known production-ordered indicators.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Country and Reporting Flows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Operations and Testing]]
