# M6 Techtalk Ideas

## Summary

M6 has several strong company-wide techtalk angles because it is more than a CRUD application. It combines [[M6 Architecture Overview]], [[M6 Project Workflows]], [[M6 Country and Reporting Flows]], Azure Functions, Temporal durable orchestration, document generation, reference rules, and a dense Angular workflow UI.

## Strong Topics

### Durable Workflow Orchestration for Real Business Operations

Use M6 to show how long-running financial-management workflows are modeled across Angular, Azure Functions, and Temporal. The useful story is how the system preserves task trails, reviewer/preparer roles, resubmissions, due dates, annual jobs, and operational recovery over time.

Related pages: [[M6 Project Workflows]], [[M6 APFS AEFS Scheduled Jobs]], [[M6 FM Setup Deadline Timer Performance Diagnosis]].

### Workflow-Aware Frontend Architecture

M6's project-detail UI demonstrates a strategy/facade pattern for workflow-heavy Angular screens. This can be turned into a talk about keeping complex workflow pages maintainable when many pages share task state, action dialogs, navigation-driven workflow codes, validation, and role logic.

Related pages: [[M6 Frontend Layout Contract]], [[M6 Project Workflows]].

### Operating a Rule-Heavy Domain Safely

M6 has many examples where behavior depends on project stage, fiscal year, country reporting state, M3 milestones, actor assignment, and historical task state. A techtalk could focus on guardrails: shared date helpers, reference definitions, tests around state transitions, dry-run cleanup utilities, and explicit migration controls.

Related pages: [[M6 APFS AEFS Monitoring Due Dates]], [[M6 Historical Monitoring Automation Policy]], [[M6 Migrated FM Workflow Batch Optimization]].

### AI and Document Intelligence in a Regulated Workflow

APFS/AEFS Audit Genie, extraction/review endpoints, and the separate document-generation service provide a grounded story about inserting AI/document automation into workflows where audit trails, retries, callbacks, and human review still matter.

Related pages: [[M6 APFS Audit Genie Retry]], [[M6 Audit Genie Review Audit Trail]], [[M6 AEFS Audit Genie Retry]].

### Migration and Backfill Engineering

M6 contains many internal-dev harnesses and migration/backfill utilities. The interesting engineering topic is not the scripts themselves, but the pattern: dry-run first, operator-selected scope, snapshotting actors, batching, Temporal cleanup, and clear separation between normal runtime and recovery tools.

Related pages: [[M6 Legacy APFS AEFS Workflow Backfill Utility]], [[M6 APFS AEFS Workflow Cleanup by Monitoring ID]], [[M6 Migrated FM Workflow Batch Optimization]].

## Recommended Talk Shape

The highest-signal techtalk is likely:

**"From CRUD to Durable Operations: What M6 Taught Us About Workflow Systems"**

Core narrative:

1. Start with a simple task approval flow.
2. Add real constraints: reassignment, return/resubmit, annual cycles, due dates, missed deadlines, migrated records, and document review.
3. Show why ordinary request/response CRUD breaks down.
4. Explain the M6 split: Angular workflow UI, Functions API boundary, Temporal orchestration, document service, and reference/rule data.
5. Close with engineering lessons: model trails, make recovery tools boring, keep date/status logic shared, and test state transitions rather than only screens.

