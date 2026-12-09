---
project: Receiptify
type: implementation-plan
status: executing-local-live-gates-pending
created: 2026-09-28
updated: 2026-09-29
tags: [receiptify, planning, tasks]
---
# Implementation plan

Planning produced 39 tasks in 13 dependency-ordered batches. The user then explicitly requested incremental-implementation auto. Local source, pinned dependencies, migrations and verification now exist; tasks/todo.md contains an evidence/status table and selectively completed local tasks. Live provider checks are not complete. Git initialization was rejected by automatic approval review; no commits exist.

The managed merchant/branch/tag extension added T40–T55 in five delivery phases after user approval on 2026-09-29. The guarded reset/foundation, core autocomplete, prompt, AI pending and alias paths are locally implemented; catalog management/merge and authenticated E2E remain pending.

## Managed catalog extension order

| Phase | Tasks | Checkpoint |
| --- | --- | --- |
| N1 | T40–T42 | Guarded local reset, catalog RLS and atomic transaction persistence |
| N2 | T43–T47 | Catalog API/management, accessible autocomplete and manual merchant/branch/tag flows |
| N3 | T48–T51 | Packaged Markdown prompt, catalog extraction contract, pending AI values and alias learning |
| N4 | T52–T53 | Atomic merge/deactivate/rename and canonical merchant/branch/tag reporting |
| N5 | T54–T55 | Direct security/browser verification and implemented-design documentation handoff |

See [[02 Wiki/Projects/Receiptify/catalog-system-design|Managed catalog system design]]. No migration may auto-delete data; current local transaction test data can be reset only by the planned explicit loopback-only command after plan approval.

## Delivery order

| Batch | Tasks | Checkpoint |
| --- | --- | --- |
| A | T01–T03 | Report contracts, Gemini free-tier and real Discord archive feasibility |
| B | T04–T06 | Runnable SPA, Biome and test harness |
| C | T07–T09 | Design primitives, data providers, protected workspace schema |
| D | T10–T12 | Authorized Google login, isolation tests, accounting contracts |
| E | T13–T15 | Manual create/list/itemized transaction flow |
| F | T16–T18 | Revision edit, Trash/restore, audit and Admin settings |
| G | T19–T21 | Tags and monthly reports |
| H | T22–T24 | Independent tag amounts, merchant/item exploration, direct API security gate |
| I | T25–T27 | Private Storage, browser compression and web upload |
| J | T28–T30 | Durable queue, Gemini extraction and editable review |
| K | T31–T33 | Atomic confirmation, safe original cleanup and Discord identity linking |
| L | T34–T36 | Signed household import, retained image-bearing message and failure recovery |
| M | T37–T39 | Responsive browser/security verification and documented delivery |

Each task lists acceptance criteria, verification, dependencies and no more than five estimated primary files. Split expanding work rather than bypassing limits. Commands/tests are prospective until scaffolding creates them; mocks do not prove live provider or database/Storage behavior.

## Decisions and risks

Existing product rules remain authoritative: private/shared isolation, VND/Vietnam months, transaction/item tags, before/after discount metrics, no transaction voucher allocation to items, explicit mismatch acknowledgment, manual Save confirmation, Gemini free only, browser compression and no Discord deletion.

Tag units were clarified by the user and tested; exact integer VND with explicit mismatch warnings is implemented. Controlled provisioning, one-use Discord linking and durable queue/scheduler code exist. Private authorization has direct local API/Storage evidence; real Google/Discord/Gemini and hosted scheduling remain live gates. A dedicated multi-tag filter UI is not part of current individual-tag reports.

Storage growth management and database/image backup are deferred [[02 Wiki/Projects/Receiptify/technical-debt|TD-001/TD-002]]. Basic quota failures, permissions and safe image replacement are not deferred. Missing live credentials or local tools are recorded as unverified prerequisites, never marked as successful checks.

## Sources and related pages

User planning-skill requests 2026-09-28 and 2026-09-29; repository `tasks/plan.md`, `tasks/todo.md`, `docs/spec.md`, `docs/catalog-system-design.md`, ADR-004 and `AGENTS.md`. [[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/catalog-system-design|Catalog design]] · [[02 Wiki/Projects/Receiptify/architecture|Architecture]] · [[02 Wiki/Projects/Receiptify/open-questions|Open questions]] · [[02 Wiki/Projects/Receiptify/security-and-access|Security]].
