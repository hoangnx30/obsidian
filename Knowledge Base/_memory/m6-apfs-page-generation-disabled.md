---
name: m6-apfs-page-generation-disabled
description: Only reminder-letter generation is disabled on the APFS monitoring page.
type: project
modified: 2026-11-23T00:00:00Z
---

User clarified on 2026-11-23: disable **only reminder-letter generation** from `ApfsSubmissionReviewMonitoringComponent`. **Why:** the original change removed other document generation too broadly. **How to apply:** preserve deferment response letter, deferment memo (including resubmission regeneration), and follow-up generation. Keep shared service/backend/Temporal, constructor accounting loading, shared generator accounting guards, and SignalR ready-refresh handlers unchanged. PR112374 was corrected in place; the initial all-document-removal verification does not prove the clarified scope. Related: [[M6 Project Workflows]].

Updated [DEV PR112374](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112374) in place with correction commit `22d903dd14b081a5ff1b16d8e22eb6ed381c4399`; initial `588ca08a6` removed too much and is superseded by the net reminder-only diff. Azure confirms corrected title/body/source commit, Active/non-draft, target `dev`, two APFS files and successful merge preview. Corrected verification: 120 focused / 3,054 full tests (17 skipped), production build, scoped checks, normal hooks, and actual-source four-stage smoke preserving the three other documents. The owned local APFS diff is corrected too; unrelated FM Readiness changes remain untouched. No auto-complete, merge or deployment.

DEV PR112374 is now merged as `329723cd20c91d2283a508811a88fbcc1de305bf`; Azure records source-branch deletion. For the requested PRD backport, use the **net reminder-only diff** from `627049c9b` to `22d903dd1` (or the merged PR), never the initial broad-removal commit alone. Publish from current `origin/prd` without unrelated DEV changes.

Published [PRD PR112380](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112380), commit `9f5445ef096edeffdd6d3d387d3098311b744490`, branch `fix/apfs-disable-reminder-generation-prd`, based on current PRD `2a88316ee5491eefed39e797077df5d7253a9142`. Exactly two APFS files; reminders only. Fresh PRD checks: 120 focused / 2,238 full tests (21 skipped), build/scoped checks/hooks and four-stage smoke pass. Azure confirms Active/non-draft, expected source, `prd` target and successful merge preview. No auto-complete, PRD merge or deployment; original local edits untouched.
