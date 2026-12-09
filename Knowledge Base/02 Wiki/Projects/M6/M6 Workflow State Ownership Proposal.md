# M6 Workflow State Ownership Proposal

Status: **Proposed, not accepted or implemented**. Source review and official documentation checked on 2026-11-20. No runtime validation, production inspection, tests, or application-code changes.

Related: [[M6 Architecture Overview]], [[M6 Project Workflows]], [[M6 Temporal Patching Mechanics]], [[M6 E-051073-003 AEFS Failed Activity Reset]].

## Question

Should workflow data currently stored in Cosmos instance/task records move into Temporal workflow state?

Recommendation: Temporal owns execution state; domain stores own business records and immutable submission versions; Cosmos instance/task records remain query-oriented projections and durable historical records. Storing records in Cosmos is not itself an anti-pattern. Two independently writable owners of the same state are the risk.

## Current source evidence

- `sovops-m6-default/src/workflows/definition-driven.ts:79-122`: the workflow stores `lastInstance`, delegates `applyTaskResponse` to an Activity, and replaces its snapshot with the result. Lines 209-226 wait for completion and return the snapshot.
- `sovops-m6-default/src/services/workflow-service.ts:777-806`: task response processing loads the task, instance, and definition from Cosmos. Lines 881-904 resolve next stage and completion in this service, outside deterministic workflow code.
- `workflow-service.ts:347-374`: instances include execution fields and start inputs. Lines 3203-3221 persist updated task inputs and reply inputs in the task trail.
- `workflow-service.ts:1088-1165`: task writes, audit, events, new tasks, notifications, SignalR and cache updates are separate operations. This is not one atomic cross-system transaction.
- `m6-functions/src/functions/workflow/getWorkflow.js:21-44`: list/filter reads use Cosmos containers. `getTask.js:11-20` reads a task from Cosmos.

These observations apply to the inspected definition-driven path; custom APFS/AEFS workflows require their own mapping before migration.

## Proposed ownership

| Data | Authoritative owner | Notes |
| --- | --- | --- |
| Current execution stage, active human-task slots, timers, pending operations, execution revision | Temporal workflow | Small state; deterministic transitions; bounded checkpoint |
| Assessment/monitoring business data, drafts, submission versions | Domain database | Refer to exact immutable submitted version, not mutable latest draft |
| Document bytes | Existing document/object store | Pass document identity/version, not base64 payloads or credentials |
| Inbox, list/search/report status and assignment summaries | Cosmos instance/task projections | Derived from execution decisions; never used as a second transition authority |
| Business decision audit and completed execution summaries | Durable application storage | Retained according to business policy, independent of Temporal history retention |
| Workflow definition | Versioned definition storage | Pin immutable definition version/content for an execution; explicit migration when changing rules |

A human review task is application state, not a Temporal Activity Task. Waiting for approval belongs in workflow message handlers and durable timers, not a months-long Activity.

## Proposed command path and invariants

1. Save draft/submission in the domain store and create an immutable submitted version when submitting for review. A stored draft/version alone does not mean the workflow accepted the command; avoid a blind API dual-write.
2. Backend authenticates the caller and sends a workflow Update containing operation ID, lifecycle identity, task ID, expected execution revision, domain version reference, and action. Never trust a caller-supplied actor identity as authorization.
3. Serialize state-changing commands in the workflow (queue or deterministic lock); async Update handlers can interleave across awaits. Validate active task, authority and revision against authoritative execution state.
4. Calculate transitions using deterministic rules and a pinned definition. Record required external facts via Activities; never read Cosmos/network directly from workflow code.
5. Run required domain effects, audit and projections through idempotent Activities. Scope idempotency keys to lifecycle/operation/effect and use conditional/versioned writes so delayed work cannot overwrite newer state. Preserve durable effect identity across operational Reset/recovery where replay could reissue writes.
6. For a synchronous UI action, await required domain commit and projection persistence before returning a success receipt with the applied revision. A timeout remains an uncertain operation outcome, not proof of rejection; resolve by the same operation ID before retrying.
7. Inbox/report reads use Cosmos, not per-workflow Query fan-out. Explicitly model in-flight work and eventual consistency; Temporal and Cosmos are not one transaction. Do not report a business step complete before required domain effects succeed.
8. Retain completed summaries/audit independently. Continue-As-New carries compact active state, outstanding references, revision and required deduplication state; do not carry an ever-growing trail.

Activity completion loss after a successful database write can cause re-execution. Temporal replay does not itself roll back external writes. Operational Reset is not a business rollback. Audit and side effects need explicit idempotency regardless of whether state lives in Temporal or Cosmos.

## Why not move everything into Temporal?

- Workflow variables are reconstructed by deterministic replay of durable Event History; this is not arbitrary object/database persistence. Activity inputs/results and messages can enter History even when the workflow only holds a small local variable.
- Documented execution history limit: 51,200 events or 50 MB; warnings after 10,240 events or 10 MB. Check actual deployment configuration before applying operational thresholds.
- Queries require a polling Worker and cannot replace multi-workflow inbox/report querying. Queries can read supported closed executions within retention, not indefinitely.
- Closed histories are cleaned after namespace retention. Archive, if configured, is not an application database replacement.
- Large/sensitive data in arguments/results increases history size and access/retention exposure. Use versioned references and approved payload protection where needed.

## Alternatives and migration

Keeping Cosmos authoritative is valid when transitions are transactional/optimistically controlled and Temporal orchestrates external work without independently deciding the same fields. This is closer to current implementation and costs less to migrate. It does not fix partial writes by itself.

For a fresh design, prefer Temporal-authoritative execution with domain persistence and read projections. For current M6, first classify fields and remove uncontrolled payload copying; then extract deterministic transition evaluation, pin definitions and introduce idempotent projection/effect writes. Pilot a simple definition-driven workflow with new executions. Existing executions must drain on compatible code or follow an explicit versioned migration; do not swap ownership underneath running histories. Moving data alone is insufficient.

## Official references

- [Events and Event History](https://docs.temporal.io/workflow-execution/event)
- [Workflow Execution limits](https://docs.temporal.io/workflow-execution/limits)
- [TypeScript workflow message passing](https://docs.temporal.io/develop/typescript/workflows/message-passing)
- [TypeScript Continue-As-New](https://docs.temporal.io/develop/typescript/workflows/continue-as-new)
- [Temporal Server retention](https://docs.temporal.io/temporal-service/temporal-server#retention-period)
