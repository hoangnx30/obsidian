# M6 Knowledge Index

## Project Overview

- [[M6 Browser SSO Persistent Profile]] - OMP/Codex persistent profile aligned; live MCP launch blocked by another profile owner. Same-context login reuse verified historically; restart/headless reuse unverified.

- [[M6 Neovim Snacks Explorer Environment File Visibility]] - Correct Snacks option nesting to show .env variants without showing all Git-ignored files.

- [[M6 OrbStack to Kiri Docker Migration 2026-12-07]] - Kiri Cosmos rollback completed for M3/M6 original images; both ready on PG16 with persisted volumes; unused PG18 volume/backups deleted by request.

- [[M6 PRD to DEV Synchronization 2026-12-10]] - Conflict-free DEV PRs115035/115036/115032; full suites and Redis/audit native proof, production untouched.

- [[M6 PRD to DEV Synchronization 2026-11-18]] - Four merge/prd→dev PRs111844/111845/111840/111846; semantic resolutions, full suites and local Temporal replay.
 
- [[M6 Mary Bernus Production App Roles]] - Azure CLI verification: viewers, readers and reviewers via groups on 2026-10-30.

- [[M6 Mohammod Chowdhury Production App Roles]] - Azure CLI verification: viewers and readers via groups on 2026-10-23.

- [[M6 Khurshid Narmatov Production App Roles]] - Azure CLI verification: viewers, readers and reviewers via groups on 2026-10-21.

- [[M6 Dong Yan Production App Roles]] - Production readers via SovOps Readers (Staff); project-specific Project Analyst authorization is separate.

- [[M6 Raushania Sibagatulina Production App Roles]] - Azure CLI verification: viewers, readers and reviewers via groups on 2026-10-20.

- [[M6 Sohib Akramov Production App Roles]] - Azure CLI verification: readers via SovOps Readers (Staff) on 2026-10-20.

- [[M6 Dulguun Byambatsoo Production App Roles]] - Azure CLI verification: viewers, readers and reviewers via groups on 2026-10-19.

- [[M6 Elbek Yusupov Production App Roles]] - Azure CLI verification: viewers, readers and reviewers via groups on 2026-10-16.

- [[M6 SZM Production App Roles]] - Azure CLI verification of SZM production app roles: viewers and readers via groups, as of 2026-10-15.

- [[M6 Sovereign Operations Management]] - Project home and system summary.
- [[M6 Architecture Overview]] - Frontend, Functions, Temporal worker, document service, and reference-data boundaries.
- [[M6 Project Country and Region Lookup 20261208]] - Production266 entries become154 unique projects across31 country codes; region/country-group summary and verified CSVs. E-049456-002 lacks project.regionId despite FSM/RMI mappings toPARD.
- [[M6 OpenWiki Source Summary]] - Summary of the local OpenWiki source material.
- [[M6 Operations and Testing]] - Release PR113211 uses target-based7360e6bb, exactly4service/test files, no README.1268tests/build/lint pass; Active, clean merge preview, auto-complete off.
- [[M3 Azure Functions Timer Timezone]] - Live DEV/TST/FIX/REG/PRD have no timezone overrides; production Flex timers use UTC, with manual Manila offsets.
- [[M6 PRD HTTP Function Outage 2026-11-24]] - HTTP stopped12:32UTC; platform5xx, timers alive; authorized15:48UTC restart denied by RBAC, still timing out.
- [[M6 PRD HTTP Function Outage 2026-11-27]] - Signed pre-handler HTTP timeout after idle drain; ARM408. Terraform sovops repo exports references/workers, not the Flex host; M6 workspace sovops-m6-prd. Always Ready empty; package storage private-only. Activation/network cause remains unproven.
- [[M6 Audit Trail Creation Timestamps]] - Worker timestamp backport92a6c49/Completed PR111858 is on main. DEV161e91a7 additionally touches Final APFS1547307/1547385, whose service implementation is not on main; do not confuse the two features. Unix-second createdAt, legacy fallback, history reconstruction and mixed-record pagination.
- [[M6 ORCA Azure DevOps Environment]] - Valid PAT versus missing desktop startup environment; safe restart procedure and API verification limits.
- [[M6 Techtalk Ideas]] - Company-wide techtalk angles for M6, including durable workflows, workflow-aware frontend architecture, AI/document intelligence, and migration tooling.
- [[M6 Temporal Techtalk Deep Dive Outline]] - Review draft with speaker feedback: 15-20-minute AEFS deployment case or 30-minute multi-case talk covering partial writes, HTTP Updates and replay; requires confirmed diagnosis/recovery evidence.
- [[AgentMemory Persistent Memory for Coding Agents]] - Local capture, search, recall, replay, and shared MCP/REST memory for coding agents; comparison with the curated M6 wiki.

## Design

- [[M6 Frontend Layout and Scroll Ownership]] - Fixed-header layouts and navigation gutters; [DEV112778](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112778) and isolated [PRD113101](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113101), both README-free.
- [[M6 Angular Route Layout Audit]] - Route coverage, production backport compatibility,245 production tests and actual-component smoke; authenticated production-route limits remain explicit.

- [[M6 Cost Estimates Requirements Review 1560863]] - Async initialization loading [DEV PR114044](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114044), commit b8c2ded. Verified six-file scope,77 logic checks/four rendered smoke scenarios; SSO/screenshots and PR CI remain unconfirmed.
  - Before task1570153, uploads used the configured library root with UUID filenames. No existing file migration is included.
  - Task1570153 SharePoint folders are published in frontend [DEV114103](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114103), API [DEV114101](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/114101) and worker [DEV114102](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/114102). Active/non-draft, exact12/5/5-file scopes and task links verified. Per-document folders/original filenames,341/122/135 checks and seven native scenarios; CI/live provider/SSO not certified, no deployment.
  - Legacy proof preview4283 exited with missing temporary inputs. App4200 still had a listener; no restart or authenticated-health claim.
  - Task1570654 frontend[114447](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114447), API[114446](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/114446) and worker[114503](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/114503) are merged into dev. Authorized frontend[462425](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=462425) now deploysb5608ef to DEV; actual checkout/tests/build/deploy verified, other environments skipped. API462392/worker462391/reference461976 already deployed correct versions. SAST aggregate warnings remain; no workflow reset or post-deploy RF-ownership certification.
