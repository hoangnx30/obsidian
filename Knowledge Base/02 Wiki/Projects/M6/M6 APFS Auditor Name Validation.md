---
tags:
  - m6/apfs
  - validation
---

# M6 APFS Auditor Name Validation

Azure work item `1475855` reported that APFS Review row `B.2` (`Name of Auditor`) was highlighted as required even when row `B.1` (`Auditor Type`) was `SAI`.

The rule-only production fix removes the unconditional `m6-reference/rule/field/apfs-review:text-response.json` required flag so metadata no longer marks every `B.2` row as mandatory.

The intended behavior is:

- `B.2` is optional when `B.1` is `apfs-review-response:sai`.
- `B.2` should not show required highlighting solely because the row is `B.2`.

## Related

- [[M6 Project Workflows]]
- [[M6 APFS Task Actor Mapping]]
- [[M6 APFS Complied Field Values]]
