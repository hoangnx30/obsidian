# M6 Migrated FA Setup Reset Concerns

## Request and status

On 2026-09-03, the user requested that FA setup reset start an internal workflow when the project is migrated and Administration/Active, and asked for concerns before implementation. The user subsequently approved using core/project, omitting migrated due dates, and creating migrated FA setup from the current primary FM member without completed nomination. The implementation is complete in the local working tree; see the implementation section below. Earlier findings describe the previous behavior.

## Existing behavior

- The registered route is `POST /api/fa-setup/reset/test`, implemented by `runFaResetTest` in `m6-functions/src/functions/job/timerProcessFmSetupDeadlines.js`.
- Both fresh-start and replacement inputs omit `internal`. Replacement also omits migration `properties` and `skipEmail` metadata.
- `sovops-m6-default/src/workflows/fa-reporting-auditing-setup.ts` already forwards `internal: true` to the definition-driven workflow. The existing migration bootstrap applies it to migrated Administration/Active projects.
- Internal workflows suppress workflow-service notifications. Successful FA completion still invokes APFS/AEFS monitoring creation.

## Implementation concerns and recommendations

1. Resolve current migration, stage, and status using an authoritative project record before destructive cleanup. Reuse `isMigratedProject` and `isAdministrationActiveProject` in `m6-functions/src/utils/migratedProject.js`. Reference project records do not persist `properties`, so a reference-only lookup can miss migrated projects without the `E-0` prefix.
2. Cover both fresh-start and replacement paths. Keep this condition specific to FA; the fresh-input builder is shared with UCSR.
3. The replacement path requires a task due date or project effectivity date. The migrated FA bootstrap omits `dueDate`; adding only `internal` does not remove this reset blocker. Whether internal migrated resets should permit no due date is a business-rule decision.
4. Fresh-start requires a completed FM Team Nomination, whereas migrated bootstrap resolves the primary FM team member directly. Supporting projects without a completed nomination would require a targeted fallback.
5. Replacement terminates/deletes the old lifecycle before resolving all replacement inputs. Validate project classification and replacement inputs first so lookup or assignment failures do not delete the lifecycle unnecessarily. Starting the replacement can still fail after cleanup; this is an existing non-atomic reset limitation.

## Related notes

- [[Migrated-FA-Setup-Workflow]]
- [[M6 FM Setup Test Controls]]
- [[M6 FA Setup Edit Gating]]

## Implemented reset behavior — 2026-09-03

- Both fresh-start (projectNumber) and replacement (workflowInstanceId) resolve the project from core/project using the shared getProjectByNumber helper. Missing/deleted project records fail before workflow mutation.
- Classification reuses isMigratedProject and isAdministrationActiveProject. The replacement path uses the existing workflow subject, not a caller-supplied project number. Only migrated Administration/Active projects receive internal: true. A historical internal flag is not copied when the current project no longer qualifies.
- Migrated FA setup starts without dueDate. Reset does not read or inherit old task/milestone deadlines for migrated projects, including when such dates exist. Ordinary FA due-date calculation is retained.
- Fresh migrated FA setup may start without completed FM Team Nomination, as explicitly approved by the user. It uses getFMReviewByProjectNumber to resolve the active, nominated, non-alternate primary FM team member and sets qaId to that member. The project identity/name come from core/project; Regional Focal remains the initiator. A missing primary member or Regional Focal rejects creation. Existing completed nomination input behavior is retained when a nomination exists.
- Ordinary fresh FA setup still requires completed nomination. Active workflow duplicate protection is retained. UCSR does not receive these migration exceptions.
- Replacement inputs and required primary member/Regional Focal are validated before terminating the old Temporal run and deleting its Cosmos lifecycle. Existing skipEmail and properties inputs are preserved. A later Temporal start failure after cleanup remains a pre-existing non-atomic reset limitation.
- The Temporal FA worker required no changes; it already forwards internal to the workflow instance and still creates APFS/AEFS monitoring after successful setup completion.

## Verification

- Added 17 regression tests; all 65 tests in timerProcessFmSetupDeadlines.test.js passed. Six new cases were demonstrated to fail before implementation.
- ESLint passed for both changed files; git diff --check passed.
- Related-suite coverage: statements 88.11%, branches 73.80%, functions 60.65%, lines 92.85%. The coverage command exits nonzero because function coverage is below the repository's 80% threshold.
- An isolated baseline run using the original source and original 48 tests confirmed existing coverage failures: branches 68.97% (threshold 70%), functions 59.32% (threshold 80%), lines 92.43%. No coverage thresholds were changed.
- Validation used mocked Cosmos, M3, and Temporal boundaries. No live project workflow was reset or created during verification.

Changed source: m6-functions/src/functions/job/timerProcessFmSetupDeadlines.js.
Changed tests: m6-functions/__test__/functions/timerProcessFmSetupDeadlines.test.js.

## Pull request

- [PR #101042 — fix(fa-setup): reset migrated projects as internal workflows](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/101042)
- Source: `fix/fa-reset-migrated-internal`; target: `dev`.
- Commit: `9e2df6e5466eccfeb806a9b5f81a03471524b0be`.
- Active, ready for review, merge check succeeded; auto-complete is disabled. Markdown description was verified after creation and includes the test results and existing coverage limitation.

## Alternate assignment refresh — 2026-10-07

FA reset now resolves current published active/nominated FM alternates from core/fm-team for both fresh and replacement starts, including migrated projects without completed nomination. Empty/old historical inputs no longer determine completion eligibility. Lookup failure blocks reset before cleanup. See [[M6 FA Setup Reset Alternate Resolution]].