- [[M6 Cost Estimates Document Bug Fixes 1570563 1570135 1570559]] - DEV frontend114485/worker114486;200/141checks, builds/lint/reviews; exact6/7-file scopes and links verified, CI/tenant not certified.
- [[M6 Cost Estimates Returned Submission Links 1570032]] - DEV[114502](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114502),481a431; five-file scope,106 checks,12 native checks/build/lint/review, links/screenshot verified. CI/tenant not certified.
- [[M6 Cost Estimates Assignment Notification Actor 1566976]] - RF portrait DEV114539 merged. Follow-up DEV[114603](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114603),c755f66 removes Cost-only styling in two files; rendered parity/11 behavior checks, build/lint and screenshot readback pass. No merge/deploy/SSO acceptance for follow-up.
- [[M6 Cost Estimates Reassign After Accept 1572859]] - DEV PRs114610/114608/114607/114609 merged; dev deployed DEV/REG via462795/462794/462785/462786. All eight deploy stages pass; worker Ready/new shells verified. Snyk, skipped API tests and SSO/readback limits remain.
- [[M6 Cost Estimates Upload Site Lookup 1566794]] - Availability base DEV114725; ready missing-list follow-up DEV[114744](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114744),2f0acf9. Exact3 files,147 focused/3401 full/17 skips/5 rendered/build/lint and screenshot bytes verified. No follow-up merge/deploy or tenant repair.
- [[M6 Cost Estimates Document View Mode 1573065]] - Gladys tagged in20431888 to confirm original-file edit prohibition and coordinate SharePoint permission support. Local action=view candidate passes111 checks; actual Office access403, no ACL enforcement or resolution claim.
- [[M6 Cost Estimates Task Sender and Status 1573402]] - Frontend114694 merged; reference114692/worker tests114693 published. DEV unit-only follow-up114699 drops stale wording assertion; full3352pass17skip/focused23/lint pass. No follow-up merge/deploy/CI-green claim.
  - Ready DEV[114742](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114742),f4dad40 fixes initial `not-started` RF precedence. Exact3 files, durable bug link and screenshot bytes verified;262 focused/full3400/17skip/build/lint/3 rendered scenarios pass. No merge/deploy or stored-data change.
- [[M6 Cost Estimates UI Feedback 1570672]] - DEV[114684](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114684),142a56a; exact four-file banner/delete-confirmation/toast fix.81 tests,9 native checks/build/lint/style pass; task link/four screenshots verified. CI/tenant not certified, no merge/deploy.
  - URL info tooltip follow-up DEV[114745](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114745),7ec2a1e. One local placeholder deletion; actual Add/Edit rendering and URL/type Save gates, post-rebase app build/lint and screenshot bytes verified. No merge/deploy or tenant save/upload.
- [[M6 Cost Estimates Production Refresh 20261208]] - Updated existing PRs113624/113623/113622→prd and113629→main, heads16372c515/fc56ed68/8dc80e6/f4457c8. Exact60/59/19/47-file scopes, descriptions, original links and seven attachment bytes verified. Final2641FE/1554worker/8199reference checks and native HTTP/Temporal/SDK/UI proofs pass; API baseline Redis failure, activation/audit/provider limits remain. No merge/deploy.

- [[M6 Workflow State Ownership Proposal]] - Proposed Temporal execution ownership, domain-data persistence and Cosmos read projections; current-source evidence, consistency risks and migration constraints.

- [[M6 Figma Design Inventory]] - Read-only inventory, project OAuth boundary and authenticated Codex MCP access when tools are not mounted.


