# OpenMotion repository guidelines

OpenMotion is a standalone container-first application at the repository root (stateless Hono API server `src/entrypoints/api.ts`, workload-split `api` / `worker-media` / `worker-render` / `catalog-sync` services backed by PostgreSQL, Redis/BullMQ, and S3 content-addressed storage, plus the diskless Studio SPA). Run commands here with the Node version pinned in `.github/workflows/ci.yml`. Preserve `package-lock.json` and `scripts/runtime-lock.json`; do not introduce workspace-only dependencies. Follow the [migration guide](docs/repository-migration.md), keep user data and credentials outside the checkout, and preserve third-party licenses.

## Project editing

Follow the [project editing contract](docs/product/edit-core.md) for changes to persisted edits. Hosted Studio runs edit-core locally and submits prepared changes through the ordered project queue. Keep subsequent edits responsive while earlier receipts are outstanding. Remote MCP can run the same edit-core in the cloud. Verify identical saved results and project undo behavior.

## Local validation

Before publishing a branch, select local checks for the changed boundary. Run `npm ci` when dependencies or lockfiles change, or installed dependencies are missing or stale; otherwise reuse the existing installation.

- Runtime or Studio changes: run `npm run check`, `npm run typecheck:studio`, `npm run build:studio` and affected deterministic tests.
- Skill, contract, installer or distribution changes: run the affected deterministic and packaging/installation checks.
- Prose-only changes that do not alter those boundaries: check links and run `git diff --check`; no dependency reinstall or Studio build is required.

PR CI keeps repository policy, source scanning and release controls for every change. Only the explicit presentation-document allowlist skips Studio, rendering and package checks when installation sections and code blocks are unchanged; Skills, installation guides, examples and unknown paths retain the full gate. Maintainability analysis runs for code and configuration changes. Distinguish CI, target-machine installation, model creation and human content acceptance. This feature migration must not merge or publish packages unless separately authorized.

## Repository collaboration instructions

Keep persistent user instructions for repository work in this file, and keep `CLAUDE.md` aligned with this shared source so every Agent follows the same rules.

1. All commit messages must be in English, including both the subject and body, as well as merge and revert messages.
2. All repository collaboration content you create or update must be in English: issue and pull request titles and descriptions, comments, review summaries, discussions, and release notes. This applies even when the user's request is in another language.
3. Before committing or submitting repository content, verify that it follows these English-language requirements.
4. Branch new work from the latest `main` and target all pull requests at `main`. Merge reviewed changes directly into `main` when authorized; do not use `feature/motion` as an intermediate integration branch.

## Repository PR review follow-up

