# ORANGE CODE — Engineering Plan

## Product goal

Create a focused terminal coding agent derived from the upstream OpenCode codebase. Preserve the reliable coding-agent workflow while simplifying provider setup and removing dependencies on hosted OpenCode services.

## Product boundaries

### Keep

- Terminal CLI and TUI
- Project/file exploration and editing
- Shell command execution with the existing permission and approval safeguards
- Git status, diff, and review workflows
- Local session history and configuration
- Core model/tool execution needed by the coding agent

### Provider model

Support two user-facing connection types:

1. **Custom API** — user-configured API key, base URL, and model identifier for an OpenAI-compatible endpoint.
2. **Local** — user-configured local endpoint and model identifier for OpenAI-compatible local inference servers (for example Ollama, LM Studio, and vLLM).

Do not ship a broad preset provider catalog as the primary setup experience. Avoid hardcoding vendor-specific assumptions where a configurable compatible endpoint works.

### Remove or avoid

- Required ORANGE CODE hosted accounts or cloud services
- OpenCode account sign-in and hosted OpenCode service dependencies at runtime
- Zen/Go hosted model services
- Unneeded branded integrations and provider-specific onboarding
- Unnecessary external runtime dependencies

A feature is not removed until its references, callers, configuration, tests, docs, and build/release paths have been checked.

## Implementation phases

1. **Baseline audit** — map package boundaries, runtime entrypoints, provider resolution, auth/config, hosted service calls, integrations, and tests. Record what is required by the CLI/TUI versus desktop/web products.
2. **Provider foundation** — implement and test the two connection types through the existing provider abstraction. Preserve secure secret handling and model selection.
3. **Hosted-service decoupling** — remove required account/service flows only after all callers and fallbacks are understood.
4. **Product cleanup** — update naming, CLI help, docs, configuration examples, and package metadata without breaking internal workspace imports.
5. **Verification** — run focused package checks, the repository's canonical checks where the environment permits, and regression tests for custom API, local endpoint, tools, permissions, sessions, and Git workflows.

## Safety and compatibility constraints

- Keep shell execution approval/permission controls intact.
- Never print or commit API keys, passwords, or local credentials.
- Keep upstream MIT license and relevant copyright notices.
- Clearly identify this as a community-maintained derivative; do not imply official OpenCode affiliation.
- Prefer small, reviewable commits. Do not delete large subsystems based only on names or assumptions.

## Current state

- Official upstream fork verified: `anomalyco/opencode`
- Default upstream branch at fork time: `dev`
- Initial product direction documented.
- Provider/service audit and implementation are still pending.