## Workflows
- [[M6 Overview Reassessment Agency Ratings 1571515]] - Overview115044 completed; PRD115137 isolates annual Reassessment ratings and preserves actions/audit. 2,418 tests and native replay pass; no deploy.
- [[M6 Workflow Task Notification Linkage Audit 2026-12-03]] - Production frontend114551/API114552 target prd; worker114550 targets main. Feature-only4/33/18-file ports retain legacy FE reads; production checks/native equivalence/reviews pass. No merge/deploy/backfill.
- [[M6 Cost Estimates Administration Active Trigger]] - Cost Estimates supports initialization for Administration/Active projects, subject to financing, Loan Closed, applicability, primary FMS and deduplication checks.
- [[M6 Reassessment Sources and Frozen Action Tables 1554921 1556152]] - Action-table freeze/headings integrated into existing reassessment PRD111833 at3d3e8cfc9; standalone112600 retained. Native/build/11checks pass; existing UCSR suite failure explicitly recorded.
- [[M6 FM Readiness Preapproval Editing Incident 1556033]] - DEV112002 merged; PRD112161 open, production lock API preserved; 2,236 PRD tests and browser smoke passed.
- [[M6 E-051073-003 AEFS Failed Activity Reset]] - Reset118 recovered activity18; live PRD audit confirms current review task plus one stale In Progress task and12 complete trail entries; no cleanup performed.
- [[M6 E-048186-008 FA Setup Reset Diagnosis]] - User confirms no active API instance; actual-source smoke proves Reset mistakes accepted202 readiness timeout for success; Temporal state unverified.
- [[M6 E-050285-002 FA Monitoring Creation Failure]] - DEV Bug1563478; string createdDate blocks reconciliation. Scoped financial-accounting normalization script verified locally; not executed live.
- [[M6 Regional Focal Resolution]] - Notifications restored in DEV112678 / PRD112682; cache fixes retained; fresh PRD3113 tests/HTTP proof, not merged/deployed.
- [[M6 E-049450-015 FA Setup Stale Assignment]] - FA Reset primary/QA fix: DEV PR109982, PRD PR109988; two-file scope, no README; PRD baseline timeout disclosed.
- [[M6 Notification Tabs and Read State Ticket 1558449]] - PRD backfill dispatch restored from DEV in PR113377 → prd, sourcebb7d8ce2. Three-file scope,271 utility tests and local HTTP proof pass; inherited UCSR full-suite failure reproduced on baseline. No merge/deploy/backfill.
- [[M6 Notification Tabs and Read State Technical Design]] - Optional configured category first, then final-title prefix, otherwise All-only. Preserved history, production ETags/opaque IDs and separate dry-run legacy migration.
- [[M6 Ruth Production Notification Visibility 2026-12-01]] - PRD stores 11 FYA for Ruth; deployed Chrome UI replay shows All11/FYA11/FYI0. No relevant missing dev code proven; Ruth's actual SSO request remains unobserved.
- [[M6 Historical Notification Read State and Retention Ticket 1565502]] - PRD114532/114533 promotion and v7 manual repair.8-Dec viewer recovery proves4317 report/API/browser healthy;4318 is stale v2 despite current HTML. Validate /api/report before reuse; no report regeneration/repair.
- [[M6 Inactive Task Notifications Ticket 1526724]] - User-merged revert deployed dev→DEV/REG via452132/452134/452133; all deploy stages succeeded, frontend/worker SAST findings and Functions test-skip/health limits recorded.
- [[M6 FM Reassessment Revamp Ticket 1535931]] - Four approved tasks integrated on one review branch per repo. UTC selected-PAP ownership, creation, overdue edits and Accept deletion/audit implemented; native viewer proof, passing FE/reference checks and existing backend/permission limits recorded.
- [[M6 FM Reassessment Notification Destinations]] - Notification/My Task/mail routes backported into existing PRD111833/111831 and MAIN111830; production-source native/mail proofs pass, Functions CI coverage blocked; no merge/deploy.
- [[M6 E-053264-001 APFS Upload Permission Investigation]] - Deployed completion-state leak reproduced: switching completed APFS to a migrated record without isUploadCompleted disables authorized upload; proposed correction verified in memory.
- [[M6 FA Split Identity Plan from Dev]] - Always-on FA split identity: Functions PRD110882, corrected worker MAIN110888; prior worker PRD110883 already merged and retained; exact backports/replay/Cosmos evidence.
- [[M6 AEFS Approved By Display Logic]] - E.4 response rendering, actor persistence on Complete AEFS Review, distinction from Verify, and APFS parity with missing-row behavior differences.
- [[M6 E-057176-001 FA Complete Assignment Mismatch]] - Production task assigned to unmapped 486872 while active primary Dulguun uses Entra caf2d38e; replacement reset preserves the mismatch.
- [[M6 FA Setup Reset Assignment]] - Reset initiator versus task recipient, primary-member sources, and overdue unlock escalation; live instance verification pending.
- [[M6 APFS Deferral Entity FM Risk Rating]] - Deferral Assessment fetches core/agency controlRiskRating for the matching project and agency from FM reassessment; ticket #1510980 removes the year filter (dev PR 107373; prd PR 108273).
- [[M6 AEFS Replay Across Audit Letter Actions]] - Exact failing 265-event replay and fresh-worker local approval/send-submit proof; fixed replay remains compatible across later actions.
- [[M6 Five Production AEFS Replay Failures]] - Repeated replay with incompatible code reproduces TMPRL1100; exact 94d1d482 history walkthrough and live-auth boundary.
- [[M6 AEFS Reupload With Existing Review Records]] - Reupload merges by exact review ID, preserves manual/completed state and leaves unmatched rows; fresh-review reset requires a separate rule.
- [[M6 AEFS Audited Workflow Cleanup and Fresh Reset]] - Data-only direct hard-delete API cleanup by aefsMonitoringId with --execute and visible errors, taskId-scoped notifications, visible summary, scoped review/audit deletion, automatic backup and fresh monitoring reset; no Temporal lifecycle operations or automatic restart.
- [[M6 Temporal Patching Mechanics]] - History-based patch selection, inline bug fixes/recovery, staged retirement and AEFS intermediate-marker compatibility.
- [[M6 E-059111-001 AEFS Reverse Replay Mismatch]] - Production diagnosis of an intermediate unmarked AEFS history: upsert recorded before compatibility guard; review signal blocked by reverse TMPRL1100 mismatch.

- [[M6 Temporal Advanced Knowledge Catalog]] - Official-docs catalogue of 23 advanced topic groups beyond the previous 45-page talk, separating absent topics, deeper treatment, M6 evidence and feature maturity.
- [[M6 Temporal Running Workflow Code Changes]] - How deployed worker code reaches running Temporal executions, when to use `patched()`, and how to separate replay compatibility from historical data repair.
- [[M6 Project Workflows]] - APFS reminder-only generation removal: DEV112374 merged, PRD112380 open; other generation preserved.
- [[M6 Project Analyst Workflow Authorization]] - Frontend and V2 API fallback authorization for project analysts without an M6 application role.
- [[PPRA Decline Action Visibility]] - Decline button visibility for FM Review Manager and FM QA Reviewer in PPRA, FMA, and FA review.
- [[M6 Accept Review Returned QA Gating]] - Accept Review gating for returned QA workflows.
- [[M6 Migrated Project Workflow Bootstrap Plan]] - Workflow bootstrap behavior for migrated projects.
- [[M6 Migrated FM Workflow Batch Optimization]] - Batch optimization for migrated FM workflow processing.

## APFS and AEFS

- [[M6 APFS Reconciliation Excel SharePoint URLs]] - PRD APFS/AEFS and recon preserve Graph webUrl; folder mappings differ, local comparison passes.

- [[M6 APFS Upload Processed FMS Notifications]] - M6 and M3 notify primary FMS after successful processing, not the visible Complete Upload action; local actual-source smoke and delivery limits.

- [[M6 E-051337-001 APFS Failed Workflow Restart Diagnosis]] - Authenticated PRD history: one terminal Failed run after null team-leader lookup; no active same-ID run. Actual rejected start flag/deployed policy not yet captured.

- [[M6 Incident 1540300 ML Section C Reprocessing]] - Dev merged; PRD110791/110792 open with baseline timeout disclosed; local one-row C import JSON exported with reference-label fallback warning, no DB write.
- [[M6 Incident 1540300 BA Clarifications]] - Historical26scenarios plus approved replacement, warning, safe empty/error handling, review reopening and strict ML scope.

- [[M6 APFS AEFS Deleted Document Visibility]] - Fetch soft-deleted metadata but expose active documents only; dev110653 completed, PRD110791 open with full frontend/build/lint proof.

- [[M6 APFS AEFS My Tasks Missing Reviewer Metadata]] - Corrected QA expectation: user confirms null upload receiver means All Tasks only; strict reviewer filtering passes current-Chrome fixture checks and 96 logic tests.

