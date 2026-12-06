# ORANGE CODE — Rebranding Scope

## Goal

Rebrand the upstream OpenCode project as ORANGE CODE while preserving its existing features, provider ecosystem, integrations, and user workflows.

## Keep unchanged

- Existing CLI and TUI
- Existing provider integrations and authentication for providers other than OpenCode's own hosted service
- Local model support and model discovery
- File exploration/editing, shell permission controls, Git workflows, sessions, configuration, and other upstream features
- Upstream dependencies unless a dependency exists solely for the removed OpenCode-hosted service

## Remove

- OpenCode's own hosted Free Models and its model catalog
- OpenCode account/Console device authentication and hosted Console integration
- Runtime registrations and package exports used only by that hosted provider

## Rebrand

- Product display name: ORANGE CODE
- Product logo: orange ORANGE CODE mark
- CLI command/build artifact naming: move to ORANGE CODE branding while preserving compatibility where practical
- Documentation and user-facing descriptions

## Implementation notes

- Keep internal workspace package scopes such as `@opencode/*` until a separately verified repository-wide package migration is justified; those names are internal module identifiers, not the visible product identity.
- Preserve the upstream MIT license and copyright notices.
- Do not remove other providers, integrations, or account authentication flows.
- Avoid broad search-and-replace across internal environment variables and storage paths; compatibility and existing user data must be preserved.

## Changes committed so far

- Removed OpenCode's own hosted model provider from the core provider plugin registry.
- Removed the OpenCode provider export and package exports.
- Removed the OpenCode hosted provider implementation and its model catalog/tests.
- Removed the OpenCode Console account integration plugin registration and implementation.
- Changed the default application identity to `orange-code`.
- Replaced the provider logo artwork with an ORANGE CODE orange mark.

## Verification status

Source changes have been committed to the `orange-code` branch. Build, typecheck, and runtime regression tests have not yet been run in a local checkout; the branch must pass those checks before release.
