---
type: architecture
status: implemented-local-release-gated
created: 2026-11-25
updated: 2026-11-25
tags:
  - knowledge-base/project
  - m6/architecture
  - m6-container-app
---

# M6 Container App Native Runtime and Exceptions

## Goal

Migrate every scheduled job and internal-dev capability from `m6-functions` into `m6-container-app`, with native Nest ownership rather than one-to-one Azure Functions structure. The user explicitly requested a dedicated logger, typed configuration service and consistent app-wide exceptions.

This refines [[M6 Container Apps Jobs and Internal Tools Migration Plan]] and [[M6 Functions NestJS Migration Architecture]]. It does not authorize deployment, source trigger retirement, automatic schedules or production data changes.

## Native ownership

- `AppConfigModule` owns `@nestjs/config`. `ConfigService<ApplicationConfig,true>` reads schema-parsed namespaces with `skipProcessEnv:true`. Only `platform/config/environment.ts` reads raw environment values.
- Inject transient `AppLogger`. Native ConsoleLogger owns JSON, severity, error/cause serialization and structured credential redaction. `LogScopeService` owns bounded AsyncLocalStorage correlation.
- HTTP correlation starts before parsers. Verified authorization supplies actor identity. A finite job owns command/execution correlation through cleanup and final status. No tracing exporter or current span is invented.
- Delete logging-only Function contexts, manual loggers, console calls, environment getter facades and obsolete callers. Retain actual workflow contexts, verified actors, cancellation and domain data.
- Redis owns SDK clients and lifecycle. Callers pass keys/data and an optional logical client ID. M3 accepts optional delegated tokens, not synthetic requests. Shared concurrency stays pure and framework-independent.

## Exception contract

Use standard Nest exceptions and one injected global HTTP filter. Errors use RFC 9457 `application/problem+json` with `type`, `title`, `status`, `detail`, `instance`, `requestId` and optional validation `errors`.

Intentional public 4xx retain safe actionable messages. Every 5xx keeps its HTTP status but returns generic detail; the server logs the original exception, stack, nested cause and safe request correlation. Do not trust arbitrary SDK status/code fields, reclassify whole operations as400, or discard causes in contextual integration errors.

A malformed, expired or invalidly signed JWT is401. An identity-provider/JWKS outage is a server failure, not proof of bad credentials. Unknown provider failures retain their cause and become503. Actor enrichment follows successful verification and authorization.

Failed downloads must remove compression, attachment, range, content-length and ETag headers before the JSON problem response. Otherwise an unchanged `Content-Encoding:gzip` makes the client fail decoding the error. A committed response cannot change format safely; abort instead of appending JSON or falsely completing a truncated response.

Retained batch outcomes need separate care. Mixed results may keep deliberate207 contracts. A wholly failed unexpected operation must not claim200/success. Log original per-item errors, retain only safe client summaries, and keep server-only causes out of serialized results. Public input-only CSV errors remain400, not generic500.

Caller-only invalid selectors, artifact scope/name/path, default database selection and CSV input are intentional 4xx before I/O. Invalid actors or schemas loaded from persisted state are internal 500, not public input failures. `LOG_LEVELS` must include `error`; configuration cannot silently disable required diagnostics.

Unexpected cancellation failure stops destructive document reconciliation and further cancellation. A typed already-closed/missing execution may follow the documented reconciliation rule. Team batch outcomes count confirmed writes, preserve two-phase M3 safety and never expose arbitrary upstream messages.

## Shutdown proof

The installed Nest module-destroy hook uses `Promise.allSettled`, logs rejections and resolves. Therefore a resolved `app.close()` does not prove successful cleanup.

Owned Cosmos, Redis, Temporal and SMTP resources record actual cleanup exceptions in one per-application `ShutdownFailureService`. The job checks that state before its final status. This is explicit lifecycle state, not a logger callback, a framework patch or a generic cleanup orchestrator. Cleanup retains original causes and idempotent closed state.

Owned Temporal RPC and connection close can fail together. The technical client owner preserves both originals in native `AggregateError.errors`, including non-Error/undefined throws, while caller-owned sessions stay open. Migration CLI entry guards use Node 24 `import.meta.main`; path/URL equality silently skipped checks through macOS symlink paths. A pipeline-wired CLI regression exercises real symlink invocations and invalid-input rejection.

