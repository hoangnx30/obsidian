# M6 E-055009-001 Duplicate Published Primary and Hidden Legacy Rows

## Scope and observed symptom

Read-only investigation on 2026-11-04 of [production FM Team Member Nomination](https://fm.sovops.adb.org/projects/E-055009-001/fm-team-member-nomination), after the browser returned from ADB SSO. Project: Preparing the Sustainable Road Infrastructure Investment Project; M3 project ID `1481497`.

The header displays **Zalimbo, Peter (Peter Zalimbo)** while the visible nomination table displays **Jack Wenye Diao** as its only active Primary. No code, production records, workflow tasks, cache settings or assignments were modified. Submit Updates was not clicked.

## Confirmed data findings

Two captured successful `GET /api/core/fm-team?$filter=projectNumber eq E-055009-001 AND deleted ne true` responses, used by header and table, are identical. They contain **nine rows**, not the five visible rows.

Every row has a publish snapshot. Current and published `user`, `role`, `alternate`, `status`, `startDate`, `endDate` and `nominated` agree on all nine rows. This is not the missing/stale publication pattern in [[M6 E-057175-001 FM Header Published Snapshot Mismatch]].

| Assignment | M6 record ID | User ID | Current and published status | Start date | End date |
| --- | --- | --- | --- | --- | --- |
| Peter Primary | `82377eb8b617cc1e43646e5a32c077ee` | `118688` | active, alternate=false, nominated=true | 2024-06-05 | absent |
| Jack Primary | `68b5ee344d8fba02b021a7418297339e` | `97a5de31-f31f-4a62-9813-43aff4f3d2ed` | active, alternate=false, nominated=true | 2025-08-19 | absent |

All nine returned records have `properties.migrated=true`; their returned Cosmos timestamps are 2026-08-28 14:48:40–52 UTC. These are API response timestamps, not a fresh direct Cosmos query.

## Duplicate Primary exists upstream too

The page's captured M3 `POST /api/merged` response for `core/team` contains both conflicting assignments:

- M3 record `3944630`: Peter `118688`, `team-role:financial-management-team-member`, `team-status:active`, alternate=false, start 2024-06-05, no end date.
- M3 record `4254909`: Jack `97a5de31-f31f-4a62-9813-43aff4f3d2ed`, same role, `team-status:active`, alternate=false, start 2025-08-19, no end date.

Therefore the double-active Primary state is present in the upstream data as well as the migrated M6 rows. The exact historical operation that failed to retire the old assignment was not established; do not attribute it to a particular person or migration implementation without further evidence.

## Header selection reproduces the symptom

`m6/src/app/core/services/project-api.service.ts`, `CoreProjectApiService.pickFmStaffs`:

1. Filter `publish.status === 'status:active'`.
2. Enrich each row through the M3 `reference/user` lookup using `publish.user`.
3. Select the **first** row with falsy `publish.alternate` using `.find()`.

No latest-start-date precedence, duplicate-Primary check or user-directory active check is applied by this method. Peter precedes Jack in the observed response.

The M3 merged user response resolves both identities. Peter's M3 user entry is `active=false`, while Jack's is `active=true`; directory account activity is separate from the still-active assignment status. Peter's name comes from a successful M3 lookup, not a hard-coded label or a fallback to a project-team name.

The deployed `chunk-LUAIQCFI.js` was inspected and contains this exact first-match selection. The freshly fetched frontend `origin/prd` is `4b8828b48024e0a627a9f6a1d60929dfff9a0e18`; the extracted method matches the deployed selection logic.

## Why the table hides the conflict

The table loads names through M6 `reference/user` rule lookup options, rather than the M3 user response used by the header. Neither the ordinary M6 user response nor the captured lookup response contains legacy numeric IDs `118688`, `505464`, or `8439`.

`fm-team-nomination.component.ts`:

```typescript
isUnresolvedLegacyUser(member) {
  const userId = member.user?.trim() ?? ''
  return /^\d+$/.test(userId) && !member.displayedName?.trim()
}
```

`displayedTeamMembers` removes these unresolved legacy rows. This predicate and the display filter were also found in the loaded production component bundle.

Four persisted rows are hidden: Peter's inactive history, Peter's active Primary, Helen Mela's active Alternate (`user=505464`, record `9ed6315a56ab72e2e02cd7e962d21109`), and an inactive historical Alternate (`user=8439`). The five remaining rows match the visible table exactly. Thus missing directory resolution plus silent row exclusion conceals the duplicate Primary, and also conceals the active Alternate.

## Isolated runtime verification

Executed the actual production-branch `pickFmStaffs` and `isUnresolvedLegacyUser` methods by isolated TypeScript transpilation with the captured production rows and captured M3/M6 identity lookups. No network writes or fabricated validation outcomes:

- Original response order selects Peter, matching the actual header.
- Moving Jack's row first without altering assignment values selects Jack: selection is order-dependent.
- Setting only Peter's current top-level status inactive in memory still selects Peter: header reads publish.
- Setting both current and published status inactive in memory selects Jack.
- The actual legacy-user predicate hides four rows and leaves exactly the observed five visible names.

These are diagnostic counterfactuals only, not an approved data repair or a decision about Peter's actual business end date.

## Audit and limits

- Successful scoped `GET /api/audit/core-fm-team` for all nine row IDs returns `[]`.
- The FM-team-nomination workflow instance query for this project returns `[]`.
- No M3/M6 HTTP 400 was captured during this read-only visit. This does not prove that no historical submit attempt or failure occurred.
- Current data is sufficient to reproduce the header/table mismatch without any failed publication hypothesis. PR109610's publish-field definitions alone cannot remove the duplicate assignments or make the missing legacy identities appear in the table.

## Safe resolution direction

If Jack is the confirmed current Primary, reconcile the authoritative assignment history: retire Peter's obsolete assignment with the business-approved effective end date and maintain matching current/published state in the relevant M3/M6 records. Confirm the intended Alternate too, since the current active Helen assignment is hidden. Do not invent a historical end date, blindly choose the newest row, filter away the retired directory identity only in the header, or assume metadata deployment repairs these records.

A code change, if later requested, should make unresolved/duplicate assignment state visible rather than silently presenting a five-row table as the complete persisted set. No fix or PR was requested for this investigation.

## Related

- [[M6 E-057175-001 FM Header Published Snapshot Mismatch]]
- [[M6 FM Team Nomination Published Retry]]
- [[M6 Project Workflows]]
