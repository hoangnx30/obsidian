---
name: m6-reassessment-confirm-stale-snapshot
description: Legacy rating Confirm can publish a stale raw snapshot.
type: project
modified: 2026-11-05T08:46:23Z
---

Incident1544580, project E-056223-001: legacy FM Reassessment optimistically marked pageData unconfirmed before persistence/reload synchronized fmaSignal, while Confirm read that stale raw snapshot. **Why:** undefined preMitigationRiskRating disappeared from serialized publish while confirmation became true; exact deployed-code replay matched audit, though original historical HTTP timing was not captured. **How to apply:** active dev PR110024, commit b7bc491a7 on `fix/1544580-reassessment-confirm-race`, serializes both FMA-level mutations, synchronizes acknowledged raw records/created IDs before unlocking, and preserves published-only reads. Focused21/full2,301 tests pass (17 existing skips), build/lint and real-control isolated browser smoke pass. User owns existing-data repair; no production changes, merge, auto-complete or deployment performed. See [[M6 E-056223-001 Reassessment Confirm Race]] and [[M6 FM Reassessment Confirm Button State]].

User requested code-only PRs targeting `dev` and then `prd`. DEV PR110024 uses b7bc491a7. PRD PR110025 uses a95941e0c, cleanly cherry-picked onto prd2148de897 in `/tmp/m6-1544580-confirm-race-prd`; exactly six files, no unrelated DEV merge. Fresh PRD focused21/full2,148 tests pass (21 existing skips), build/lint and actual-source delayed-reload/failure/retry smoke pass. Both PRs active/non-draft and mergeable at readback. Keep production data repair with the user; no merge, auto-complete or deployment.
