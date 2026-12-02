# Agent studio guidance

Use the relevant sections for your task. Paths written as code are relative to the repository root. The shared entry point is [AGENTS.md](../AGENTS.md).

## Shared design system — required for every Agent

All Agents must use [packages/design-system](../packages/design-system/README.md) for interface styling. Read that package's integration and change rules before creating or changing CSS, component appearance, themes, icons, fonts, loading states or brand assets. [docs/design-system.md](../docs/design-system.md) describes the product integration; [brand guidance](../packages/design-system/brand/BRANDKIT.md) governs public brand material.

1. **One maintained source.** Define shared visual decisions in `packages/design-system`: `tokens.json` owns theme values and Studio aliases; package styles own reusable controls, materials and states; package assets own icons, fonts and brand artwork. Never create a second palette, font stack or copied component recipe inside a feature module.
2. **Reference, do not duplicate.** Application modules consume the package's CSS entry points, semantic variables, generated utilities and asset exports. Use existing roles for colors, typography, spacing, radii, shadows and motion. If a needed reusable role or recipe is missing, extend the design system first and then reference it from consumers. Do not introduce literal interface colors, fallback palettes or arbitrary visual values to bypass it.
3. **Keep the boundary useful.** Features retain their layout, content, interactions and measured geometry. Domain values such as timeline coordinates, user-selected artwork colors, image pixels and authored video styles are not application-theme tokens. Do not theme project iframes, templates or third-party artwork as a side effect of changing the editor.
4. **Change the source, then generate.** Run `npm run design:tokens` after changing token values or mirrored brand assets. Do not hand-edit generated CSS or compatibility mirrors. Old entry paths may forward to the package but must not become independent implementations. Preserve upstream attribution and font licenses.
5. **Verify propagation.** For shared visual changes, check the affected surfaces together, including both themes, startup/loading, controls and dialogs, template browsing and narrow layouts where applicable. Run `npm run design:check` and the boundary-appropriate validation above. Keep automated checks, browser inspection and human visual acceptance distinct.
6. **Keep the visual workbench independent.** `npm run design:dev` launches only the package-owned workbench. Its UI and Node service may depend on design-system sources and Node built-ins, never Studio, application services, project data or business modules. UI saves and Agent edits share `tokens.json`; downstream modules consume the generated system through their normal build/refresh. Run `npm run design:test` for workbench changes.
7. **Keep every Agent aligned.** `AGENTS.md` is authoritative; `CLAUDE.md` points to this section. Include this requirement in delegated task context and code reviews. A feature-local style exception must have a concrete domain reason; an older hard-coded value elsewhere is not permission to add another one.

The package is a local source module within the standalone root npm application. Do not add workspace-only dependencies or publish it without separate authorization.

## UI design system and interaction feedback

Check the [component library registry and contribution guide](../packages/open-design-ui/README.md) before adding a shared Studio control. Use the listed source import and update the live example when its recommended usage or behavior changes.

