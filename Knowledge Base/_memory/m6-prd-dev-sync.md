---
name: m6-prd-dev-sync
description: Production-to-development synchronization spans four repositories.
type: project
modified: 2026-11-18T00:00:00+07:00
---

Production-to-development sync uses `merge/prd` created from fetched `origin/dev`, merges fetched `origin/prd`, and targets `dev` in each of `m6`, `m6-functions`, `m6-reference`, and `sovops-m6-default`. The worker belongs to Azure DevOps project `standard-task-execution-pattern`; the other three belong to `itd-sovops`. **Why:** the repositories have independent histories and project ownership. **How to apply:** preserve existing local work and any in-progress merge; use separate worktrees where possible, never force-push or complete the PR without authorization. On 2026-11-18 the Functions checkout already contained a merge in progress on `merge/prd`, based exactly on fetched dev; its merge head was an ancestor of current prd, requiring completion followed by merging the newer production tip. Related: [[m6-prd-pipeline-dependencies]].
