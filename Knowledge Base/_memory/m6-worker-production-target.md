---
name: m6-worker-production-target
description: Temporal production PRs target main, not prd.
type: feedback
modified: 2026-11-26T08:40:19.906Z
---

The user corrected the production target for `standard-task-execution-pattern/sovops-m6-default`: Temporal worker production PRs must target `main`, not `prd`. **Why:** worker production routing differs from the Functions/frontend branch convention. **How to apply:** explicitly use `refs/heads/main`, base the feature on the current main commit, and inspect the resulting feature-only diff before publishing. Do not copy a generic prd target across repositories.

On 2026-11-26, comparing wrong-target PR112871's prd-based source against main would include43 files and unrelated identity-spike scripts. The correction extracts only the reviewed17-file monitoring delta and applies it to main e30b6da1, preserving main's fiscal-year/start-stage/identity behavior. Do not simply retarget that old branch or bring unrelated prd changes into main. Docs/scripts stay excluded for this feature as the user requested.

See [[m6-future-monitoring-ref-doc-guard]], [[m6-prd-pipeline-dependencies]] and [[M6 APFS AEFS Audited Core Deletion Feasibility]].

Replacement [worker PR113190](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113190) is Active/non-draft, targets `refs/heads/main`, has successful merge preview and auto-complete off. Source is `2855a9b20e787f701df5c795675f71aa25fcd471`, parent main `e30b6da1bdd92631486739d6909b0248495941b0`. Azure confirms exactly17 runtime/test files and no docs/scripts/platform/package changes. Wrong-target112871 is Abandoned with a replacement link. Functions112870 and frontend112872 were observed Completed into prd; their historical descriptions were preserved.

Main-based build and1291 tests pass with7 skips. Seven real isolated Temporal cases cover main/historical/current replay plus cleanup gating. A new retry regression failed on duplicated workflow-start IDs, then passed after merging recovered and existing monitoring by ID. Scoped lint has0 errors/10 warnings. No merge/deployment or live timestamp normalization was performed; known DEV date-format Bug1563478 remains separate.
