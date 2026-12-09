# Temporal Advanced Knowledge Beyond the Previous Talk

Reviewed: 2026-10-08. Scope: official temporal.io/docs.temporal.io documentation, with TypeScript emphasis and comparison to the previously inspected 45-page CodeLink deck. This is a broad topic catalogue, not an exhaustive list of every API, release, integration or server configuration. Documentation describes the latest platform; M6 SDK/server compatibility has not been audited here.

## Coverage classification

- **New:** no substantive coverage in the supplied PDF.
- **Deeper:** the PDF mentions the principle or category but does not explain implementation, failure boundaries or operational implications.
- **M6 direct:** related code or case evidence was inspected during the preceding outline analysis.
- **M6 candidate:** relevant design opportunity, not a claim that M6 already uses the capability.

The previous deck covers distributed failures, core primitives, basic sequential orchestration, replay, default retry, a worker/client example, crash demonstrations and introductory deployment. Page 18 explicitly mentions deterministic workflows and idempotent activities; page 8 mentions compensating actions; pages 16 and 22-25 mention waits/messages/history; pages 40-41 propose viewing history and fixing a running application. Those principles must not be described as completely absent.

## 1. Execution model and replay internals [Deeper]

- Distinguish Workflow Execution, Run, Workflow Task and Activity Task; understand which unit failed.
- Map Commands emitted by workflow code to Events recorded in history.
- Reconstruct state from completed activity results rather than repeat completed external work.
- Understand sticky execution/cache eviction: cached state is an optimization, not the durability store.
- Understand TypeScript sandbox/bundling and deterministic clock/random APIs; do not transplant restrictions or SideEffect APIs from another SDK. M6 repository rules can be stricter than SDK capabilities.
- Keep replay detection out of business decisions; replay-safe logging/metrics have different concerns.