Record an exercised Studio consumer and an explicit adoption decision for each registered control. Follow the [contribution steps](../packages/open-design-ui/README.md#contribute-a-control) when deciding whether to enforce reuse.

Use the shared Button, IconButton or Slider for new Studio actions and range controls. The design check blocks native `<button>` and `<input type="range">` above the per-file legacy baseline. Lower the baseline when migrating a legacy control.

Follow [the shared design system](../docs/design-system.md#interaction-and-feedback-contract) for all new or changed product UI. Reuse its components and semantic tokens in both light and dark themes; do not introduce page-specific palettes or native-looking replacement controls.

- Transient action feedback, including copy, download, save and failure notices, must use floating Toasts through the shared feedback layer. Never insert these messages below buttons or into normal document flow: showing or dismissing feedback must not move content or consume layout space.
- Reuse `useToast` and `StudioToastViewport`; native dialogs must not cover or make the feedback inert. Notices must not steal focus, block the page or create another modal. Coalesce repeated feedback and respect reduced motion.
- Use anchored, non-modal dropdowns for filtering and sorting, with immediate quick filters, or grouped draft selections using category tabs, a live match count and an in-panel Apply action. Preserve individually removable selections and clear-current/clear-all actions. Do not add a confirmation dialog for routine filtering or copying an Agent instruction.
- Keep hover surfaces rounded and inset with consistent padding, align icons and chevrons, and use one focus treatment per composite control while preserving visible keyboard focus.
- Use opaque, solid theme surfaces for product UI, including menus, Popovers, tooltips, dialogs and floating controls. Match the existing shared controls; do not add frosted glass, translucent content backgrounds or background blur (`backdrop-filter`). Fix shared material recipes in `packages/design-system` rather than adding feature-local overrides. A modal scrim may dim the page with a uniform tint without blur; authored video and imported artwork remain independent content.
- Reserve geometry for slow content with shared Skeletons and poster fallbacks. Resource errors replace their reserved content and provide recovery; do not leave indefinite loading after a known failure. Stop offscreen/background video work.
- Verify actual opened menus, Toasts, loading/error states and narrow layouts in both themes. A component rendered in source is not evidence that it layers or behaves correctly in the browser.

## Workflows and guided UX

When building **Workflows**, Topic/Campaign/Role hubs, or any multi-step creation flow, make both manual execution and Agent handoff effortless, intuitive and approachable so users can complete the entire production smoothly without guesswork or form fatigue:

1. **Minimize cognitive load and form intimidation.** Never greet users with a tall grid of raw fields. Prefer a single natural-language composer with inline or expandable parameter slots, clear example hints, sensible defaults carried from upstream steps, and one-click example presets (`Try:` / **Clear**). Keep secondary parameters tucked behind progressive disclosure toggles (such as **More parameters** / **Hide parameters** or **All fields**).
2. **Support dual-mode workspaces cleanly (`Step by step` and `Agent mode`).** In **Step by step** manual mode, keep step navigation non-linear alongside a collapsible **Assets** panel, natural prompt inputs, and one obvious primary action per step. In **Agent mode** (`?mode=agent`), place shared **Assets** inline at the top left above a single **Prompt & parameters** composer (`Prompt` textarea, primary parameters, and expandable secondary fields), and pair it on the right with a concise **Copy for Agent** primary CTA (copying compact workflow/run metadata, attached **Assets** references, and `library:*` / `resource:*` Skills rather than repeating multi-paragraph step manuals), **Preview prompt** / **Hide prompt** toggle, and a grouped **Skills workflow** pipeline showing each step's Skills (`openmotion_get_skill` and `openmotion://workflow/*`) with quick jumps into step-by-step mode.
3. **Keep templates scenario-relevant and secondary.** Surface only layouts that match the active workflow by default, and place broader template catalogs or link-existing-project pickers behind progressive disclosures (`Or reuse an existing Design page` / `Or link an existing Motion project`) rather than mixing unrelated templates into a workflow.
4. **Use calm guidance for normal progress.** Unstarted steps and an empty **Assets** panel in a fresh draft are normal states, not errors. Hide empty zero-count filter chips until items exist, and use neutral inline hints with direct jump actions instead of stacked warning or alert banners.
5. **Speak plain, natural product language.** Keep visible workflow titles, steps, buttons and hints free of technical or engineering jargon (such as "full chain", "pool", "shared pool assets", "handoff", "manifest", "bundle", "revision", "offline" or "downstream"). Name actions and outcomes in clear consumer-product terms (e.g., *Workflows*, *Step by step*, *Agent mode*, *Skills workflow*, *Export*, *Assets*, *Copy for Agent*, *Start workflow*).
6. **Keep visual hierarchy flat and clean.** Avoid nested boxes inside boxes (`box-in-box`) or repetitive borders on static headers, badges, step counters and checklist items. Group overview cards cleanly on the open canvas, reserve clear single-level borders for primary interactive cards, use subtle tonal fills and semantic step icons/colors, and avoid cluttering unstarted steps with empty status circles.
7. **Support dual-track direct models and step-bound MCP write-back.** Give every step direct multimodal generation (image, video, and audio via **Generate media** or native step controls) that places results straight into **Assets**, alongside Agent-mode **Copy for Agent** and step-scoped **Copy MCP prompt** (`runId`, `stepId`, `expectedRevision`), a direct link to the **MCP · Connect Agent** guide, and **Sync** / focus-visibility refresh so external Agents can write generated, edited, or linked deliverables directly back into the active step, version history (`recordIteration=true`), and **Assets**.

`AGENTS.md` owns this requirement; `CLAUDE.md` links here. Apply it when designing, implementing and reviewing any workflow-oriented UI.

## Studio routing and shell boundaries

Follow [Studio routing and lazy-loading architecture](../docs/routing.md) whenever adding, moving or modifying a Studio page or App Shell import.

1. **Keep `WorkspaceFrame.tsx` a pure App Shell.** Register every workspace page and overlay lazily in `studio/src/router/lazyPages.ts` (using `lazyWithChunkReload` and listing its module path in `LAZY_PAGE_MODULE_PATHS`), declare route metadata in `studio/src/router/routeRegistry.ts`, and render it through `RouteViewport.tsx` or `OverlayLayer.tsx`. Never add static imports of feature pages back into `WorkspaceFrame.tsx` or `studio/src/main.tsx`.
2. **Use canonical semantic path URLs and keep route registries aligned.** Add new destinations as semantic paths across `shared/spa-routes.ts`, `studio/src/router/createAppRouter.tsx`, `studio/src/router/routeRegistry.ts`, and `studio/src/motion/workspacePageRouting.ts` together. Do not introduce new `/?page=...` query routes; keep `LegacyQueryRedirect.tsx` strictly for backward-compatible bookmarks and preserve orthogonal overlay/embed query parameters (`?templates=1`, `?embed=1`, `?hostChrome=1`, `?tracking_context=`).
3. **Preserve shell dependency isolation.** Never pull `@hyperframes/parsers` (barrel entry), `studio/src/utils/sourcePatcher.ts`, `studio/src/utils/studioHelpers.ts`, lazy page modules, or raw Studio locale JSON into the static import graph of `studio/src/main.tsx`. Extract lightweight shared constants/helpers (such as `settingsMeta.ts`, `regex.ts`, `historyShortcuts.ts`) instead of importing page or editor modules from shell chrome.
4. **Protect reserved backend and cloud prefixes.** Keep frontend routes away from `/api`, `/motion-api`, `/design-api`, `/mcp`, `/mcp-ui`, `/connect`, `/sessions`, `/editor-assets`, `/guide-assets`, `/design-system`, `/web`, `/.well-known` and `/__hyperframes_config`, and keep asset/API paths root-relative (`/`).
5. **Verify boundary regressions.** Run `npm run check` (`scripts/check-routing.ts`), `studio/src/shellBoundary.test.ts`, `tests/spa-routes.test.ts`, and `npm run build:studio` when touching routes or shell imports; do not weaken boundary checks to silence a leak.

`AGENTS.md` owns this requirement; `CLAUDE.md` links here. Apply it to all Studio routing and shell work.

## Desktop and viewport layout contract

Follow [Desktop & Responsive Layout Contract](../docs/layout-contract.md) whenever modifying Studio shells, overlays, dialogs, drawers, or desktop window chrome.

1. **Consume shared desktop safe-area variables.** Default variables live in `packages/design-system/base.css` (`--om-desktop-safe-top`, `--om-desktop-inset-left`, `--om-desktop-inset-right`, `--om-desktop-titlebar-height`) and `--om-workspace-top` is maintained by `WorkspaceFrame.tsx`. Never add `position: fixed` full-viewport overlays (`inset: 0`, `top: 0`) or centered modals (`top: 50%`) without `--om-desktop-safe-top` / `--om-workspace-top` clearance and `dvh` bounds.
2. **Keep `.om-application` a flex column.** Never replace it with hardcoded `grid-template-rows` counts; optional banners (promo, auth recovery, status) must stack cleanly below `.om-app-header` in desktop windowed mode.
3. **Preserve platform & zoom invariants.** In-flow Linux custom window controls keep `insetRight: 0`; OS-overlaid insets (macOS traffic lights, Windows `titleBarOverlay`) scale inversely with `zoomFactor`; never target a size container directly inside its own `@container` rule.
4. **Verify layout regressions.** Run `npm run check` (`scripts/check-layout.ts`) after any layout, modal, drawer, or desktop chrome edit; do not bypass or weaken the guard.

`AGENTS.md` owns this requirement; `CLAUDE.md` links here. Apply it to all Studio and desktop layout work.

## Studio internationalization (i18n)

Follow [Studio internationalization architecture and developer guide](../docs/i18n.md) whenever adding or changing Studio copy or localization files.

1. **Author by module, bundle by locale.** Keep translations organized by feature under `studio/src/i18n/*-ui.json` and register every new module file in `studio/src/i18n/manifest.ts` (`I18N_EXTENSION_SOURCES`). `studio/vite-i18n-plugin.ts` transposes them at build time into 10 independent lazy locale chunks (`en` stays 0 KB).
2. **Never statically import Studio locale JSON in runtime code.** Production modules must consume translations through `useI18n()` or `translate()` and must never statically import `studio/src/i18n/*.json`, `skill-library/*`, or `sourceCatalog.ts`. `studio/src/shellBoundary.test.ts` enforces this boundary.
3. **Complete translations, exact placeholders, no hardcoded bilingual branches.** Provide all 10 non-English locales for every new UI JSON module, keep `{var}` placeholders intact, avoid redefining existing keys with conflicting translations across files, and do not add new `locale === 'zh-CN'` UI copy branches.
4. **Verify i18n gates.** Run `npm run check` (`scripts/check-i18n.ts`), `studio/src/shellBoundary.test.ts`, and affected `studio/src/i18n/*.test.*` suites before finishing.

`AGENTS.md` owns this requirement; `CLAUDE.md` links here. Apply it to all Studio localization work.

## Claude Code notes on Interface styling

Follow the mandatory [shared design system rules](../AGENTS.md#shared-design-system--required-for-every-agent) for every style-related change. Read [packages/design-system/README.md](../packages/design-system/README.md), reuse its tokens, styles and assets, and extend the package before adding a missing reusable visual role. Feature modules must reference this source rather than maintain independent palettes or copied styles. Apply the same rule when delegating or reviewing work; authored video and domain geometry retain their own styling boundary.
For CI scope and local validation, follow [Local validation](../AGENTS.md#local-validation), including the presentation-document allowlist and the full product-content gate.

## Claude Code notes on UI design system and interaction feedback

Follow the [ODUI apply Skill](../.agents/skills/odui-apply/SKILL.md) when applying or migrating an existing shared control in Studio.
Follow the [desktop client development Skill](../.agents/skills/desktop-client-dev/SKILL.md) when working on the OpenDesign Next Electron desktop client, universal host bridge, local atomic capabilities, Web Connect Script, signed config, or desktop release pipelines.

Use opaque, solid theme surfaces for product UI, including menus, Popovers, tooltips, dialogs and floating controls. Do not introduce frosted glass, translucent content backgrounds or background blur (`backdrop-filter`). Maintain this treatment in the shared design system, not feature-local overrides. Modal scrims may use a uniform tint without blur; authored video and imported artwork remain independent. The authoritative rule is in [AGENTS.md](../AGENTS.md#ui-design-system-and-interaction-feedback).

Follow [the shared UI rules](../AGENTS.md#ui-design-system-and-interaction-feedback) and [the design-system interaction contract](../docs/design-system.md#interaction-and-feedback-contract). Transient operation results use `useToast` and `StudioToastViewport` on the floating feedback layer, including inside native dialogs; never insert success or failure notices into the content flow. Reuse semantic light/dark tokens, non-modal dropdowns (immediate quick filters; grouped draft selections with live counts and in-panel Apply), padded rounded hover states, one visible focus treatment, and shared loading/fallback geometry. Verify the actual opened states in the browser without shifting or blocking the working area.

## Claude Code notes on Workflows and guided UX

Follow [Workflows and guided UX](../AGENTS.md#workflows-and-guided-ux) for every **Workflows**, scenario or multi-step creation surface. Keep both modes simple, natural and approachable so users can complete the entire production effortlessly: support dual-mode workspaces (**Step by step** manual creation with non-linear step tabs and collapsible **Assets**, alongside **Agent mode** at `?mode=agent` combining inline **Assets** on top with a clean **Prompt & parameters** composer below and a right-hand **Copy for Agent** action + grouped **Skills workflow** pipeline copying concise metadata and Skills IDs), prefer natural prompts and progressive disclosures over tall raw forms, keep scenario templates and secondary links collapsed by default, hide empty filter noise until items exist, speak plain consumer product language without technical jargon (no "full chain", "pool", "shared pool assets", "handoff" or "manifest"), keep hierarchy flat without nested boxes inside boxes, and pair direct multimodal model generation (image, video, audio into **Assets**) with step-scoped MCP write-back (`add_pool` with `recordIteration=true`), **MCP · Connect Agent** discovery, and **Sync**.

## Claude Code notes on Studio routing and shell boundaries

Follow [Studio routing and shell boundaries](../AGENTS.md#studio-routing-and-shell-boundaries) and [docs/routing.md](../docs/routing.md). Use canonical semantic path routes kept in sync across `shared/spa-routes.ts`, `studio/src/router/createAppRouter.tsx`, and `studio/src/router/routeRegistry.ts` (no new `/?page=...` routes), register every Studio page lazily in `studio/src/router/lazyPages.ts` (`LAZY_PAGE_MODULE_PATHS`), keep `WorkspaceFrame.tsx` free of static page imports and parser barrels, avoid reserved backend/cloud prefixes (including `/mcp`), and verify `npm run check` (`scripts/check-routing.ts`), `studio/src/shellBoundary.test.ts`, and `tests/spa-routes.test.ts` on routing or shell edits.

## Claude Code notes on Studio internationalization (i18n)

Follow [Studio internationalization (i18n)](../AGENTS.md#studio-internationalization-i18n) and [docs/i18n.md](../docs/i18n.md). Keep feature copy in `studio/src/i18n/*-ui.json`, register any new module in `studio/src/i18n/manifest.ts` with all 10 non-English locales and intact `{var}` placeholders, never statically import locale JSON or `sourceCatalog.ts` from runtime code, avoid new `locale === 'zh-CN'` UI copy branches, and run `npm run check` plus `studio/src/shellBoundary.test.ts`.

## Claude Code notes on Desktop and viewport layout contract

Follow [Desktop and viewport layout contract](../AGENTS.md#desktop-and-viewport-layout-contract) and [docs/layout-contract.md](../docs/layout-contract.md). Every `position: fixed` top/full-viewport overlay or centered modal must respect `--om-desktop-safe-top` (or `--om-workspace-top`) and `dvh` bounds, `.om-application` must stay a flex column, Linux in-flow window controls must keep `insetRight: 0`, and `npm run check` (`scripts/check-layout.ts`) must pass.