- [[M6 APFS AEFS Due Date Reconfiguration Concerns]] - Work item 1513289 rev63 and all 11 comments reviewed; FY2026 exclusion confirmed, stakeholder follow-up resolves Reset access, paused letter scope and provisional tooltip; local implementation and current-Chrome E-043197-013 E2E passed; fixed nonexistent instance-audit write, preserved 22 excluded records and task IDs/flags; 226 backend tests pass, no push. Production backfill not required.

- [[M6 APFS AEFS Audited Core Deletion Feasibility]] - Worker PR113190 merged into main as e8e9465e1; wrong-target112871 Abandoned. Functions112870/frontend112872 observed Completed into prd. Separate timestamp fix161e91a7 is not an ancestor or whole-patch equivalent on fetched main; its linked final-apfs-declaration-service.ts is absent from main's tree.
  - Fresh dev check27-Nov: frontend5e9f21e34/Functions82eef72c contain manual-delete snapshots and deleted-item display with project-scoped queries. Actual-source APFS/AEFS in-memory delete-to-render smoke passes; REG1005709-000 deployment/data not verified.
  - REG1005709-000 authenticated27-Nov: two completed DELETEs exist but APFS's deployed live-ID filter hides them; its config also omits agency lookup context. Project-only read renders DELETEs. Dev45ee8b5a8 removes that branch; legacy Updates lack projectNumber.
  - [Release PR113318](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113318) → release/prd-26-nov-v1, cb063a61, four frontend files. Names/DELETEs plus legacy Updates verified; release2393/dev3092 tests and builds pass. Active, clean merge preview; no CI run, merge or deployment.
  - Worker owns cleanup/audit through Cosmos/Redis/Temporal without a Functions callback. Reviewed main-based scope is17 runtime/test files, no docs/scripts; build,1291 tests with7 skips and seven real replay/gating cases pass. No deployment or live timestamp normalization was performed by the assistant.
  - AEFS comparison corrects the agency-name scope: only DEV APFS bypassed the standard context path. DEV112897 now deletes that branch, with two project component/test files;80 focused tests, lint, production build and paired actual dialogs/project queries pass. Shared agency-map changes and synthetic alias tests removed; AEFS lookup behavior unchanged.
  - Deploy Functions guards/drain unfenced writers before worker; coordinate UI. Manual retry timestamp follow-up1562517 remains source parity. Cloud/full-M3/deployed histories and CI-green are not certified; prior DEV/REG455472/455473/455479 evidence remains historical.
  - PR113190 was verified linked1535924 with successful main merge preview and auto-complete off before its subsequent merge. Earlier UI/REG evidence remains historical; CI/cloud/deployed histories are not certified.

- [[M6 FA Setup Future Due Dates After Reset]] - Bug1535819 remains unimplemented on worker DEV: existing future monitoring deadlines are skipped after setup reset.

- [[M6 FA Setup Clear Due Months on Required Toggle]] - Bug1534973: clear unchecked APFS/AEFS months, persist removal and restore defaults on reselection.

- [[M6 E-051264-001 APFS Documents Permission Bypass]] - Production additional-document authorization bypass; local fix reuses Documents Upload permission, with 118 passing regression tests.

- [[M6 E-053055-001 APFS Complete Upload Missing Document Type]] - Production FY2025 Complete Upload permits active Project Analysts and requires an APFS-classified file; Complete Setup separately requires the setup task assignee.

- [[M6 Configurable APFS AEFS Due Months]] - Feature 1513289: agency-specific 6–12 month deadlines, validation, date consumers, and completed-setup-only manual backfill. DEV PRs published on 2026-10-16. Merged local work/worktrees cleaned on 2026-10-21; deployment branches retained.

- [[M6 AEFS Auditor Opinion Outside LOV Diagnosis]] - DEV bug 1515736 reproduction, raw Audit Genie answer fallback, display validation gap and provenance limits.

- [[M6 APFS Monitoring Creation APIs]] - Direct JSON upsert versus setup-derived APFS monitoring creation, authorization and workflow side effects.

- [[M6 APFS AEFS Upload Completion Actions]] - Visible Complete Upload versus hidden processing completion, stage/status transitions and APFS/AEFS handler differences.

- [[M6 AEFS Legacy Replay Versus Business Data Correctness]] - Legacy complete-aefs already upserts/calculates, but upload deadlines were overwritten; historical replay PASS does not replace current-data audit/reconciliation.

- [[M6 Temporal Replay and AEFS Patch Timeline]] - Four-version AEFS flow timeline, marker interpretation during replay, actual event89→93 mismatch, and full versus cached incremental Workflow Task processing.

- [[M6 AEFS Replay Repair Deployment Checklist]] - Conditional release readiness, repo pipeline/worker gates, read-only recovery criteria for five blocked and twelve waiting executions, and compatible fallback policy.

- [[M6 AEFS Running Replay Population Audit]] - Fresh605/605 identity/start-verified UI histories; current24 SDK PASS, exact later-action proof and corrected old593/594 evidence boundary.

- [[M6 APFS MeECL FY2026 Production Display Diagnosis]] - Production 882afb1c diagnosis: completed migrated FY2026 data is hidden by an unfinished Documents Upload workflow; raw API fields verified correct; same-project DEV displays correctly with an empty APFS workflow response.

- [[M6 APFS Monitoring eOps Redirect Conditions]] - Current Fiscal Year Ended routing predicate, raw record statuses, and unused due-date cutoff.

