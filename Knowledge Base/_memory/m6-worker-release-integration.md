---
name: m6-worker-release-integration
description: Rebased release needs feature-specific notification and audit integration
type: project
modified: 2026-11-26
---

Worker `release/prd-26-nov-v1` rebased onto main at `268cbf8b` needs feature-specific portions of DEV `93f6a4fc` and `161e91a7`: pre-closing `createNotificationOnce` fixtures with intent/revision IDs, Final APFS FYA/FYI notification retention, and `createdAt ?? _ts ?? nowInSeconds()` in both feature audit writers. **Why:** production backports intentionally excluded features absent from main when they were authored. **How to apply:** port only missing feature hunks, not whole DEV commits. Preserve explicit zero timestamps and saved read state. Local repair passed 1330 tests with 7 existing skips, build, scoped lint/format and eight compiled-service in-memory smoke cases. Operator requested excluding README from the commit.

Local release and remote `8c1ec74c` diverged through the user's rebase. A normal push cannot advance that remote. **How to apply:** require explicit approval before rewriting the remote with an exact-SHA force-with-lease; do not merge away the user's rebase intent or force-push implicitly.

Related: [[m6-audit-created-at]], [[m6-task-notification-lifecycle]], [[m6-worker-production-target]]. Full evidence is in [[M6 Operations and Testing]].

## Publication

Operator selected publishing a new branch rather than rewriting the release. Commit `4038b2938d047cb02e21d6eadaa7c03778a94be5` (`fix(apfs): restore release notification and audit integration`) contains exactly the two service and two test files, with README restored to HEAD. Normal push created `fix/prd-26-nov-v1-apfs-integration`; local checkout tracks that branch. Remote readback confirms this exact SHA and unchanged release SHA `8c1ec74c83b07256e8e7d7e59c47ae72046289be`. No force-push, PR or deployment.

## Release PR

[PR113211](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113211) targets `release/prd-26-nov-v1` from `fix/prd-26-nov-v1-apfs-integration-release`, commit `7360e6bbf51007d1c8c6f5f2501a10c0a8c72055`. **Why:** using the earlier rebased branch directly would include main monitoring changes beyond the four-file fix. **How to apply:** branch from target `8c1ec74c`, cherry-pick only repair `4038b293`, verify the resulting PR's four changed files and exclude README. Release-based suite passed 1268 tests with 7 existing skips; build and scoped lint/format passed. Azure readback confirms Active, non-draft, successful merge preview and exact source/target heads; auto-complete explicitly disabled. No merge or deployment.
