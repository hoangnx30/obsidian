---
type: architecture
status: proposed
created: 2026-08-31
updated: 2026-11-25
tags:
  - knowledge-base/project
  - m6/architecture
  - m6-functions
  - nestjs
  - migration
---

# M6 Functions NestJS Migration Architecture

## Scope update on 2026-11-25

The user has created a separate `m6-container-app` repository and requested scheduled jobs and internal tools first. See [[M6 Container Apps Jobs and Internal Tools Migration Plan]] for the current scoped proposal and its complete source inventory. It proposes keeping the existing single Nest project with HTTP and finite-job entrypoints, without moving unrelated pubsub consumers. The multi-application workspace and migration order below remain the historical broader proposal, not a shipped or approved implementation.


## Decision Summary

Migrate `m6-functions` to a NestJS 12 modular monolith using a Nest CLI monorepo workspace because the repository needs more than one executable application:

- `api` for synchronous HTTP endpoints.
- `worker` for Service Bus consumers and background processing.
- `ops` for explicitly invoked migration and repair commands.
- A temporary legacy Azure Functions application during the strangler migration.

Keep domain/application behavior independent of transport. Azure Function handlers and Nest controllers should be thin adapters that invoke the same use cases while a capability is migrating. Cut traffic over capability by capability, then delete the Azure adapter only after route-contract, side-effect, and production-usage verification.

Related: [[M6 Architecture Overview]], [[M6 Project Workflows]], [[M6 Operations and Testing]].

## Version Baseline

- NestJS `12.0.1` is the current stable `@nestjs/core` release on 2026-08-31.
- NestJS 12 runtime requires Node.js 20.19+; the CLI/schematics require a newer supported Node line. Use Node.js 24 LTS for the new workspace.
- Existing `m6-functions` is CommonJS JavaScript. Keep CommonJS during coexistence to avoid coupling the framework migration to an ESM migration. Convert to ESM only as a later independent change if it still provides value.
- Convert migrated capabilities to TypeScript. Do not require a repository-wide JS-to-TS rewrite before the first vertical slice.

## Why a Multi-Application Modular Monolith

The current backend has HTTP functions, timer triggers, Service Bus queue/topic handlers, Temporal client calls, integrations, migration tools, and roughly 61,000 lines under `src`. One Nest HTTP process cannot safely represent all these runtime concerns.

Nest monorepo mode supports multiple runnable applications plus shared libraries. The applications remain deployable independently while sharing capability modules and platform adapters. This is not a move to microservices: the domain remains a modular monolith, with runtime processes separated only where scaling, failure, and trigger models differ.

## Target Runtime Shape

```text
API Management / route switch
├── legacy Azure Functions     # temporary, shrinking
└── Nest API                   # HTTP traffic, growing

Azure Service Bus
└── Nest Worker                # queue/topic consumers

External scheduler or Temporal Schedule
└── Nest Worker / Temporal     # recurring jobs; no per-replica @Cron by default

Operator / pipeline
└── Nest Ops                   # one-off migration, backfill, repair commands
```

Temporal ownership does not move into the Nest backend. `m6-functions`/Nest remains the Temporal client; deterministic orchestration remains in `sovops-m6-default`.

## Final Folder Structure

```text
m6-functions/
├── apps/
│   ├── api/
│   │   ├── src/
│   │   │   ├── main.ts
│   │   │   ├── api-app.module.ts
│   │   │   └── bootstrap/
│   │   │       ├── configure-http.ts
│   │   │       ├── configure-openapi.ts
│   │   │       └── configure-shutdown.ts
│   │   ├── test/
│   │   │   ├── api.e2e-spec.ts
│   │   │   └── contracts/
│   │   └── tsconfig.app.json
│   ├── worker/
│   │   ├── src/
│   │   │   ├── main.ts
│   │   │   └── worker-app.module.ts
│   │   ├── test/
│   │   └── tsconfig.app.json
│   └── ops/
│       ├── src/
│       │   ├── main.ts
│       │   ├── ops-app.module.ts
│       │   └── commands/
│       │       ├── migrate.command.ts
│       │       ├── backfill.command.ts
│       │       └── repair.command.ts
│       ├── test/
│       └── tsconfig.app.json
├── libs/
│   ├── platform/
│   │   ├── config/
│   │   ├── auth/
│   │   ├── observability/
│   │   ├── health/
│   │   ├── http/
│   │   ├── cosmos/
│   │   ├── redis/
│   │   ├── service-bus/
│   │   └── testing/
│   ├── integrations/
│   │   ├── temporal/
│   │   ├── m3/
│   │   ├── dataverse/
│   │   ├── microsoft-graph/
│   │   ├── signalr/
│   │   ├── mail/
│   │   ├── openai/
│   │   ├── document-intelligence/
│   │   └── document-service/
│   └── capabilities/
│       ├── workflows/
│       ├── tasks/
│       ├── notifications/
│       ├── reference-data/
│       ├── rules/
│       ├── assessments/
│       ├── fm-team/
│       ├── fm-setup/
│       ├── apfs/
│       ├── aefs/
│       ├── covenants/
│       ├── projects/
│       ├── reports/
│       ├── outbound/
│       ├── ai-review/
│       ├── ai-extract/
│       ├── delegation/
│       └── data-operations/
├── assets/
│   ├── mail-templates/
│   ├── prompts/
│   └── checklists/
├── test/
│   ├── contract/
│   ├── integration/
│   ├── fixtures/
│   └── test-environment.ts
├── docs/
│   ├── architecture/
│   ├── api/
│   └── migration/
├── scripts/
├── nest-cli.json
├── package.json
├── tsconfig.json
├── tsconfig.build.json
├── eslint.config.mjs
└── jest.config.ts
```