## Current evidence and limits

Before the business-owned refactor below, the native suite passed 917 tests with 0 failures and 1 opt-in Temporal integration skip. Separate HTTP E2E passed 20, deployment-input 12, and E2E targeting/artifact 9. Strict TypeScript, production build, caller typecheck/build and native/coverage/executable CLI gates passed. Type-aware lint exited 0 with warnings, not lint-clean. The compiled manifest reconciles 32 commands and 160 business routes against source `483e6af8e97ba46682c4834a31b7aa0af452840a`, excluding fallback routes.

The native boundary audit observed one raw environment snapshot at the approved loader and zero logging parameters, manual logger constructions or console calls. The gate rejects former controller catch-and-write patterns.

Independent HTTP correction review approved; independent native correction review found no unresolved must-fix. Batch/cause/classification/cleanup gaps are repaired and executed regressions passed. Corrections and dependency security updates are tracked in [Task 1562959](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1562959).

Actual owned-resource proofs passed for Cosmos/Redis persisted reference sync and conditional maintenance, signed HTTP/JWKS plus Temporal history, Cosmos-backed LOCAL restart, compiled MailService/MailHog, and standalone Nodemailer verified TLS. Restart returns a fresh run but does not itself persist the binding; no worker ran. The inherited `default` task queue was isolated by namespace. Application SMTP is intentionally local-only cleartext MailHog, so standalone SDK TLS is not application/cloud SMTP proof.

The latest non-root amd64 image ran HTTP and finite commands, retained correlated server stacks/causes, rejected missing auth configuration, and kept private request query data out of logs. Its local image ID is `sha256:4c89e7d709e9e8ae034e00bec99dcbbf44db040495a0bf7a63020fe299b25b5f`, not an approved ACR manifest digest. Targeted adm-zip 0.6.1, axios 1.20.0 and nodemailer 10.1.4 upgrades produced a zero-vulnerability production audit. Ordinary compiled Node requires the CJS `@temporalio/proto` default import even where Vitest accepts synthetic named imports.

The actual E2E caller UI showed its opted-in operations target in expanded connection settings; its owned tab/server were closed without submitting mutations. Default Functions targeting remains unchanged. Azure authorization/RU, private networking, Key Vault, approved capacity/cadence budgets, legitimate Angular gateway flow, every external business side effect and cutover remain release gates. No source trigger retired, schedule activated, cloud deployed, commit or PR created.

Contracts live in `m6-container-app/docs/migration/implementation-contract.md`, `error-handling.md`, the full plan and runtime runbook. Current workspace evidence includes `output/m6-native-tests-final.json`, `m6-http-policy-corrections-final-review.json`, `m6-native-corrections-final-review.json`, `m6-native-verified-image-runtime-proof.json` and the Cosmos/Redis/Temporal/mail runtime reports. Related [[M6 Operations and Testing]] and [[M6 Internal Dev Caller Authorization Helpers]].

## Readability formatting follow-up

The user requested formatting and blank lines, not another behavior refactor. Formatted all 388 TypeScript files under `src/` and `test/` with the existing Prettier settings, separated methods and logical control-flow groups, and checked canonical AST equivalence before writes. Prettier, strict TypeScript, production build and native/coverage gates passed. Logic tests retained 917 pass and one gated skip; HTTP E2E retained 20 pass. Actual compiled HTTP smoke retained liveness 200, unauthenticated 401, malformed JSON 400 and generic readiness 503 with request correlation.

No API/signature/configuration change, dependency update, Docker rebuild or deployment accompanied formatting. The earlier local image proof remains historical for the pre-format source snapshot. Original formatting evidence is `output/m6-format-equivalence-before-native-refactor.json`, `output/m6-format-tests.json` and `output/m6-format-runtime-smoke.json`; the rerunnable spacing/equivalence tool is `output/m6-format-migration-code.mjs`.

## Business-owned refactor and three-developer authorization

Technical `TemporalClientService` now owns SDK connection lifetimes and generic primitives. Domain `TemporalWorkflowService` owns workflow identity, start, restart and notification rules. A leaf domain module avoids full-module cycles; business features no longer import admin use cases. Removed the obsolete mixed SDK service, notification forwarders, one-caller reassessment facade and admin leaf module.

