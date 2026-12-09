# M6 APFS AEFS Monitoring Display Source

## Summary

APFS and AEFS monitoring display logic now has a project-level override: migrated projects always show both monitoring tabs from Financial Accounting setup, regardless of setup completion or APFS/AEFS Required flags. Row-level display inside the monitoring pages can still choose workflow-derived values versus direct monitoring-record fields based on task evidence.

## Display Rule

- Use workflow/ref-doc/review-derived values when the monitoring record has APFS or AEFS workflow task data.
- Use direct monitoring-record fields only for migrated eOps records with no current workflow task data.
- Keep resubmission history out of the direct-field fallback so rejected/resubmitted source rows continue to display reviewed/not-complied semantics.
- The detail pages `[[APFS]]` / `[[AEFS]]` submission-review-monitoring and FM setup list monitoring pages should follow the same source-selection rule.
- For APFS list rows, the effective actual submission date must feed both display and metric calculations such as months delayed and timeliness. Otherwise the UI can show the ref-doc date while calculating from stale monitoring-record data.
- For migrated APFS rows with no workflow task, Submission Status should be derived from the effective actual submission date just like `[[APFS]]` submission-review-monitoring, because migrated monitoring records may not carry a raw `submissionStatus` field.
- Empty APFS display fields should render `—` rather than a blank cell for consistency across monitoring pages, including FM Review Completed, For Public Disclosure, Date Uploaded, and Reviewed Status.
- AEFS Monitoring should mirror `[[AEFS]]` submission-review-monitoring for Submission Status, Actual Submission Date, and Complied: migrated rows with no workflow use direct monitoring actual-submission evidence, while workflow rows use the detail page sources for display and compliance.
- An empty task array is not evidence that a migrated monitoring record has no workflow while the workflow-instance request is still in flight. APFS/AEFS submission-review-monitoring must wait for workflow discovery to settle before enabling the migrated direct-field fallback or its inline-edit controls; otherwise the page briefly renders migrated values and then switches to workflow-derived values.

## Setup-required agency visibility diagnosis

On 2026-10-01, a focused Angular probe confirmed that both monitoring pages display an agency with a monitoring record when the project is migrated even if Financial Accounting Setup explicitly stores the corresponding required flag as `false`.

- APFS returns every agency with a matching monitoring record when `ProjectDetailService.isMigratedProject()` is true; for non-migrated projects it uses `setup?.apfsRequired !== false`, which also treats a missing setup record or `undefined`/`null` flag as eligible.
- AEFS returns every agency with a matching monitoring record when the project is migrated; for non-migrated projects it requires `aefsRequired === true`.
- Migrated status is true when `project.properties.migrated === true` or the project number starts with `E-0`.
- The shared migrated override was introduced for task `#1505737` to preserve historical eOps monitoring records for FM-team validation. Therefore the observed cross-page symptom is caused by an explicit historical-data policy, not an agency-ID mapping or asynchronous-load failure.
- If the current product rule is that monitoring must mirror Financial Accounting Setup exactly, both migrated overrides conflict with that rule; APFS should also use an explicit `=== true` check to avoid its separate fail-open case.

### Current implementation

Later on 2026-10-01, the agency-level migrated override was temporarily disabled on both monitoring pages. An agency now appears only when it has a matching monitoring record and its current Financial Accounting Setup flag is explicitly `true`:

- APFS requires `apfsRequired === true`.
- AEFS requires `aefsRequired === true`.
- `false`, `undefined`, a missing setup record, and migrated-project status no longer make an agency visible.
- Other migrated-record display-source behavior remains intact; this change is limited to agency selection in the monitoring lists.
- The implementation is proposed to `dev` in Azure DevOps PR 105194 from `fix/apfs-aefs-required-agencies` at commit `119c9fa1`.

## Project lifecycle visibility recommendation

APFS/AEFS monitoring is also historical reference data. Its read visibility should therefore be separated from lifecycle authorization:

- Existing monitoring records should remain visible after the project leaves Administration/Active, including Closing.
- The presence of APFS/AEFS monitoring records is the strongest read-visibility signal; Administration/Active can continue to gate workflow creation, mutation, or other operational actions where required.
- Do not assign one numeric rank to every `(project stage, project status)` pair. Stage and status are independent dimensions, and the codebase contains combinations that are not a single monotonic sequence.
- If product policy requires a lifecycle boundary in addition to record existence, express it as a named explicit predicate (for example, Administration/Active or an approved Closing combination), not a generic `>=` comparison.
- Keep the shared predicate in `ProjectDetailService` or a shared project lifecycle utility, and give read visibility and action eligibility separate names. The APFS and AEFS components should not duplicate the matrix.
- Additional-financing parent inheritance should use the same APFS/AEFS visibility semantics; otherwise a child can lose reference visibility when its parent enters Closing.

Current implementation anchors include `ProjectDetailService.isEnabledApfsAefsMonitoring()` and the APFS/AEFS `*Agencies` computed signals, which currently return an empty list outside the shared Administration/Active predicate.

## Related

- [[M6 APFS AEFS Monitoring Due Dates]]
- [[M6 APFS Submission Status Display]]
- [[M6 APFS Resubmission Monitoring Id]]
- [[M6 Project Workflows]]
