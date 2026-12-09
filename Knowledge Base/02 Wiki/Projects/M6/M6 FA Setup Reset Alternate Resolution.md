# M6 FA Setup Reset Alternate Resolution

## Diagnosis — 2026-10-07

The FA Setup reset route (`POST /api/fa-setup/reset/test`, `runFaResetTest`) previously copied `fmTeamMemberAlternateIds` from existing instance inputs for replacement, or from completed nomination inputs for fresh start. It did not resolve current project alternates. Missing historical alternate input resulted in an empty string; migrated fresh start without completed nomination only fetched the primary member and also emitted an empty alternate list. Old nomination/instance lists could preserve ended alternate assignments.

The regression test reproduced an empty alternate payload for migrated fresh start with no nomination, as well as stale alternate lists on fresh-start/replacement paths.

## Fix

`fmTeamService.getFMTeamMemberAlternateIds(projectNumber)` reuses the existing published FM eligibility query and shared string-list normalization. It filters by project number, Financial Management Team Member role, publish.alternate=true, publish.nominated=true, publish.status=status:active, and the standard non-deleted predicate. Results are trimmed, deduplicated and comma-joined.

Both FA fresh-start and replacement resolve this current list. No active alternates returns an empty string instead of restoring historical alternate IDs. Lookup failures propagate to the reset handler and stop the operation before old Temporal/Cosmos state is deleted. Primary-member, Regional Focal, migrated internal/deadline and UCSR behavior are unchanged.

## Validation

- 12 initial failing tests: 9 reset regression cases plus 3 new helper tests; 70 existing tests passed.
- After implementation: 111 tests passed across timer reset, FM team service, responseV2 authorization and workflow utility suites.
- FM team service coverage: 100% statements/branches/functions/lines.
- Focused coverage command reports overall function coverage 62.31%, below the repository 80% threshold because the large timer module has untested handlers (59.37% functions). Other reported totals: statements 88%, branches 73.87%, lines 92.47%.
- Focused ESLint and diff whitespace checks passed.
- No live FA workflow was reset as part of verification; Cosmos and Temporal boundaries were mocked.

## Related

[[M6 FA Setup Complete Alternate Eligibility]] requires persisted alternate inputs for completion authorization.
[[M6 Migrated FA Setup Reset Concerns]] describes the existing migrated reset rules.
[[M6 FM Setup Test Controls]] describes reset/test controls.

## PR update

Committed as `7a7e9a86` and pushed into existing [m6-functions PR #106014](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/106014), target dev. Commit hooks passed related tests, ESLint and Prettier. Updated Markdown PR description includes reset fix and coverage limitation. PR is not merged.

## Nomination format verified — 2026-10-07

The canonical `fmTeamMemberAlternateIds` contract is a comma-separated string of user IDs (`m.user`), not FM team record IDs and not a JSON-serialized array. Frontend FM nomination completion and legacy child-start payload builders filter their local ID array then call `.join(',')` (fm-team-nomination.service.ts:653 and :714). Temporal fm-team-nomination.ts:175 coerces it with `String(... ?? '').trim()` and forwards that string to child workflows; FA input declares `fmTeamMemberAlternateIds?: string` and stores the value or `''` in definition-driven inputs.

Examples: one alternate `"user-1"`; multiple `"user-1,user-2"`; no alternates `""`. `fmTeamMemberAlternates` is a different field carrying an object array of id/startDate/endDate. Parser support for alternate ID arrays is defensive compatibility, not the nomination output contract. The reset helper returns `.join(',')` and therefore matches nomination format.