Consolidated APFS/AEFS rule files into one typed ordered policy source while retaining separate assets, real scheduled order and different reviewer sources. The snapshot migration now has explicit request-local state and private load/preflight, recovery, apply and completion phases. It retains backup/journal transitions, ETag guards, partitions, audit, cache and readback order. Private types remain beside their sole service; shared contracts and protocol schemas stay with their domain owner. No types-only file per interface or generic migration framework.

The operator-role-only guard had missed the source's exact-three-developer restriction. Restored those three fixed OIDs through typed auth configuration and one discriminated route-policy owner. Internal-dev requires the actual verified `oid`; matching `sub`, operator role, approved keys client, impersonation header or LOCAL cannot bypass membership. The three developers need not additionally hold the generic operator role. Generic manual-job HTTP triggers remain operator-only, key discovery approved-client-only, and probes public. The compiled gate checks all 162 registrations, including 123 internal-dev, 36 operator, two public and one keys route; fallbacks do not inflate the 160-business-route coverage count.

Current verification passed 954 logic tests with zero failures and one gated skip, plus 28 HTTP tests. The gated integration passed separately on an owned Temporal server. Strict types, production build, formatter AST equivalence, architecture/coverage/authorization gates and executable CLI checks passed; type-aware lint exited zero with warnings. Compiled before/after replay matched 56 monitoring scenarios and 14 snapshot scenarios with isolated external I/O. These traces do not certify actual Cosmos query/RU or cloud delivery parity.

Owned Temporal SDK execution verified history, exact-run force termination, duplicate/restart policy, cached/borrowed/pending session lifetimes and original RPC/close error preservation. An actual compiled AppModule HTTP proof used owned JWKS and real RS256 validation, admitting all three original developers without a role and rejecting role/sub/LOCAL/impersonation/keys-client bypasses and invalid tokens. It also exposed the real server's configured 37-second activity heartbeat through HTTP. Absent duration stays null and zero stays zero; configured timeout is not an observed heartbeat interval. Correlation UUIDs are generated by the server, not accepted from an untrusted request header. All owned proof resources were closed and ports released.

Tracked corrections are [Task1563072](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1563072) for original-plus-close failures, [Task1563082](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1563082) for configured heartbeat omission, and [Task1563084](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1563084) for developer authorization. Evidence is under workspace `output/m6-native-refactor-*`, `output/m6-native-internal-dev-http-runtime.json` and the content-revision review snapshot. The previously verified Docker image predates this refactor; no new image, live Entra/gateway or cloud/worker-completion proof is claimed. No deployment, source retirement, retry/schedule activation, commit or PR occurred.

Independent behavior, security, maintainability and comment reviews approved revision `eff7d09cecebdef51c9d41948bd3c30190e2f3442698d9cf21827813a71607a7` with no must-fix. Applied exactly two unused test-import deletions and two comment deletions afterward; production AST equivalence and exact test delta are recorded. Full suites, types/build, formatting and architecture/coverage/CLI gates passed again. Delivery revision is `1cfda8719ab2f4a7f18a038d14d221ba9339721143864e60851697098eae1b87`, with fingerprints and review reports retained under `output/m6-native-refactor-*`. Tasks1563072/1563082/1563084 are closed for locally verified corrections. Task1562543 and all cloud release gates remain open.


## How Azure Container Apps Jobs executes this application

An Azure Job is persisted configuration for an image, command, input, resources, identity, secrets and trigger. An execution is one invocation of that configuration. A replica is one container instance within an execution. Completing an execution stops its containers, not the Job definition.

The shared Docker image defaults to `node dist/main.js` for the HTTP Container App. `infra/container-apps/job.bicep` overrides its command to `node dist/main.job.js <jobCommand> --input <jobInput>`. The finite entrypoint validates input, selects one catalog command, boots its Nest application context without an HTTP listener, runs the business service, closes owned clients and exits. Failed or partial outcomes set exit code1; cleanup failures also fail the run. AppLogger emits correlated JSON with command and an application-generated executionId. That ID is not automatically the Azure execution name.