## Capability Module Template

Use a deep module for complex capabilities. The module exports a small application interface; HTTP, Azure, messaging, persistence, cache, and Temporal are adapters around that interface.

```text
libs/capabilities/workflows/src/
├── workflows-core.module.ts
├── public.ts
├── domain/
│   ├── workflow-instance.ts
│   ├── workflow-task.ts
│   ├── workflow.errors.ts
│   └── workflow.types.ts
├── application/
│   ├── commands/
│   │   ├── start-workflow.command.ts
│   │   └── update-task-response.command.ts
│   ├── queries/
│   │   ├── get-workflow.query.ts
│   │   └── get-task.query.ts
│   ├── handlers/
│   └── ports/
│       ├── workflow.repository.ts
│       ├── workflow-cache.ts
│       ├── workflow-orchestrator.ts
│       └── notification-publisher.ts
├── adapters/
│   ├── http/
│   │   ├── workflows-http.module.ts
│   │   ├── workflows.controller.ts
│   │   ├── tasks.controller.ts
│   │   └── dto/
│   ├── messaging/
│   │   ├── workflows-messaging.module.ts
│   │   └── task-processing.consumer.ts
│   └── persistence/
│       ├── cosmos-workflow.repository.ts
│       └── redis-workflow-cache.ts
├── policy/
│   └── workflow-code-map.ts
└── __tests__/
    ├── application/
    ├── domain/
    └── contract/
```

Not every capability needs all folders. A simple read-only feature may use only `controller`, `query`, and one repository adapter. Do not create empty ceremonial layers.

## Module Ownership

- `workflows`: legacy and V2 workflow HTTP contracts, Temporal client invocation, workflow persistence coordination. It must preserve `taskReplyUpdate`, `taskReply`, and `getInstance` contracts; it must not contain deterministic worker logic.
- `tasks`: task query/projection and task-specific application behavior. Keep it separate only where it has an interface beyond workflow internals.
- `assessments`: country assessment create/get/update/confirm/complete and annual copy behavior.
- `fm-setup`: setup lifecycle, deadline processing, completion, deactivation, and PAP synchronization.
- `apfs` and `aefs`: separate modules because their workflows, checklists, letters, and notification rules differ despite shared concepts.
- `covenants`: project covenant completion, tagging, notifications, and activity entrypoints.
- `notifications`: in-app notification persistence and recipient resolution; `mail` remains an outbound integration.
- `reports`: FM PPR, covenant tagging, summary/CSV, and project validation read models.
- `outbound`: payloads consumed by M3 or other external systems.
- `data-operations`: internal migration/backfill/repair use cases. Expose through `ops`, not public HTTP, unless a temporary authenticated endpoint is explicitly required.
- `platform/*`: technical primitives and connections only. Domain-specific Cosmos queries and Redis key behavior remain inside capability adapters.

## Dependency Rules

```text
apps -> capability adapter modules -> application -> domain
                                  \-> capability infrastructure adapters
capability infrastructure adapters -> platform clients / integrations

domain -X-> NestJS, Azure Functions, Cosmos, Redis, Temporal, HTTP
capability A -X-> capability B internals
```

- Capability-to-capability calls use exported application interfaces or domain events, not another module's repository.
- Controllers and consumers only translate transport data, invoke a use case, and map the result/error.
- DTOs are transport contracts; domain models are not decorated request DTOs.
- Use symbol injection tokens for ports such as workflow repositories, cache, mail, and Temporal clients so tests can replace adapters.
- Avoid a generic `shared`, `common`, or `utils` dumping ground. Pure reusable helpers belong in a narrowly named platform library; domain helpers stay with the capability that owns the rule.
- Use singleton providers by default. Avoid request-scoped providers unless request-specific state genuinely requires them.

## Coexistence Structure

During migration, leave the current Azure source physically stable and add the Nest workspace alongside it:

```text
m6-functions/
├── src/                         # existing Azure Functions, temporary
│   ├── functions/
│   ├── services/
│   └── utils/
├── apps/
│   ├── api/                     # new Nest HTTP app
│   ├── worker/                  # new Nest consumers/jobs when ready
│   └── ops/
└── libs/                        # migrated capability code
```

For each vertical slice:

1. Extract behavior into a capability use case with ports.
2. Keep the old Azure handler as a thin adapter to that use case.
3. Add the Nest controller or worker adapter for the same use case.
4. Run characterization/contract tests against both adapters.
5. Route one endpoint or trigger to Nest and observe it.
6. Remove the Azure adapter after verified zero usage.

Do not move the entire old `src` tree on day one. Physical relocation creates noisy diffs without reducing behavioral risk.

## Route and Job Cutover

- Preserve existing public paths and response envelopes initially. Introduce a new API version only for intentional contract changes.
- Cut over at API Management or another routing layer by exact route/capability.
- Do not dual-execute state-changing requests against Azure and Nest. Shadow only safe reads; compare writes through contract tests or controlled replay.
- Preserve idempotency keys and duplicate-start handling for Temporal and recurring workflows.
- Do not replace Azure timers with `@Cron` inside every API replica. Prefer Temporal Schedules for durable workflow-related recurrence, or an external scheduler calling a worker command. If `@nestjs/schedule` is used, deploy the scheduler as a separately controlled single-active worker with distributed locking/idempotency.
- Service Bus consumers belong in `worker`, with settlement, retry, dead-letter, and idempotency behavior preserved explicitly.

## Cross-Cutting Nest Setup

- `ConfigModule` with Zod validation and namespaced configuration; fail fast on missing settings.
- Global request validation with allow-listing and transformation configured deliberately.
- Authentication/authorization guards and decorators in `platform/auth`; business authorization remains in capability use cases.
- One global exception filter that maps domain/application errors to the existing HTTP contract.
- Correlation ID and structured logging interceptor/middleware integrated with current Datadog tracing.
- OpenAPI generation for the Nest routes and a checked-in contract snapshot for migration comparison.
- Separate liveness and readiness checks for process health and dependencies such as Cosmos, Redis, Temporal, and Service Bus.
- Graceful shutdown hooks so clients and consumers drain and close connections.

## Testing Shape

- Domain tests: pure logic, no Nest testing module.
- Application tests: use cases with fake ports.
- Adapter integration tests: Cosmos emulator, Redis, Temporal test environment, and Service Bus test doubles as appropriate.
- HTTP e2e tests: Nest application plus contract snapshots matching existing Functions behavior.
- Migration characterization tests: feed the same request/fixture to legacy and Nest adapters and compare status, headers, body, persistence, emitted events, and Temporal calls.
- Keep tests close to capability code; reserve root `test/contract` and `test/integration` for cross-module/runtime verification.

## Recommended Migration Order

1. Scaffold Nest 12 workspace, platform config, logging, health, and contract test harness.
2. Migrate low-risk read-only endpoints such as status/reference reads.
3. Migrate notification CRUD and simple reference/rule endpoints.
4. Migrate reports and outbound reads.
5. Migrate country assessments, covenants, and FM setup capability slices.
6. Migrate APFS/AEFS HTTP behavior and messaging consumers.
7. Migrate workflow V2 endpoints before legacy workflow endpoints; preserve Temporal handler contracts.
8. Migrate recurring jobs and Service Bus triggers into the worker/Temporal scheduling model.
9. Move internal migrations/backfills to the `ops` app.
10. Remove legacy Azure Functions source, host configuration, dependencies, and deployment pipeline after usage reaches zero.

## Rejected Structures

- `controllers/`, `services/`, `repositories/` at repository root: organizes by technical role and scatters one business change across the whole tree.
- One giant `common` or `shared` library: recreates the current utility coupling under a new name.
- One Nest application containing HTTP, consumers, and all cron jobs: couples scaling and failure modes and risks duplicate scheduled execution.
- A microservice per current function folder: the operational overhead is not justified by independently owned domains or scaling requirements.
- Bootstrapping a complete Nest HTTP app inside every Azure invocation: increases cold-start cost and makes transport behavior difficult to reason about. During coexistence, keep Azure adapters thin and reuse application modules/use cases.

## Official Sources

- NestJS workspaces: https://docs.nestjs.com/cli/monorepo
- NestJS modules: https://docs.nestjs.com/modules
- NestJS standalone application contexts: https://docs.nestjs.com/application-context
- NestJS 12 migration guide: https://docs.nestjs.com/migration-guide
- NestJS configuration: https://docs.nestjs.com/techniques/configuration
- NestJS validation: https://docs.nestjs.com/techniques/validation
- NestJS OpenAPI: https://docs.nestjs.com/openapi/introduction
- NestJS health checks: https://docs.nestjs.com/recipes/terminus
- Azure Functions Node.js v4 model: https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node