- [[M6 APFS AEFS Workflow ID Pattern]] - Canonical `{projectNumber}:{type}:{monitoringId}:{timestamp}` identity across API, monitoring-service, and replay-safe child-workflow starts.
- [[M6 AEFS Documents Upload Temporal Replay Patch]] - Root cause and compatibility guard for TMPRL1100 when the hidden Documents Upload completion handler changed the activity command sequence.
- [[M6 APFS AEFS Workflow Cleanup by Monitoring ID]] - Dry-run-first removal of exact APFS/AEFS workflow instances, tasks, and notifications for one monitoring ID, with confirmed Temporal termination.
- [[M6 APFS AEFS Missing Workflow Audit Script]] - Read-only audit of eligible APFS/AEFS monitoring records that lack an exact monitoring-linked workflow instance.
- [[M6 APFS AEFS Scheduled Jobs]] - Daily notification/follow-up timers, generic reminders, analytics and annual workflow trigger.
- [[M6 APFS AEFS Reminder Cross Workflow Notification Diagnosis]] - APFS/AEFS reminder jobs can render APFS/AEFS templates for FMC/FC tasks when scheduled queries match shared `documents-upload` stages without workflow-code and monitoring-id guards.
- [[M6 Manual Follow-up Letter Trigger API]] - DEV calls for generating/uploading APFS/AEFS follow-up letters versus creating overdue follow-up review tasks.
- [[M6 Future APFS AEFS Workflow Cleanup Script]] - Dry-run-first cleanup for APFS/AEFS workflow records linked to monitoring years after 2026, with guarded notification-task-Temporal-instance ordering.
- [[M6 APFS Reminder Letter Review Reset Script]] - Dry-run-first reset of APFS instances with unfinished Reminder Letter Review tasks, followed by a guarded Documents Upload restart per monitoring record.
- [[M6 FA Monitoring Workflow Start Selection]] - APFS/AEFS setup-completion selection, duplicate milestone selection and missing-effectivity recreation gap, existing-instance dedupe, start-stage behavior, and migrated monitoring precedence.

- [[M6 FA Monitoring Duplicate Year Diagnosis]] - Two-agency annual records versus actual duplicate-key creation risks; fixture reproduction and limits.

- [[M6 FA Setup Monitoring Reconciliation Proposal]] - Proposal only: monitoring reconciliation implementation reverted at user request; records earlier soft-delete scope and technical discussion.

- [[M6 APFS AEFS Monitoring Due Dates]] - APFS/AEFS monitoring creation and task-date rules, including work item 1475856's later-stage deadline contamination of completed task snapshots. Documents the withdrawn calendar-year cap and the confirmed original closing fiscal-year rule.
- [[M6 APFS AEFS Monitoring Display Source]] - APFS/AEFS display-source selection, workflow-load flicker prevention, lifecycle visibility, and strict setup-required agency filtering with the migrated visibility override temporarily disabled.
- [[M6 Legacy APFS AEFS Workflow Backfill Utility]] - Single-ID and batch controls for pre-2026 monitoring, including optional APFS/AEFS overdue follow-up suppression, preload optimization, timeout diagnostics, and migration PR history.
- [[M6 APFS AEFS Workflow Start Utility]] - Normal starter accepts migrated and non-migrated records. Standalone script restricts to non-migrated FY2025/FY2026, continues after record errors and summarizes failures; local verification only.
- [[M6 APFS AEFS Duplicate Fiscal Year Export Utility]] - Read-only CSV export of duplicate APFS/AEFS monitoring fiscal years for migrated projects.

- [[M6 APFS Task Actor Mapping]] - APFS/AEFS backend-owned From/Assignee, uploaded additional-documents display stage, definition review and draft PRs 102740–102742 into dev; original Task Monitoring retained.
- [[M6 APFS Deferment Approval Authorization]] - Authorization behavior for APFS deferment approval.
- [[M6 APFS Deferment Memo Generation]] - Deferment memo generation timing for submitted deferment approval.
- [[M6 APFS Deferment Workflow Audit Trail]] - Deferment workflow audit-trail behavior.
- [[M6 APFS Resubmission Monitoring Id]] - APFS resubmission workflow identity handling and the fixed work item 1490909 root-id document-scope leak.
- [[M6 APFS Resubmission Review Completion Header Diagnosis]] - Bug 1517411 PROD diagnosis and APFS/AEFS submission-scoped review-date fix, including APFS reconciliation and Management Letter Review headers; commits c050532e and 5a9bf0b5, 2,060 tests passed; merged dev PR 106937 and active prd PR 107671 (135 focused tests and production build passed on prd base).
- [[M6 APFS Resubmission M3 Notification]] - Diagnosis of APFS resubmission notification delivery to PTL in M3.
- [[M6 APFS AEFS Resubmission Audit Letter Plan]] - Planned APFS/AEFS resubmission transition to Audit Letter Review and Audit Letter Sent.
- [[M6 APFS Monitoring Last Updated Header]] - APFS monitoring header update behavior.
- [[M6 APFS Monitoring Developer Actions]] - Design concerns and recommended backend boundary for row-level reset and delete actions.
- [[M6 APFS Disbursement Reconciliation Header Agency]] - Header agency and FM Review Complete behavior for disbursement reconciliation.
- [[M6 APFS Complied Field Values]] - APFS complied field value handling.
- [[M6 APFS AEFS Compliance Status]] - Shared APFS/AEFS `Complied?` rule using Review Checklist E.1 and resubmission/rejection status, with PPR intentionally out of scope.
- [[M6 APFS Auditor Name Validation]] - APFS Review B.2 required-state behavior based on B.1 auditor type.
- [[M6 APFS Audit Genie Retry]] - APFS Audit Genie retry and additional-document re-run behavior, including management-letter resubmission.
- [[M6 Audit Genie Review Audit Trail]] - Audit persistence and review dialogs; APFS/AEFS Response/Comment labels now include the loaded row subsection, with fixture-backed browser proof.
- [[M6 AEFS Review Risk Item Audit Trail]] - AEFS Review risk items are persisted as `aefs-review.actionPlans`; Audit Trail now renders those nested updates as `Risk Items`.
- [[M6 APFS Submission Status Display]] - APFS submission status evidence and fixed FY2026 resubmission ancestor-document leak; 1,889 frontend tests passed.
- [[M6 APFS Documents Upload My Task Visibility]] - My Task visibility history for APFS/AEFS Documents Upload after removing the three-month due-window guard.
- [[M6 AEFS Documents Upload Permission Diagnosis]] - DEV/production browser comparison for JW5 upload gating, deployed-code parity, and the remaining production identity-hydration probe.
- [[M6 AEFS Audit Genie Retry]] - AEFS Audit Genie retry behavior.
- [[M6 APFS AEFS Follow-up Notification Dedupe]] - Follow-up notification de-duplication.
- [[M6 APFS Historical Follow-up Spawn Diagnosis]] - DEV diagnosis showing the 00:01 UTC timer created FY2020-FY2025 follow-up tasks when historical workflow suppression was absent or bypassed by the Functions legacy fallback.
- [[M6 Historical Monitoring Automation Policy]] - Proposal for explicit scheduled-automation suppression on historical adhoc APFS/AEFS workflows, with a fixed pre-2026 compatibility fallback.
- [[M6 APFS AEFS Completed Upload Notification Guard]] - Completed-upload notification guard.
- [[M6 AEFS Acceptance Letter Ticket 1423280]] - Verification status for AEFS acceptance letter formatting and content fixes in `ops-fm-doc`.
- [[M6 AEFS Audit Rejection Letter Ticket 1481127]] - AEFS audit rejection letter fiscal-year, received-date, response-date, covenant-clause, and conditional late-line contract.
- [[M6 AEFS Review Completion Project Id]] - AEFS review completion requires `projectId` in the Angular signal and Temporal workflow validation contract.
- [[M6 AEFS Stale APFS Checklist Row]] - Persisted-row diagnosis and checklist-driven filtering of obsolete AEFS review subsections.

