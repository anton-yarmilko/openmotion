# Claude Code

Read and follow [AGENTS.md](AGENTS.md) before working in this repository. It is the shared source of instructions for all Agents.

Use `CLAUDE.md` as the Claude Code instruction entry. Record future repository-rule updates here and keep them aligned with `AGENTS.md`.

Follow the [project editing contract](docs/product/edit-core.md) when changing Studio, cloud or headless editing behavior. Hosted Studio submits locally prepared edits in order. Programmatic clients can submit semantic commands.

## Branch workflow

Branch new work from the latest `main` and target all pull requests at `main`. Merge reviewed changes directly into `main` when authorized; do not use `feature/motion` as an intermediate integration branch.

Follow [Repository PR review follow-up](AGENTS.md#repository-pr-review-follow-up) after opening or updating a repository PR: verify feedback, fix and validate, reply and resolve, then report the live review/CI/conflict state. Keep merge and publication authorization separate.

For ongoing follow-up, use `Monitor` when this session exposes it, following [Automatic waiting during PR follow-up](AGENTS.md#automatic-waiting-during-pr-follow-up); otherwise use the documented session wait and report its lifetime.

## Interface styling

Follow the shared [repository rules](AGENTS.md) and open the [Claude Code notes](docs/agent-studio-guidance.md#claude-code-notes-on-interface-styling) for this task.

## Repository template contributions

Follow the shared [repository rules](AGENTS.md) and open the [Claude Code notes](docs/agent-product-workflows.md#claude-code-notes-on-repository-template-contributions) for this task.

## Candidate and publication controls

Follow the shared [repository rules](AGENTS.md) and open the [Claude Code notes](docs/agent-review-and-release.md#claude-code-notes-on-candidate-and-publication-controls) for this task.

## UI design system and interaction feedback

Follow the shared [repository rules](AGENTS.md) and open the [Claude Code notes](docs/agent-studio-guidance.md#claude-code-notes-on-ui-design-system-and-interaction-feedback) for this task.

## Workflows and guided UX

Follow the shared [repository rules](AGENTS.md) and open the [Claude Code notes](docs/agent-studio-guidance.md#claude-code-notes-on-workflows-and-guided-ux) for this task.

## Product documentation

Follow the shared [repository rules](AGENTS.md) and open the [Claude Code notes](docs/agent-product-workflows.md#claude-code-notes-on-product-documentation) for this task.

## MCP onboarding

The MCP main page is the shared capability and usage handbook for **Streamable HTTP `/mcp`** (OAuth 2.1 + PAT; ChatGPT Cloud supported on public HTTPS + OAuth 2.1) and the unified OpenDesign Model Gateway (no workspace BYOK forms). Follow [MCP maintenance](AGENTS.md#mcp-onboarding-and-capability-maintenance) for every capability change and every scenario built from existing tools, even without a new tool. Update its entry points, examples, prerequisites, recovery, P1/P2 boundaries and limitations in the same change; reuse shared instruction builders with feature UI and test both atomic tool coverage and scenario coverage. Platform export must remain aligned between Export and the handbook.

Follow [MCP onboarding and capability maintenance](AGENTS.md#mcp-onboarding-and-capability-maintenance). Changes to Streamable HTTP MCP, 3-way cloud asset import, unified OpenDesign media generation, Agent adapters, templates or optional presentation must keep the Studio connection page, capability descriptions, setup instructions and compatibility boundaries current in the same change.

## Core capabilities and shared APIs

Follow [Core capabilities and shared APIs](AGENTS.md#core-capabilities-and-shared-apis). Every new or extended core capability must support external MCP calls. Product controls and in-app Agents may compose these capabilities according to developer and user needs, using the same API or MCP operations and shared domain implementation. Preserve the same data, job, version, validation and conflict semantics across entry points; keep public discovery, applicable UI consumers, documentation and adapter verification aligned.

## Studio routing and shell boundaries

Follow the shared [repository rules](AGENTS.md) and open the [Claude Code notes](docs/agent-studio-guidance.md#claude-code-notes-on-studio-routing-and-shell-boundaries) for this task.

## Studio internationalization (i18n)

Follow the shared [repository rules](AGENTS.md) and open the [Claude Code notes](docs/agent-studio-guidance.md#claude-code-notes-on-studio-internationalization-i18n) for this task.

## Desktop and viewport layout contract

Follow the shared [repository rules](AGENTS.md) and open the [Claude Code notes](docs/agent-studio-guidance.md#claude-code-notes-on-desktop-and-viewport-layout-contract) for this task.
