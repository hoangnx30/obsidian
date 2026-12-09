---
name: m6-audit-created-at
description: Audit chronology uses createdAt seconds with legacy _ts fallback
type: project
modified: 2026-11-18T10:00:00+07:00
---

Audit trails use `createdAt ?? _ts` in Unix seconds for display, sorting, history reconstruction and report filtering. **Why:** Cosmos `_ts` changes when records are rewritten/imported and can reverse audit chronology and From/To values. **How to apply:** reuse existing `nowInSeconds()` in Functions/worker rather than adding a duplicate `timeInSecond()` helper; preserve explicit or stable-ID audit creation timestamps. Functions shared Cosmos helpers stamp new idless audit records only; historical imports/existing ID-bearing trails remain unchanged. Report pagination merges bounded indexed createdAt and legacy _ts chunks with independent `{createdOffset, legacyOffset}` cursors; advance only emitted records and keep the same `from` boundary. Never refetch a growing history prefix or page by _ts then sort only the returned page. Frontend/Functions report contracts must ship together. Related: [[M6 Audit Trail Creation Timestamps]].

For this audit timestamp task, the user explicitly requested removing all README.md changes from frontend PR111855, Functions PR111856 and worker PR111852. **How to apply:** keep these PRs README-free; retain behavior documentation in this knowledge base and PR descriptions, not project READMEs.

Production promotion uses separate branches from frontend/Functions `origin/prd` and worker `origin/main` (the user's previously confirmed worker production target). MAIN currently has only task/disbursement audit writers; do not introduce DEV-only pre-closing, final-APFS or reassessment services just to transplant their audit changes. Preserve PRD reassessment confirmation row `+1` ordering while replacing its raw `_ts` with `resolveTimestamp(record)`.

Published production audit PRs: frontend111860→prd (`3ed051331342fa3860dd7486b12d0921b2cb74aa`,35files), Functions111859→prd (`1852b4f0923b676122593894a28529ebdec7aefc`,4files), worker111858→main (`92a6c49a29b5bc294678a86235244e71eba300f4`,2files). Remote targets/scopes/README absence verified. Candidate suites2229/3108/1037 passed; builds, normal hooks and actual-source/local Cosmos smoke passed. Frontend/Functions deploy together; no merge or deployment performed.
