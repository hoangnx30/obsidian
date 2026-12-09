# OMP Starter Extension and LSP Integration

## Scope
External developer-tooling explanation, inspected 2026-10-31 from tung-dnt/omp-starter main (package version 0.28.0). Related: [[M6 Operations and Testing]]. This plugin is separate from M6 application code.

## Plugin discovery and execution
The marketplace catalog `.omp-plugin/marketplace.json` declares starter@omp-starter with source `./`. Installation makes its package available to OMP. `package.json` lists runtime entrypoints in `omp.extensions`, including `extensions/setup.ts` and `extensions/lsp-guard.ts`. OMP loads each module and invokes its default-exported factory with a host-provided ExtensionAPI object. The `import type` declaration supplies TypeScript types and is erased at runtime; it does not itself create the connection. OMP supports TypeScript extension modules directly.

## Guard boundary
`extensions/lsp-guard.ts` registers a tool_call handler using pi.on. Before a bash call from a supported coding subagent, with Jev setup done and TYPESAFE_API_KEY available, it invokes decide from `extensions/lib/lsp-guard.ts`. The lib file is an ordinary imported module, not an independently registered extension or language server. It filters commands, handles the # text-search bypass, and blocks at a judged probability >= 0.85. Missing keys, errors or unanswered judgments let the command run. The returned block reason asks the agent to use lsp or write to xd://lsp; it does not automatically translate grep into an LSP call.

## Language server boundary
OMP provides the native LSP client/tool. The starter tools wizard installs or reuses language-server executables, verifies them and merges approved entries into native lsp.json (normally ~/.omp/agent/lsp.json, profile-aware). Tooling code is under extensions/lib/tooling.ts and extensions/lib/tooling/. Language servers such as typescript-language-server, gopls and rust-analyzer analyze the project; the AI requests operations through OMP. The wizard also configures DAP debuggers as a separate integration.

## Sources
- [Package registration](https://github.com/tung-dnt/omp-starter/blob/main/package.json)
- [Marketplace catalog](https://github.com/tung-dnt/omp-starter/blob/main/.omp-plugin/marketplace.json)
- [Guard entrypoint](https://github.com/tung-dnt/omp-starter/blob/main/extensions/lsp-guard.ts)
- [Guard library](https://github.com/tung-dnt/omp-starter/blob/main/extensions/lib/lsp-guard.ts)
- [Setup entrypoint](https://github.com/tung-dnt/omp-starter/blob/main/extensions/setup.ts)
- [Tooling documentation](https://github.com/tung-dnt/omp-starter/blob/main/README.md#language-tooling-starter-tools)
- [Official extension contract](https://omp.sh/docs/extension-authoring)
- [Official code intelligence](https://omp.sh/docs/code-intelligence)