## FM Setup and Reassessment

- [[M6 REG 1005995-000 FMAP Autosave Required Risk Rating]] - Missing read-only Risk Rating blocks whole-record validation before frequency/date PATCH; live reproduction and unchanged ETag verified.

- [[M6 Processing FMAP Setup Risk Rating Source]] - No Processing-specific CRA fallback: creates omit rating; display uses latest annual category publication by project/responsible/category, or unavailable.

- [[M6 FMAP Complete Setup Ticket 1551107]] - Current DEV G1F button enabled through direct/list entry and isolated 30-Dec date edit; served bundle newer than report, historical cause unproven.

- [[M6 10015033-000 Missing Post Nomination Workflows]] - DEV browser: nomination Completed, applicability record absent in API, no children and all Not Required switches locked; source early-return explanation, Temporal history unverified.

- [[M6 E-056223-001 Reassessment Confirm Race]] - Incident1544580: dev PR110024 / prd PR110025; fresh PRD2,148 tests pass; production data repair left to user.

- [[M6 FA Setup Stable Temporal Workflow ID]] - FA-only identity split and dev PRs 108362/108363; review flags mixed-worker nondeterminism and stale run binding after Temporal Reset as merge blockers.

- [[M6 FA Setup Reset Monitoring Options]] - FM Team completed-setup reset with optional FY2025 cleanup/recreation; ticket 1506811 does not explicitly require restoring manually deleted FY2025 records.
- [[M6 FM Team Nomination Published Retry]] - Published snapshots distinguish successful nominations from retryable incomplete submissions.

- [[M6 Financial Accounting Setup Field Usage]] - Full setup field usage map, lifecycle consumers, deadline update differences and completion validation gaps.

- [[M6 FA Setup Intermittent Auditing Standard Display Diagnosis]] - Production master API options verified complete; intermittent display cause remains unconfirmed, with fixture evidence for empty-cache and PFM ordering mechanisms.

- [[M6 FA Workflow Alternate Backfill Script]] - Dry-run-first field-selectable FA instance/task alternate backfill via patch-data, with full JSON reports and concise terminal output.

- [[M6 FA Setup Reset Alternate Resolution]] - FA reset refreshes published FM alternates for fresh/replacement starts before deleting old lifecycle state.

- [[M6 FA Setup Auditor Type Consumers]] - APFS/AEFS setup Auditor Type storage, shared master list, validation, report/export, audit consumers and patch scope.

- [[M6 FA Setup Complete Alternate Eligibility]] - FA Complete Setup allows persisted task FM alternates; scoped authorization, reset refresh and prd PRs for ticket 1510975.

- [[M6 FA Setup Ticket 1509799 Production Diagnosis]] - Confirmed save authorization mismatch: 92 production PATCH requests return 403; Alice/QMF has readers/viewers roles while UI grants project setup editing through FM team/PFFM context.

- [[M6 FM Setup Deadline Timer Performance Diagnosis]] - M3 N+1 diagnosis and implemented 100-project milestone batches for UCSR and Project Covenants; 136 tests and runtime-measurement limits.

- [[M6 FA Setup Duplicate Instance Audit Script]] - Dry-run-first cleanup that highlights and removes each eligible project's uniquely latest duplicate FA setup instance with verified Temporal and child-record safeguards.
- [[M6 Migrated FA Setup Reset Concerns]] - PR #101042 into dev; implemented migrated FA reset rules: core/project classification, internal Administration/Active workflows, no migrated deadlines, nomination fallback, cleanup ordering, and verified coverage limitations.

- [[M6 FM Team Nomination View-Only Flag]] - FM team nomination view-only behavior.
- [[M6 Local M3 Redis Import]] - Separate M3/M6 Redis stores, API refresh directions, partial mirror fields and safe local probes.
- [[M6 FM Team Status Timers]] - FM team status timer behavior.
- [[M6 FM Setup Test Controls]] - FM setup testing controls.
- [[M6 FA Setup Actual Start Date]] - FA setup actual start date handling.
- [[M6 FA Setup Due Reminder Notifications]] - FA setup due reminder notifications.
- [[M6 FA UCSR Setup Lapse Due Date Guard]] - FA/UCSR setup 30-day and 35-day lapse escalations skip notification/task creation when no source task due date exists.
- [[M6 FA Setup Overdue Spawn Timeline Diagnosis]] - REG Temporal diagnosis: repeated `processOverdueTaskSpawn` timeline entries can be harmless repeated signals when worker idempotency prevents duplicate unlock tasks.
- [[M6 FA Setup Monitoring Tab Gating]] - FA setup monitoring tab visibility.
- [[M6 FA Setup Edit Gating]] - FA setup editability and deadline processing must follow the FA setup lifecycle and current M3 effectivity, not unrelated workflow state or stale setup source due dates.
- [[M6 FA Setup Migrated Agency Source Mismatch]] - FA setup can show no rows when migrated `financial-accounting` records exist but the M3 agency-partner row source is empty.
- [[M6 FA Setup Country FM Standard Defaults]] - APFS/AEFS standards defaulting from Country FM Assessment.
- [[M6 FA Setup AEFS Loan Grant Completion Guard]] - Complete Setup requires Loan/Grant Number when AEFS Required is selected.
- [[M6 FSMA Monitoring Breadcrumb Navigation]] - FSMA Action Progress breadcrumb preserves the Monitoring tab via its query parameter.
- [[M6 FMAP FSMA Setup Notification Links]] - FMAP/FSMA setup overdue notifications must synthesize action-plan URLs instead of preserving persisted null links.
- [[M6 FMAP FSMA Monitoring Auto Not Complied Task Status]] - FMAP/FSMA monitoring tasks must not remain active after linked PAP records are auto-tagged not complied.
- [[M6 FM Reassessment Confirm Button State]] - FM reassessment confirmation state behavior.
- [[M6 FM Reassessment Migrated Publish Backfill Plan]] - Existing-record publish backfill plus the identified gap and safe design for creating missing migrated `core/fma` reassessment snapshots.