There are 32 registered CLI commands, not 32 provisioned Azure Job resources or active cron schedules. The current Bicep template creates one selected Job per deployment settings object. Its trigger is Manual, retry limit0, parallelism1 and completion count1. Timeout, CPU and memory require approved explicit values. Deployment does not execute it. Source cron metadata in the command catalog does not schedule the Node process or configure Azure. Scheduled execution requires a separate approved trigger change, five-field UTC cron and source-writer cutover.

Internal-dev remains on the HTTP app. The inspected `/api/regions/trigger-sync` handler invokes the same domain service in that HTTP process; it does not submit an Azure Job execution. The three-OID HTTP policy does not authorize ARM job starts. Azure CLI, Portal Run now and ARM starts use Azure RBAC. Start permission is sensitive because an execution template can override its image, command and environment while using available secrets and managed identities.

Use Azure Execution history for platform outcome and configured environment console/system logs for diagnostics. Durable business effects remain in Cosmos, Redis, external delivery systems and workflow storage, not process memory. Parallelism1 limits replicas inside one execution, not overlapping executions or HTTP writers. Retry starts work again and cannot roll back prior writes or mail. The current retry0 is a temporary release safety choice while idempotency/recovery remains gated, not a guarantee against interruptions.

Source evidence: `src/main.job.ts`, `src/commands/run-job.ts`, `src/commands/job-catalog.ts`, `Dockerfile`, `infra/container-apps/job.bicep`, `pipelines.yml` and `src/modules/reference-sync/reference-sync.controller.ts` in `m6-container-app`. Official references: [Azure Jobs concepts, triggers, permissions and executions](https://learn.microsoft.com/en-us/azure/container-apps/jobs) and [environment log monitoring](https://learn.microsoft.com/en-us/azure/container-apps/log-monitoring). Two actual compiled CLI probes rejected an unknown command and invalid input with exit1 before selected-module bootstrap. Evidence `output/m6-container-job-explanation-smoke.json` proves validation only, not a successful business run or Azure deployment. Related [[M6 Container Apps Jobs and Internal Tools Migration Plan]].

Scheduling is configured on the Azure Job with `triggerType: 'Schedule'` and `scheduleTriggerConfig.cronExpression`, not a Nest `@Cron` decorator. For example, daily20:00 Vietnam time is daily13:00 UTC, so its five-field cron is `0 13 * * *`. Keep the selected image/command/input and existing resource/identity/secret settings. The current repository template still hardcodes Manual and has no cron parameter; this is an explanation, not an implemented schedule activation. For an already scheduled Job, the documented `az containerapp job update --cron-expression` changes its cron. The CLI update reference does not expose `--trigger-type`, so do not suggest that flag as a Manual-to-Schedule shortcut. Prefer versioned infrastructure settings over Portal-only changes. Cron requests a start at that time; provisioning and process startup add latency. Disable the corresponding legacy writer before cutover and account for overlapping executions.

For independently scheduled operations, each Azure Job resource stores its own trigger and selected command. A hundred independent Job configurations do not require a hundred hand-run CLI commands or image builds. Declare a collection of unique Job names and per-command settings, then use a [Bicep resource/module loop](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/loops) in one deployment. Resources share the M6 image but have separate args, cron, timeout and permissions. Repeating the same resource name does not create distinct Jobs. The quickstart image in Microsoft's sample does not contain M6 code. The current repository pipeline accepts one jobSettings object; collection deployment is not implemented. Combining operations under one dispatcher can reduce resources but shares execution failure/retry/timeout behavior and needs explicit application logic; it is not automatic discovery of Functions timers.

Bicep is Microsoft's declarative infrastructure-as-code language, saved in `.bicep` files. It describes Azure resources and their desired properties, not application business behavior. Deployment compiles it to an ARM JSON template and Azure Resource Manager creates or updates the declared resources. Stable names and deployment scope identify existing resources on repeated deployments. Unlike a sequence of CLI create commands, a versioned template describes the target configuration and supports resource/module loops and preview through what-if. Bicep does not execute business jobs or act as their scheduler; the deployed Azure Schedule trigger does that. The existing M6 `infra/container-apps/job.bicep` describes a Job, and the pipeline deploys it. Merely editing or committing that file does not change Azure. [Official Bicep overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview).