M6 direct: AEFS command mismatch. Sources: [Workflow basics](https://docs.temporal.io/develop/typescript/workflows/basics), [architecture](https://docs.temporal.io/encyclopedia/architecture/temporal-architecture), [sticky execution](https://docs.temporal.io/sticky-execution).

## 2. Messaging contracts [New]

- Signal versus Query versus Update: mutation, response, history and worker requirements.
- Update lifecycle: acceptance versus completion, validation before acceptance, retrieving a result later.
- Signal-With-Start and Update-With-Start; avoid separate check/start/message races.
- External signals and communication between workflows; SDK restrictions differ from client APIs.
- Update IDs, business request IDs and deduplication scope across retries and Continue-As-New.
- Handler registration/initialization timing and dynamic handlers.

M6 direct: `taskReplyUpdate`, async Signal path and HTTP 202. Source: [TypeScript message passing](https://docs.temporal.io/develop/typescript/workflows/message-passing).

## 3. Concurrent message handling [New]

- Async handlers and the main workflow can interleave at await points despite deterministic execution.
- Protect shared state with serialization, workflow-compatible locks or a main-loop work queue.
- Wait for initialization before processing messages.
- Drain active handlers before completion or Continue-As-New with `allHandlersFinished`.
- Define behavior for simultaneous approve/return/complete requests; deduplication does not itself serialize different requests.

M6 direct: handler drain and running-stage guard; full concurrency guarantees were not audited. Source: [safe async handlers](https://docs.temporal.io/develop/typescript/workflows/message-passing#use-async-handlers).

## 4. Code compatibility and deployment [New]

- Identify replay-compatible changes versus added/reordered command-producing operations.
- `patched()` markers and decision-point branching; a running execution can first encounter a new patch later.
- Staged patch retirement using `deprecatePatch()` and retained histories needing support.
- Worker Deployment Versioning: Pinned versus Auto-Upgrade, Current/Ramping versions and drainage.
- Version inheritance for children, Continue-As-New and retry; versioning is not just a task-queue name.
- Workflow-type cutover, gradual rollout and rollback trade-offs; distinguish legacy versioning docs from current APIs.

M6 direct: AEFS patch. Worker Versioning is a candidate, not verified M6 adoption. Sources: [TypeScript versioning](https://docs.temporal.io/develop/typescript/workflows/versioning), [Worker Versioning](https://docs.temporal.io/worker-versioning).

## 5. Long-lived execution and history management [New]

- Continue-As-New starts a fresh Run/history while preserving Workflow ID and explicitly passed state.
- Use history size/length and SDK recommendations to choose rollover points.
- Carry business state, cursors, dedupe keys and pending-work policy across runs.
- Drain handlers and plan child-workflow lifetime before rollover.
- Separate Workflow ID, Run ID and business-operation identity; choose reuse/conflict policies deliberately.

M6 candidate: long-lived monitoring and repeated messages. Sources: [Continue-As-New](https://docs.temporal.io/develop/typescript/workflows/continue-as-new), [execution limits](https://docs.temporal.io/workflow-execution/limits), [Workflow ID and Run ID](https://docs.temporal.io/workflow-execution/workflowid-runid).

## 6. Failure taxonomy and retry design [Deeper]

- Separate Workflow Task failure from Workflow Execution failure and activity failure.
- Retry Policy parameters: initial interval, backoff, maximum interval, attempt count and non-retryable error types.
- Activity retries versus Workflow retries; they have different defaults and consequences.
- ApplicationFailure/non-retryable validation versus transient infrastructure failure.
- Fast/slow retry phases, fixed attempt budgets, wall-time budgets and retry alerting.
- Handle exceptions at the correct boundary, avoiding an infinite retry of a permanent business error.

M6 direct: nondeterminism diagnosis; retry configs exist, but no complete audit here. Sources: [Retry Policies](https://docs.temporal.io/encyclopedia/retry-policies), [error-handling patterns](https://docs.temporal.io/design-patterns/error-handling-patterns).

## 7. Timeout engineering [Deeper]

- Activity Schedule-To-Start: queue waiting; Start-To-Close: one attempt; Schedule-To-Close: total execution/retry budget; Heartbeat Timeout: liveness interval.
- Workflow Execution Timeout versus Run Timeout versus Workflow Task Timeout.
- HTTP/gRPC caller deadlines are separate from execution/business deadlines.
- An expired attempt does not prove the external side effect was never performed.
- Prefer a durable timer/cancellation policy when a business deadline needs explicit behavior.

M6 direct: V2 35-second caller wait and 202 response. Sources: [Activity Timeouts](https://docs.temporal.io/develop/typescript/activities/timeouts), [Workflow Timeouts](https://docs.temporal.io/develop/typescript/workflows/timeouts).

## 8. Long-running activities and callbacks [New]

- Heartbeats detect liveness and deliver cancellation to cooperative activities.
- Heartbeat details can checkpoint progress for the next attempt.
- Heartbeat throttling and timeout selection; progress emitted locally is not necessarily immediately sent.
- Asynchronous Activity Completion lets an external process complete work using a task token or supported identifiers.
- Delayed callback/webhook patterns versus polling, including callback correlation and retry policy.

M6 candidate: Audit Genie and document processing; do not claim current use of async activity completion. Sources: [asynchronous activities](https://docs.temporal.io/develop/typescript/activities/asynchronous-activity), [long-running activity pattern](https://docs.temporal.io/design-patterns/long-running-activity), [external interaction patterns](https://docs.temporal.io/design-patterns/external-interaction-patterns).

## 9. Idempotency and external consistency [Deeper]

- At-least-once attempts when retries are enabled; distinguish recorded completion from external effect execution.
- Stable idempotency keys and downstream deduplication contracts.
- Partial completion: reconcile missing artifacts rather than simply return on record existence.
- Ambiguous outcomes when an external effect succeeds before completion acknowledgement.
- Outbox/reconciliation are application design techniques; Temporal does not provide an atomic transaction across arbitrary external systems.
- Temporal history and business DB state serve different purposes; validate both after recovery.

M6 direct: UCSR initial task reconciliation. Sources: [idempotency and durable execution](https://temporal.io/blog/idempotency-and-durable-execution), [distributed transaction patterns](https://docs.temporal.io/design-patterns/distributed-transaction-patterns).

## 10. Cancellation, cleanup and compensation [New / Deeper]

- Cancellation is cooperative; termination closes execution without executing workflow cleanup code.
- CancellationScope trees, cancellation propagation and activity cancellation options.
- Non-cancellable cleanup when the root scope is already cancelled.
- Saga compensation registration, reverse ordering, compensation retries and parallel/sequential trade-offs.
- Account for the operation that succeeded externally but timed out before returning; compensation is business-defined, not generic database rollback.

M6 candidate: cleanup/reset tooling and document side effects. Sources: [cancellation scopes](https://docs.temporal.io/develop/typescript/workflows/cancellation-scopes), [Saga pattern](https://docs.temporal.io/design-patterns/saga-pattern).

## 11. Child workflows and lifecycle ownership [New]

- `startChild` versus `executeChild`: wait for start or wait for result.
- ParentClosePolicy: Terminate, Request Cancel or Abandon.
- Wait until child start is recorded before parent returns when child must survive.
- Task-queue routing, parent/child failure propagation and version inheritance.
- Child boundary versus activity boundary: independent lifecycle/history versus a unit of side-effecting work.

M6 direct: FM Team Nomination and ABANDON children. Source: [Child Workflows](https://docs.temporal.io/develop/typescript/workflows/child-workflows).

## 12. Parallel orchestration and batch processing [New]

- Fan-out/fan-in using activities or child workflows, with bounded concurrency.
- Sliding-window processing rather than launching unbounded work.
- Batch iterator with cursor/checkpoint and Continue-As-New.
- MapReduce trees distribute coordination and history pressure.
- Pick-first/hedged execution and cancellation of losing work.
- Separate compute parallelism from downstream API/DB capacity.

M6 candidate: migration/backfill and multi-project jobs. Sources: [batch patterns](https://docs.temporal.io/design-patterns/batch-processing-patterns), [task orchestration patterns](https://docs.temporal.io/design-patterns/task-orchestration-patterns).

## 13. Entity workflows and human interaction [New]

- One workflow per business entity, accepting events over time rather than one workflow per request.
- Durable approval waits, rejection paths, deadlines and escalation.
- Event accumulator and batching/debouncing incoming events.
- Updatable/debounced timers for changing deadlines.
- Polling an external service versus awaiting an externally correlated event.

M6 candidate: annual monitoring and approval lifecycle; current M6 has multiple workflow instances, so do not assert entity-pattern adoption. Sources: [Entity pattern](https://docs.temporal.io/develop/typescript/best-practices/entity-pattern), [entity/lifecycle patterns](https://docs.temporal.io/design-patterns/entity-lifecycle-patterns), [external interaction patterns](https://docs.temporal.io/design-patterns/external-interaction-patterns).

## 14. Scheduling [New]

- Schedule API versus legacy Cron Jobs versus in-workflow durable timers.
- Overlap policies: what happens if the previous execution is still active.
- Catch-up windows, backfill, pause/unpause and manual triggering.
- Calendar/interval expressions and timezone handling.
- Jitter and operational load spreading; missed-run policy needs an explicit business decision.

M6 candidate: Functions timer triggers are not the same as Temporal Schedules. Source: [TypeScript Schedules](https://docs.temporal.io/develop/typescript/workflows/schedules).

## 15. Worker throughput and latency [Deeper]

- Workflow/activity/local-activity task slots and concurrency controls.
- Fixed versus resource-based slot suppliers and poller tuning/autoscaling.
- Sticky cache sizing, eviction, replay overhead and TypeScript V8 context reuse.
- Diagnose schedule-to-start latency, backlog age/count and CPU/memory separately.
- Separate queues/workers for different workload profiles; graceful shutdown and deployment drainage.
- Local Activities and eager execution can reduce round trips, with different failure/latency trade-offs.

M6 candidate: worker and document-heavy workload optimization. Sources: [worker tuning](https://docs.temporal.io/develop/worker-tuning-reference), [Local Activity](https://docs.temporal.io/local-activity).

## 16. QoS, backpressure and task routing [New]

- Queue-wide versus worker-specific activity rate limits.
- Downstream rate-limiting patterns protect dependencies across concurrent workflows.
- Task priority and fairness keys/weights for tenant or workload isolation.
- Worker-specific queues and affinity/routing patterns; availability trade-offs.
- Backpressure and admission policy when producers outpace consumers.

M6 candidate: bulk starts competing with user actions. Sources: [Priority and Fairness](https://docs.temporal.io/develop/task-queue-priority-fairness), [QoS patterns](https://docs.temporal.io/design-patterns/qos-throughput-patterns).

## 17. Data, payloads and security [New]

- Payload Converter versus Payload Codec versus Failure Converter.
- Encryption/compression, key management and Codec Server access to decoded history.
- Large-payload limits; pass references or use supported external-storage facilities.
- Serialization/schema compatibility across workers, clients and old histories.
- Search Attributes are indexed metadata, not encrypted application payload; do not put secrets there.
- Authentication via mTLS/API keys, authorization and namespace/service-account separation.

M6 candidate/direct context: V2 code contains encrypted-result decoding fallback; encryption configuration was not audited. Sources: [data handling](https://docs.temporal.io/develop/typescript/best-practices/data-handling), [payload encryption](https://docs.temporal.io/develop/typescript/best-practices/data-handling/data-encryption), [external storage](https://docs.temporal.io/develop/typescript/best-practices/data-handling/external-storage), [Search Attributes](https://docs.temporal.io/search-attribute), [Cloud access](https://docs.temporal.io/cloud/manage-access).

## 18. Observability and extensibility [Deeper / New]

- Search Attributes, Visibility/List Filters and Memo for discovery versus business storage.
- Correlate Workflow ID, Run ID, Activity ID and business IDs in logs/traces.
- SDK metrics and service metrics; queue backlog, execution latency, retries and cache misses.
- Replay-safe logging and metric emission.
- Client/workflow/activity interceptors, context propagation and workflow sinks for instrumentation.
- SLOs and alerts should track business progress as well as infrastructure health.

M6 direct: history/task correlation in prior diagnosis; other features are candidates. Sources: [Observability](https://docs.temporal.io/develop/typescript/platform/observability), [Interceptors](https://docs.temporal.io/develop/typescript/workers/interceptors), [Search Attributes](https://docs.temporal.io/search-attribute).

## 19. Testing and debugging [New]

- Activity unit tests versus workflow integration tests with mocked activities.
- TestWorkflowEnvironment and time skipping for long deadlines.
- Replay exported histories with the candidate workflow bundle.
- Cover old/new patch branches; branch mocks alone do not prove real-history compatibility.
- Inject partial writes, callback delays, duplicate messages and worker failures at defined boundaries.
- Run replay checks as a deployment gate; inspect history to distinguish retries from new side effects.

M6 direct: UCSR failure-injection test and marker-absent AEFS regression test. Source: [TypeScript testing](https://docs.temporal.io/develop/typescript/best-practices/testing-suite).

## 20. Operational recovery [New]

- Reset point selection and new Run semantics; understand which post-reset commands may run again.
- Signal/update reapplication policy when resetting.
- Cancel versus Terminate versus Reset versus deploy compatible code.
- Workflow Pause/Unpause: operational progress control, with explicit limitations; not an atomic stop of every running external activity.
- Activity Operations: pause/unpause/reset/update options and supported administrative commands.
- Business-data repair/backfill is separate from execution recovery; verify state before resubmitting user actions.

M6 direct: recovery tooling and AEFS diagnosis; newer operator features have not been verified in M6. Sources: [CLI workflow operations](https://docs.temporal.io/cli/command-reference/workflow), [Workflow Pause](https://docs.temporal.io/encyclopedia/workflow/workflow-pause), [Activity Operations](https://docs.temporal.io/activity-operations).

## 21. Nexus and cross-team boundaries [New]

- Durable operations across namespace/service/team boundaries.
- Nexus service/operation contracts, endpoints and operation handlers.
- Synchronous versus asynchronous operations, cancellation and failure mapping.
- Routing, security, observability and ownership separate from direct child workflows.
- Standalone Nexus Operations are another topic with their own current availability requirements.

M6 candidate: platform/cross-team integrations, not evidence of adoption. Sources: [Nexus](https://docs.temporal.io/nexus), [TypeScript Nexus guide](https://docs.temporal.io/develop/typescript/nexus/feature-guide).

## 22. Server architecture, HA and platform operations [Deeper / New]

- Frontend, History, Matching and internal worker services; history shards and persistence responsibilities.
- Persistence versus Visibility storage, database setup and server upgrades.
- Global namespaces, replication and failover; RPO/RTO and worker connectivity.
- Retention, archival, export and limits; retention is not the same as active history management.
- Namespace isolation, quotas/capacity, access policies and production readiness.
- Cloud Actions/storage accounting and optimization by reducing unnecessary work; do not infer prices from event count alone.

M6 candidate/platform-team material. Sources: [architecture](https://docs.temporal.io/encyclopedia/architecture/temporal-architecture), [self-hosted guide](https://docs.temporal.io/self-hosted-guide/llms.txt), [Cloud HA](https://docs.temporal.io/cloud/high-availability), [Cloud pricing](https://docs.temporal.io/cloud/pricing).

## 23. New execution/integration capabilities [New]

- **Standalone Activities:** durable single-function execution started without a wrapper workflow; different history/replay model. Docs currently mark the core capability GA, with some operations in preview.
- **Serverless Workers:** invocation-based compute for supported providers; AWS Lambda/GCP Cloud Run currently Public Preview, AgentCore Runtime pre-release per inspected docs.
- **Workflow Streams:** durable progress/event channels for subscribers; currently Public Preview, with buffering, batching and rollover considerations.
- **Durable AI:** recoverable agent/tool execution, human approvals and long-running AI workflows; domain application of Temporal primitives rather than one universal SDK feature.
- Framework integrations have their own version/support constraints; inclusion in this catalogue does not mean M6 should adopt them.

Sources: [Standalone Activities](https://docs.temporal.io/standalone-activity), [Serverless Workers](https://docs.temporal.io/serverless-workers), [Workflow Streams](https://docs.temporal.io/develop/typescript/workflows/workflow-streams), [Durable AI](https://docs.temporal.io/ai).

## Feature maturity notes

- The inspected Workflow Streams page explicitly says Public Preview.
- Activity Operations are Public Preview except the documented GA Standalone Activity commands. Core Standalone Activities are GA; Pause/Unpause/Reset/Update Options and some batch commands are preview.
- Serverless provider status is described in section 23.
- Workflow Pause must be enabled; it affects one execution and does not interrupt already-running activity attempts. It is not a universal transactional freeze.
- No SDK/server upgrades were performed and no compatibility claim is made for the M6 deployment.

## Techtalk selection for M6

Recommended candidates based on previously inspected M6 evidence:

1. **Stateful workflow as an API:** sections 2, 3 and 7, using Submit Update and handler lifecycle.
2. **Reliability across partial failures:** sections 6, 8 and 9, using reconciliation and callbacks; verify actual callback implementation before presenting async completion.
3. **Evolving long-lived workflows:** sections 4, 5, 19 and 20, using AEFS patch, replay and recovery decisions.
4. **Workflow ownership across teams/processes:** section 11, using nomination child workflows; Nexus can be a future comparison.
5. **Keeping scheduled automation correct and economical:** sections 14, 16, 18 and 22; distinguish existing Functions timers from Temporal Schedules.

These are editorial recommendations, not claims that all advanced features are implemented in M6. The catalogue is for choosing a deep dive, not a proposal to cover all topics in one talk.

## Related

- [[M6 Temporal Techtalk Deep Dive Outline]]
- [[M6 Temporal Running Workflow Code Changes]]
- [[M6 AEFS Documents Upload Temporal Replay Patch]]
- [[M6 FA Setup Overdue Spawn Timeline Diagnosis]]
- [[M6 Project Workflows]]

Source discovery started at [temporal.io](https://temporal.io), then followed its [official docs](https://docs.temporal.io), [TypeScript guide](https://docs.temporal.io/develop/typescript), [design pattern index](https://docs.temporal.io/design-patterns/llms.txt), [Cloud index](https://docs.temporal.io/cloud/llms.txt) and [self-hosted index](https://docs.temporal.io/self-hosted-guide/llms.txt). Topic pages linked above support each group. Application code and the source PDF were not changed.