## Project Detail UI
- [[M6 E-057175-001 FM Header Published Snapshot Mismatch]] - Incident 1542260: PR109610 promotes existing dev publish schema to prd; 8,022 tests and four-payload validator smoke pass, no deployment or data retry.
- [[M6 E-055009-001 Duplicate Published Primary and Hidden Legacy Rows]] - Peter and Jack are both active published Primaries upstream and in M6; first-match header picks Peter while unresolved numeric-user rows are hidden.
- [[M6 FMAP FSMA Supporting Document Audit Trail]] - Bug 1410354: verified core/ref-doc upload and audit/core-ref-doc ownership scope; existing fix 8972d620 and local regression coverage, REG pending.
- [[M6 REG UCSR PFM Config Mapping Mismatch]] - REG UCSR/FA setup External Audit standard mapping fails when `pfm_subsection` config uses singular label while Angular expects plural.

- [[M6 PPRA Submit Lock Duplicate Project Number]] - PPRA submit lock duplicate project-number behavior.
- [[M6 Preliminary Field Edit State]] - Preliminary field edit state behavior.
- [[M6 Project Effectivity Date Source]] - M3 milestone templates and fields used to show project Effectivity Date and compute effectivity-based workflow due dates.
- [[M6 Project List Pre-Mitigation FM Risk Rating]] - Project list pre-mitigation FM risk rating.
- [[M6 Project Task Content Body Padding]] - Project task content body padding.
- [[M6 Frontend Layout Contract]] - APFS/Covenant flush scrollbars and restored History navigation, now checked on signed-in data; earlier [DEV113158](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113158)/[PRD113170](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113170), no README changes.
- [[M6 FIX Environment Redirect Flag]] - FIX environment redirect behavior.

## Country and Reporting

- [[M6 REG 1005785-000 UCSR Missing Setup Workflow]] - DCP is primary FM member, but absent Setup instance makes release task-gated fields read-only; live GETs and actual-source checks.

- [[M6 UCSR Setup Create Response Retains Field Edits]] - Bug 1489810: preserve optimistic Yes/No and Planned Extent edits when the first country-system create response arrives; local regression coverage and REG verification limits.

- [[M6 Country and Reporting Flows]] - Country, UCSR, and reporting flow summary.
- [[M6 UCSR Agency Selection and Reopen Plan]] - UCSR selected-agency scope and new-agency reopen guard.
- [[M6 UCSR Remarks Stale Validation]] - Diagnosis for stale `Remarks (Planned Extent of Use)` required errors in UCSR setup.
- [[M6 UCSR Setup Reopen Monitoring Overlap]] - Diagnosis and UI guard for reopened setup showing alongside active monitoring.
- [[M6 UCSR Monitoring Confirm Editability]] - UCSR Monitoring fields remain editable after Confirm while the completed annual workflow is still inside `editableUntil`.
- [[M6 UCSR Monitoring Display After Setup Completion]] - Work item 1490449 fix for refreshing the newly spawned Monitoring lifecycle after Setup completion without a page reload.
- [[M6 Country FM Assessment Pillar Order]] - Country FM assessment pillar ordering.
- [[M6 Governance Indicator Display Order]] - Governance indicator display ordering.

## Functions and Pipelines

- [[M6 E2E Cosmos Data Export]] - DEV115239 corrected at449c2aa with backend utils/get-data and React caller;150handler/50app checks and real Cosmos emulator downloads pass, no deploy.
- [[M6 Cosmos Usage Notes]] - Quan sát helper và SDK M6; kiến thức chung đã chuyển sang [[02 Wiki/Personal/Database/Cosmos DB/index|Personal Cosmos DB]].
- [[M6 Shared Ref Doc Guard Scope]] - DEV114994 merged; PRD[115025](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/115025),1141b6df; exact3-file backport,170focused/native HTTP proof; full-suite Redis baseline timeout, no PRD merge/deploy.



- [[M6 SharePoint File Utility Ticket 1554923]] - Download merged and deployed DEV/REG through Functions459502 and worker459503; package/ready-revision proof passed. Snyk/test-skip/annotation caveats recorded; no PRD deployment.

- [[M6 APFS FY2022 Migrated Auditor Opinion Display Diagnosis]] - Migrated opinion fallback after workflow load, review precedence, native-record protection and APFS/AEFS browser verification.

- [[M6 Monitoring Actual Submission Date Formatting]] - ISO date rendering and record-level migrated fallback when workflow reference-document dates are missing.

- [[M6 E-046122-003 APFS Historical Delete Diagnosis]] - Earlier-rule diagnosis: persisted dates/opinion were hidden by workflow-based mapping; superseded by the later raw status-OR deletion policy.
- [[M6 APFS AEFS Monitoring Delete Action]] - Current deletion policy, missing-status eligibility update and REG FY2025 diagnosis: FM Team access, universal date/opinion guard with not-submitted opinion defaults excluded, fiscal-year split and historical status OR, eOps advisory on the Actions header info icon only, and dev/prd PRs.

- [[M6 Monitoring Cleanup Preserve Item Option]] - DEV115228 completed; PRD[115235](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/115235),22e36b14 is Active. Four-file atomic Keep fix;48focused checks pass, full Redis-timeout/coverage limits. No PRD deploy/repair.

- [[M6 Cosmos Nested Patch Paths]] - Cosmos patch JSON paths target nested array fields; parent existence and positional index requirements.

