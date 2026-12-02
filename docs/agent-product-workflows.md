# Agent product workflows

Use the relevant sections for your task. Paths written as code are relative to the repository root. The shared entry point is [AGENTS.md](../AGENTS.md).

## README writing and acknowledgements

When creating or updating any README, including alternative drafts and translations, describe OpenMotion's own capabilities, workflows and the meaning of each example. Do not introduce other products as comparisons, inspiration or source labels in the main narrative, headings, feature descriptions or showcase copy. Avoid wording such as "From MotionGit", "inspired by Hypit" or "the alternative to ...".

Consolidate references to other products, upstream origins, comparisons and source acknowledgements in the final **Acknowledgements** section. Preserve required licenses, copyright notices and detailed provenance in their source files, and link them from that section. Describe external examples accurately without presenting them as OpenMotion-generated results.

Keep technical identifiers needed for setup, supported agent/model names and explicitly requested example brand names accurate; these factual labels are not invitations to add product comparisons or inspiration commentary. Before finishing a README edit, check that product-reference commentary appears only in the final acknowledgements.

## Product architecture review

For every change, review the entire [product architecture](../docs/product/architecture.md) and decide whether it still accurately describes the product. Consider positioning, core user flows, module responsibilities, dependencies, data and API boundaries, implemented capabilities, and current limitations together.

Update the architecture only when the change makes it incomplete, inaccurate, or internally inconsistent. Keep the document coherent as a whole, and adjust related usage or technical documentation only where needed for consistency. If the architecture remains accurate, leave it unchanged; documentation edits and per-change records are not required for every commit or PR.

Use the [documentation index](../docs/README.md) for related topics. Distinguish implemented behavior, confirmed direction, hypotheses, and candidate designs. Preserve useful rationale and verification boundaries without inventing evidence. Check links and source references when editing documentation.

`AGENTS.md` is the shared source for all Agents; keep the `CLAUDE.md` entry aligned when these guidelines change. Distributable plugins include both entries and the approved documentation.

## Video production entry points

Choose the entry for the current intent directly. Each Skill's description states its scope, and [Skill routing](../docs/skills.md#职责与入口) summarises the five entries. [openmotion-production](../skills/openmotion-production/SKILL.md) handles scoped engineering under established creative decisions, preview, technical checks, troubleshooting and export; its start resource keeps short navigation and is not a mandatory router.

A directly selected specialist reads shared context and continues; do not bounce back to the production start. Small edits, audio-only changes, review-only and export-only requests resume their affected scope. Keep existing decisions and locked content. Repository development and documentation do not trigger video production.

Phase one retains twenty-three registered domain names (eighteen video/workspace openmotion_ names including the openmotion_assets compatibility alias, the read-only OpenDesign Kernel v2 OpenGame catalog opendesign_catalog — whose former names openmotion_game_catalog and openmotion_game_asset_search stay dispatchable as hidden aliases — plus four openmotion_design_* tools retained for Design Studio HTML projects, which return `501 FEATURE_DEFERRED_P2` in Cloud Phase 1) for non-App clients; negotiated MCP Apps connections additionally discover the read-only final-video presentation Tool (template recommendations remain an independent optional extension), defined in [the contract](../docs/mcp-phase1-tools.md). MCP clients connect over Streamable HTTP `/mcp` (OAuth 2.1 or workspace Personal Access Token; never browser session cookies) and read the same workflow guidance through `resources/list` and `resources/read`, beginning at `openmotion://workflow/production/start` or the already-selected specialist. The pinned engine guide is `openmotion://engine/SKILL.md`. The workflow-reading Tool is internal compatibility only. Media generation routes through the unified OpenDesign Model Gateway (`MODEL_GATEWAY_MODE=opendesign`, or `MODEL_GATEWAY_MODE=mock` for deterministic local fixtures) without workspace BYOK API-key forms; the supporting [openmotion-media](../skills/openmotion-media/SKILL.md) Skill (`openmotion://workflow/media/start`) and [openmotion-design](../skills/openmotion-design/SKILL.md) (`openmotion://workflow/design/start`) remain aligned with the five creative video routes. Follow conditional references and reuse complete document bodies. Native authoring belongs to the shared production/native guide. Technical export verification, visual quality and actual playback remain separate. See [Skill routing](../docs/skills.md).

## Template production and reuse

For changes under `library/templates/catalog/`, follow [the contributor workflow](../docs/template-repository.md#contributor-loop). Commit editable project source under the template's `source/` directory, refresh `source/manifest.json`, and keep `template.json.entry.files` paths, byte lengths and SHA-256 hashes aligned. Repository and hosted project files do not require `r.open-design.ai` URLs, a ZIP upload or a new `sourceArchive`; do not make those a contribution or test prerequisite. Existing CMS URLs remain migration inputs, and CMS-mode tests retain their separate download contract.

Local Studio/MCP read registered source files from the checkout; fetch optional LFS bytes for local validation. After final review, maintainers use **Prepare and merge PR** for media transfer and merge. After merging, the main catalog workflow publishes source objects and metadata to R2 automatically. Website CMS publication is a separate internal operation, only performed when explicitly requested. Do not ask contributors to upload revised project files or ZIPs to the old CMS service to complete a repository PR.

`openmotion-template-to-video` implements the default template route and reuses shared context/edit and managed-project revision protection. Unchanged requests are delivered by opening the template in the editor; edited content is checked by playing it in the editor preview, with native snapshots only for layout; completed video creation/content edits follow the shared final-video delivery flow; unchanged template opening and explicit draft, editor-only or review-only work do not render unless requested. `openmotion-video-to-template` separately produces a portable reusable template from a video; it does not replace ordinary video recreation. Visual acceptance belongs to the user. Repository work does not invoke production Skills.

## Claude Code notes on Repository template contributions

For repository template edits, follow [Template production and reuse](../AGENTS.md#template-production-and-reuse): commit source and refresh manifests/file identities; repository/hosted files need no old CMS URL or uploaded ZIP. Maintainers use **Prepare and merge PR** after review, and main synchronization publishes hosted source automatically. Website CMS publication requires a separate explicit request.

## Claude Code notes on Product documentation

Follow the [README writing and acknowledgements rule](../AGENTS.md#readme-writing-and-acknowledgements) for every README, alternative draft and translation. Keep the main narrative, headings and showcase copy focused on OpenMotion and what each example demonstrates. Put other-product comparisons, inspiration, source-product labels and upstream acknowledgements only in the final **Acknowledgements** section; do not use headings such as "From MotionGit". Preserve licenses and provenance, and keep required setup identifiers, supported agent/model names and explicitly requested example brand names accurate. Verify this placement before finishing README edits.

The design-system workbench is an independent package-owned editing surface. Keep it free of Studio and business-module imports; UI edits and Agent edits update the same design-system source. Run `npm run design:dev` to open it and `npm run design:test` for its save/conflict/independence checks.
