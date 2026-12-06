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

## Architecture audit

Initial source inspection found these main seams:

- `packages/ai/src/providers/index.ts` exports the large protocol/provider implementation catalog.
- `packages/ai/src/providers/openai-compatible.ts` already provides a generic OpenAI-compatible API with configurable base URL and API-key authentication. This is the strongest starting point for both custom and local endpoints.
- `packages/core/src/provider.ts` owns built-in provider package loading and model/provider runtime state.
- `packages/core/src/plugin/provider.ts` registers provider-specific integration plugins, including local endpoint discovery plugins for Ollama, LM Studio, and vLLM.
- `packages/core/src/plugin/provider/local.ts` contains reusable local endpoint discovery and model registration logic.
- `packages/core/src/plugin/provider/opencode.ts` is a separate account/Console integration with device OAuth, token refresh, workspace config, skills, and event watches. It is not the same thing as the AI protocol provider in `packages/ai/src/providers/opencode.ts`.
- Provider authentication and secret resolution are centralized in the AI package; preserve this boundary rather than adding ad-hoc key storage.

### Audit conclusion

Do not delete the large provider catalog or the local discovery modules wholesale. First establish the smallest runtime dependency graph for the CLI/TUI, then route user setup through two simple connection types while retaining the generic protocol and safe credential handling. The hosted Console integration can be removed only after its plugin registrations, consumers, flags, configuration, and tests are accounted for.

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
- ORANGE CODE development branch created: `orange-code`
- Product README and engineering plan committed.
- Initial provider architecture audit recorded; implementation and full runtime dependency audit remain pending.