- [[M6 Local Fixture Refresh]] - DEV M6 APFS/AEFS monitoring fixture refresh for local imports.
- [[M6 E2E App Shared Access Tokens]] - One browser-persisted access-token store per environment, shared by every internal e2e-app screen.
- [[M6 Browser Authenticated API Debugging]] - Reuse the authenticated Chrome session, a current request token, and `/api/keys` to make safe deployed-environment API probes.
- [[M6 Upsert Data E2E]] - Single-record or array JSON textarea input, preserved file upload, and backend upsert payload contract.
- [[M6 Cleanup Data E2E Temporal Controls]] - Bulk Temporal cleanup plus targeted force-termination by workflow ID in the internal E2E app.
- [[M6 Internal Dev Caller Authorization Helpers]] - Difference between the shared enforcing helper and the M3 sync boolean allowlist predicate.
- [[M6 Functions NestJS Migration Architecture]] - Proposed NestJS 12 multi-application modular-monolith structure and Azure Functions strangler migration plan.
- [[M6 Container Apps Jobs and Internal Tools Migration Plan]] - Full native implementation and local proof; cloud/cutover gates remain open.
- [[M6 Container App Native Runtime and Exceptions]] - Native ownership, three-developer auth, config/logger/RFC9457, Azure Job lifecycle, UTC cron and Bicep infrastructure deployment.
- [[M6 Outbound FM PPR URL]] - Outbound FM PPR payload URL contract for M3/My Projects and All Projects links.
- [[M6 Functions Production Pipeline Branch]] - Functions production pipeline branch behavior.
- [[M6 Functions Snyk Hardening]] - Functions Snyk hardening notes.
- [[M6 SovOps Worker Pipeline OpenTelemetry Dependency]] - Temporal worker pipeline dependency issue.

## Workflows
- [[M6 AEFS Replay Across Audit Letter Actions]] - Exact failing 265-event replay and fresh-worker local approval/send-submit proof; fixed replay remains compatible across later actions.
- [[M6 AEFS Reupload With Existing Review Records]] - Reupload merges by exact review ID, preserves manual/completed state and leaves unmatched rows; fresh-review reset requires a separate rule.
- [[M6 AEFS Audited Workflow Cleanup and Fresh Reset]] - Data-only direct hard-delete API cleanup by aefsMonitoringId with --execute and visible errors, taskId-scoped notifications, visible summary, scoped review/audit deletion, automatic backup and fresh monitoring reset; no Temporal lifecycle operations or automatic restart.
- [[Migrated-FA-Setup-Workflow]] - Migrated FA setup editability, backfill start rules including Closing / Closed in ADB Books, and stage-scoped `skipEmail` notification suppression.

- [[M6 FA Setup Loan Grant Number Consumers]] - Agency-scoped setup numbers used by letters, reconciliation, reports, validation and audit trails.

- [[M6 E-052298-003 Duplicate Monitoring Investigation]] - Confirmed raw partner-ID versus canonical agency identity mismatch; 12 APFS/14 AEFS raw keys unique, UI groups EA/IA aliases into duplicate fiscal years; double-click unsupported.

- [[M6 AEFS Instance and Task Due Dates]] - AEFS initial instance submission deadline versus stage-specific task deadlines and historical preservation, plus the manual monitoring/instance/task patch payload generator.

- [[M6 E-049450-015 Complete Setup Visibility Diagnosis]] - DEV task-assignment mismatch confirmed; production form on 2026-10-14 lacks required non-submission legal agreement link, with button visibility tracked separately; current local prd completion allows direct task recipients only.

- [[M6 E-052045-001 Complete Setup Session Diagnosis]] - Production task is assigned correctly to R9S; current Chrome identity differs, with direct R9S reproduction still unverified.

- [[M6 E-053365-001 Complete Setup Completed Lifecycle Diagnosis]] - FA Setup completed; user clarified Reset FA. Deployed Reset requires current-project FM membership; Jan/G1F assignment confirmed while inspected Chrome session reports HOI, so direct Jan reproduction remains pending.

- [[M6 APFS AEFS Review Header Fiscal Year]] - AEFS/APFS Review FY2023 displayed as 2026 due to missing shared-header input binding; monitoring-sourced reactive correction and isolated dev/prd delivery.

- [[M6 FA Setup Cold Start Duplicate Prevention Ticket 1539362]] - Ticket evidence, stable start identity, cold-start retry semantics, existing local gated implementation and verification limits.

- [[M6 FA Setup Cosmos Reservation Implementation Plan]] - Chosen Cosmos reservation plan for API, nomination and resumable Reset; unique equal workflow/instance IDs, legacy adoption, failure/replay tests and rollout gates.

- [[M6 FA Setup Cosmos Reservation Implementation]] - Implemented unique equal workflow/instance lifecycle IDs with Cosmos reservation, API/nomination/Reset recovery, real concurrency/replay tests, local ship approval and production gates.

- [[M6 FA Setup Cosmos Reservation Standalone PRs]] - Current independent dev PRs 109133/109134: old identity foundation excluded, equal unique IDs, flag-off dev compatibility and standalone validation; earlier 109129/109130 abandoned.

- [[M6 REG Missing APFS AEFS Due Months Columns]] - REG missing due-month columns: later prd frontend run 439951 overwrote dev deployment; served bundle names match build and upload logs. Restored via dev run 440046; both columns verified on REG.

- [[M6 E-054073-001 Production Duplicate APFS Monitoring]] - Production native/migrated overlap; exact-field reproduction confirms two financial-accounting rows directly create duplicate native monitoring in one activity, with historical incident attribution still unconfirmed.

- 2026-10-30 REG reproduction: [[M6 APFS AEFS Due Date Reconfiguration Concerns]] — existing APFS deadlines remain unchanged after confirmed reset, 11→10 months and completion.

- Local sync review 2026-10-30: [[M6 APFS AEFS Due Date Reconfiguration Concerns]] — missing fiscal year silently skips existing deadline updates; REG cause remains unverified.

## Developer Tooling

- [[OMP Starter Extension and LSP Integration]] - External OMP plugin discovery, ExtensionAPI event hooks, LSP guard helpers and native language-server configuration.

- [[M6 Due Months Input Boundaries 1541549]] — Bug1541549: constrain APFS/AEFS numeric stepping and committed manual values to6–12; preserve6/12 defaults.
