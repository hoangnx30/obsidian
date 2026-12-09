---
name: omp-pstack-model-preferences
description: OMP scout/sonic use5.6luna; implementation/review6.1sol; routing on
type: user
modified: 2026-11-24T16:47:26Z
---

The user explicitly selected and approved persisting these OMP agent model overrides in `/setup-pstack`: `scout` and `sonic` use `openai-codex/gpt-5.6-luna`; `poteto-agent`, generic `task`, `reviewer`, `security-reviewer`, `thermo-nuclear-code-quality-review-subagent`, `thermo-nuclear-review-subagent`, `comment-sicko` and `seance` use `openai-codex/gpt-6.1-sol`. **Why:** this is the user's confirmed per-group choice, not an inferred model speed/price ranking. **How to apply:** preserve native `task.agentModelOverrides` in `~/.omp/agent/config.yml`; do not silently substitute another model or Claude-family aliases. All selected slugs were listed by `omp models --kind chat`, and a fresh CLI read verified the persisted mapping.

The user chose global pstack routing **on**, written as the sole `session hook: on` line in `~/.omp/pstack-models.md`. On OMP that file controls routing across profiles, not role-model selection; native OMP configuration owns model overrides. `modelRoles.default` remains `openai-codex/gpt-6.1-sol` and `task.enableEffort` remains false. **How to apply:** leave main model/reasoning untouched unless explicitly asked; do not write role rows or effort suffixes to the OMP pstack sheet. A new session loads the routing hook; no Claude `@include` is needed.
