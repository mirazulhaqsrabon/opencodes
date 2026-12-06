# ORANGE CODE

**A focused, open-source terminal coding agent.**

ORANGE CODE is a community-maintained derivative of [OpenCode](https://github.com/anomalyco/opencode), focused on a simple provider setup and a dependable terminal-first coding workflow.

## Project direction

- **Custom API** — configure an OpenAI-compatible API with your own base URL, API key, and model ID.
- **Local model** — connect to a local OpenAI-compatible endpoint, including tools such as Ollama, LM Studio, and vLLM.
- **Core workflow** — explore and edit project files, run approved shell commands, inspect Git changes, and manage coding sessions.
- **No hosted account requirement** — the intended product workflow will not require an ORANGE CODE cloud account.

Provider simplification and service removal are planned changes; they are not claimed to be complete yet.

## Status

ORANGE CODE is in early development. The upstream codebase is being audited before provider and service integrations are changed. Until those changes are implemented and tested, existing upstream behavior may remain.

## Development

This repository follows the upstream Bun/TypeScript monorepo structure. See [AGENTS.md](./AGENTS.md) for repository-specific development and verification rules.

## Upstream and licensing

ORANGE CODE is derived from [anomalyco/opencode](https://github.com/anomalyco/opencode). It is not affiliated with or endorsed by the OpenCode team. The upstream MIT license and applicable copyright notices are retained in [LICENSE](./LICENSE).