For PR follow-up, check the live head, review threads and CI. Follow the [review checklist](docs/agent-review-and-release.md#repository-pr-review-follow-up) through resolution and re-review.

### Automatic waiting during PR follow-up

Use the [monitoring instructions](docs/agent-review-and-release.md#automatic-waiting-during-pr-follow-up) for active PR follow-up.

## Repository contribution Skills

Source-checkout contributor Skills live under `.agents/skills/`. When adding or maintaining a built-in BYOK media provider, read `.agents/skills/add-byok-provider/SKILL.md` in this checkout. It covers provider research, implementation, references and verification. These repository-local Skills are excluded from application/plugin distribution and host installation; root `skills/` continues to hold product workflows. Installed product copies may not contain `.agents/skills/`. Other Agents following `CLAUDE.md` use this same source-checkout guidance.

When applying or migrating an existing shared control in Studio, follow the [ODUI apply Skill](.agents/skills/odui-apply/SKILL.md).
For Open Design UI work, choose the repository-local Skill by intent. Use [odui-dev](.agents/skills/odui-dev/SKILL.md) for the local catalogue and live preview, [odui-build](.agents/skills/odui-build/SKILL.md) to create or evolve a component, [odui-apply](.agents/skills/odui-apply/SKILL.md) to adopt an existing component in Studio, and [odui-check](.agents/skills/odui-check/SKILL.md) before review. The component registry and component guide remain the shared source of truth.
For OpenMotion / OpenDesign Next desktop client work (Electron thin shell, universal host bridge, local atomic capabilities, Web Connect Script, two-tier signed config, environment switching, auto-update, or desktop release workflows), follow the [desktop client development Skill](.agents/skills/desktop-client-dev/SKILL.md).

## Shared design system — required for every Agent

Use [packages/design-system](packages/design-system/README.md) for shared styling. Before UI or token changes, read the [design system rules](docs/agent-studio-guidance.md#shared-design-system--required-for-every-agent).

## README writing and acknowledgements

Read the [README rules](docs/agent-product-workflows.md#readme-writing-and-acknowledgements) for all README edits and translations. Keep descriptions focused on OpenMotion and put comparisons and upstream acknowledgements in the final Acknowledgements section.

## UI design system and interaction feedback

Use shared controls, theme tokens and floating feedback. For UI changes, follow the [interaction contract](docs/agent-studio-guidance.md#ui-design-system-and-interaction-feedback) and verify the affected states in both themes.

## Workflows and guided UX

For guided flows or shared actions, read the [workflows and guided UX rules](docs/agent-studio-guidance.md#workflows-and-guided-ux).

## Core capabilities and shared APIs

Every new or extended core product capability must be callable by external Agents through the public MCP contract. This includes asset creation and management, model execution, references and versions, project import and editing, preview and export. Keep operations usable independently so external Agents can compose them into their own workflows.

1. **One capability implementation.** Define atomic operations in shared domain services with maintained inputs, outputs and error semantics. MCP adapters and application API routes call that same implementation and use the same persisted data, jobs and provider integrations.
2. **Product interfaces compose the same operations.** Build controls, workflows and in-app Agent experiences around developer and user needs. They invoke the same API or MCP capabilities exposed to external callers. HTTP and MCP may use different transport adapters, including browser file upload, while converging on the same validation and business execution. Keep presentation state in the UI and business rules in the shared service.
3. **Preserve operation semantics across entry points.** Carry explicit workspace/project/asset identities, pinned references and versions, request deduplication, conflict protection, job status and cancellation through each applicable entry point. Reuse the existing credential boundary and native editing/save authority; do not create parallel state or execution paths for interface actions.
4. **Maintain both access paths together.** When adding or changing a capability, update its public schema/discovery, applicable UI consumer, MCP onboarding and documentation in the same change. Verify equivalent results and relevant failure/conflict behavior through the affected adapters. Distinguish implemented coverage from planned capabilities and document any remaining gap explicitly.

`AGENTS.md` owns this requirement; `CLAUDE.md` links here. Apply it when designing, implementing and reviewing product capabilities.

## Studio routing and shell boundaries

For routing or shell work, use the [Studio routing and shell boundaries](docs/agent-studio-guidance.md#studio-routing-and-shell-boundaries).

## Desktop and viewport layout contract

Read the [desktop and viewport layout contract](docs/agent-studio-guidance.md#desktop-and-viewport-layout-contract) before changing shell or viewport behavior.

## Studio internationalization (i18n)

Follow the [Studio internationalization rules](docs/agent-studio-guidance.md#studio-internationalization-i18n) when changing visible Studio strings or locale behavior.

## Product architecture review

Review cross-cutting changes using the [product architecture checklist](docs/agent-product-workflows.md#product-architecture-review).

## Video production entry points

Read the [video production entry points](docs/agent-product-workflows.md#video-production-entry-points) when changing rendering, authoring or template workflows.

## MCP onboarding and capability maintenance

The Studio **MCP · Connect Agent** page is the maintained product entry for connecting external Agents over **Streamable HTTP `/mcp`** (`http://127.0.0.1:4173/mcp` for local Docker Compose, `https://<domain>/mcp` for cloud deployments) and discovering OpenMotion capabilities. Its plug icon is distinct from the model-gateway brain icon. Keep `studio/src/motion/McpConnectionPage.tsx`, `mcpCapabilities.ts`, `mcpClients.ts`, `useIntegrationInfo.ts`, their interface translations and `shared/integration.ts` aligned with the actual public contract and deployment.

When changing MCP tools, Streamable HTTP transport/auth (OAuth 2.1, PAT, `AUTH_MODE=dev`), unified OpenDesign Model Gateway capabilities, 3-way cloud asset import (`prepare_upload` + `upload_ticket`, SSRF-checked HTTPS `url`, zero-copy `library_asset`), production Skills, host adapters, template handoff, optional MCP Apps presentation or P1/P2 capability boundaries, review and update this page in the same change. Cover the affected setup steps, example prompts, template actions, capability descriptions, client compatibility (including ChatGPT Cloud on public HTTPS + OAuth 2.1), limits and FAQ. Use the deployment's actual `/mcp` endpoint and shared template catalogue; do not invent universal model access, free quota, BYOK key forms, legacy `docker exec` stdio flows or verified Agent connections. Distinguish twenty-three registered domain names (one compatibility alias, the read-only OpenGame catalog `opendesign_catalog`, four Phase 2 Design Studio HTML tools) from negotiated presentation extensions.

The MCP main page is the product-wide capability and usage handbook. Every new or changed MCP capability, and every user-facing scenario composed from existing MCP operations, must appear there in the same change—even when no tool is added. Maintain the entry point, purpose, copyable example, prerequisites, recovery guidance and actual limitations alongside the implementation. Reuse shared instruction builders between feature entry points and the handbook so project identity, revision protection and delivery requirements cannot drift. Keep atomic tool discovery distinct from scenario examples; add coverage for both. For platform export, maintain the Export panel and handbook together, including independent-copy editing, host-dependent content analysis, verified export and manual platform upload.

Run `tests/mcp-onboarding.test.ts` to verify public-tool coverage and the affected Studio connection/model tests. Check opened client tabs, copy Toasts, manual configuration, loading/recovery, template handoff and narrow layouts in both themes. Workspace reachability, native host connection, paid media generation and human visual acceptance remain separate evidence. `CLAUDE.md` points to these shared requirements.

## Template production and reuse

For template work, read the [template production and reuse rules](docs/agent-product-workflows.md#template-production-and-reuse).

## Candidate and publication controls

Before building, testing or publishing candidates, use the [release controls](docs/agent-review-and-release.md#candidate-and-publication-controls). Merge, package publication and snapshot recovery require their own authorization. Preserve exact candidate identities and published versions.
