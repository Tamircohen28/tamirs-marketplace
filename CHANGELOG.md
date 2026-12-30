# Changelog

All notable changes to the tamirs-marketplace catalog are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [Unreleased]
- **Cursor 3.11 (+2026-12-07 / desktop 3.34.14):** desktop pin **3.33.23 → 3.34.14**; `changelog_date` **2026-11-06 → 2026-12-07**; `cli_changelog_date` → **2026-12-05**. Document **Multiplayer Agents** (team marketplace path for shared-surface Cloud Agents). `Tamircohen28/plugins` redirects here. Catalog remains manifest-only. Cursor-only.
- **Cursor 3.11 (+2026-11-06 / desktop 3.33.23):** desktop/`validated_against`/`latest_known` **3.32.10 → 3.33.23**. Document **3.33** chat-import skip-on-timeout and Cloud Agent week-of-2026-11-09 controls. Catalog remains manifest-only. Cursor-only (`Tamircohen28/plugins` alias).

- **Cursor 3.11 (+2026-11-06 / desktop 3.32.10):** desktop/`validated_against`/`latest_known` **3.31.15 → 3.32.10**; `cli_changelog_date` **2026-11-17 → 2026-11-19**. Document IDE+Agents Window notes through **3.31** (marketplace install progress/admin refusal; MCP admin limit labels). Catalog remains manifest-only. Cursor-only (`Tamircohen28/plugins` alias).


- **Cursor 3.11 (+2026-11-06 / desktop 3.31.15):** desktop/validated/latest pin **3.30.14 → 3.31.15** (download API 2026-11-22); `cli_changelog_date` **2026-08-26 → 2026-11-17**. Feature pin **3.11** / **2026-11-06**. Document IDE 3.30 marketplace install progress / admin-refusal UX and CLI through **2026-11-17**. Catalog remains manifest-only. Cursor-only.

### Changed
- **`tamirs-superpowers` installs from the tag `claude-full` on Claude.** That tag is the
  full plugin (30 skills, 10 agents, hooks, mod) built for Claude from each release from
  6.7.1 on, with one plugin manifest in the tree; the source repository holds nested ones.
  The Codex entry stays on `master` through `CODEX_REF_OVERRIDES` in
  `scripts/generate-marketplaces.py`, because the tag carries no Codex files, and the
  Cursor entry has no ref.
- **Claude Code 2.1.346 validated live (2026-12-13).** `validated_against` and
  `latest_known` advance **2.1.332 → 2.1.346** against a local `claude --version` of
  2.1.346 (no 2.1.338, 2.1.342, 2.1.343 or 2.1.344 was published).
  `claude plugin validate --strict .` passed on the marketplace manifest and
  `make validate-skills` passed with 0 findings on `.agents/skills`. The install guide
  now documents `/plugin install <git address>` (2.1.337: `git@`, `https://` or
  `owner/repo`) as a way to install one plugin without the catalog, and covers
  `requiredByOrganization` in `claude plugin list --json` (2.1.335), the 64 KB
  frontmatter limit (2.1.340; `run-plugins-catalog` has 477 bytes) and accept edits mode
  asking before every `mv` (2.1.340; unattended runs need `Bash(mv *)`). 2.1.336 made
  `--strict` fail on files in a plugin's `bin/` folder and 2.1.346 eased that to a note;
  this repo has no `bin/` folder. Nothing in 2.1.333 – 2.1.346 changes the marketplace
  manifest schema. Only the Claude Code entry changes; README badge/table, quick-start
  and install index tables, `platform-targets.json`/`.md` and
  `docs/user/install/claude-code.md` updated to match. Closes #53.
- **Claude Code 2.1.332 reviewed (2026-11-25).** `validated_against` and `latest_known`
  advance **2.1.327 → 2.1.332** (documentary review of the published changelog).
  `plugin.json` gains `optionalDependencies` (2.1.331, a per-plugin field), and managed
  `extraKnownMarketplaces` marketplaces auto-update by default from a release on or after
  November 30, 2026 (opt out with `"autoUpdate": false`), documented in the install
  guide's Managed section.
- **Claude Code 2.1.327 reviewed (2026-11-18).** `validated_against` and `latest_known`
  advance **2.1.322 → 2.1.327** (documentary review of the published
  `anthropics/claude-code` CHANGELOG.md; no 2.1.324 was ever published — the sequence
  jumps 2.1.323 to 2.1.325). `plugin.json` gains `engines["claude-code"]` to range-gate
  installs by Claude Code version (a per-plugin field, not one this catalog's own
  marketplace manifest declares — tracked as a Future opportunity for the three listed
  plugins). Marketplace `ref` can now pin a full commit ID, with the caveat that a
  Claude Code older than 2.1.325 can't clone a marketplace pinned that way; this
  catalog's entries all pin a branch, so unaffected. Scheduled tasks and `/loop` now
  ask before running a skill that declares `allowed-tools` or hooks — this catalog's
  own `run-plugins-catalog` skill declares `allowed-tools: [Bash]`, so this is a real,
  documented behavior change for anyone automating it unattended (`Skill(run-plugins-catalog)`
  in `permissions.allow` keeps it unattended). `npm`/`pip`/`uv`/`cargo`/`github`/`gh`
  are now reserved marketplace names (unaffected); a malformed `renames` entry no
  longer breaks a marketplace's other renames (this manifest has none); unsafe
  plugin-folder paths/links are now skipped and reported by `claude plugin validate`
  (this catalog's manifest already validates clean); a malformed `plugin.json` display
  field is now tolerated rather than refused (relaxation only). 2.1.327 ships no
  catalog-manifest-relevant change. README badge/table, `platform-targets.json`/`.md`,
  and `docs/user/install/claude-code.md` updated to match.
- **Claude Code 2.1.322 reviewed (2026-11-11).** `validated_against` and `latest_known`
  advance **2.1.319 → 2.1.322** (documentary review of the published
  `anthropics/claude-code` CHANGELOG.md; no 2.1.320 was ever published — the sequence
  jumps 2.1.319 to 2.1.321). Two reliability fixes land directly on this catalog's
  installs: plugin auto-updates and `/plugin` marketplace updates no longer re-download
  a plugin for every worktree or folder of a repository, and project skills/commands/
  agents no longer stay missing after their folder disappears and returns mid-session
  (`git stash` and similar), including after entering a worktree. Managed
  `extraKnownMarketplaces` is hardened: a declared marketplace name can no longer be
  taken over by another source, documented in the install guide's Managed (enterprise)
  environments section. 2.1.322 itself ships one line (Vertex fast mode) with no catalog
  surface. README badge/table, `platform-targets.json`/`.md`, and
  `docs/user/install/claude-code.md` updated to match.
- **Claude Code 2.1.319 validated live (2026-11-06).** `validated_against` and
  `latest_known` advance **2.1.318 → 2.1.319** (GitHub release v2.1.319, matched by a local
  `claude --version`). `claude plugin validate --strict` passed on the marketplace manifest
  and on `.agents/skills` against the 2.1.319 CLI. The release changes no marketplace
  manifest field: its plugin-facing items (`--add-dir` marketplaces waiting for the trust
  dialog, `claude plugin update` installing newly added dependencies, `${CLAUDE_PLUGIN_ROOT}`
  in `subagentStatusLine`) are host-side. README badge and target tables, the quick-start
  and install index tables, and `platform-targets.md` updated to match.
- **CI:** the `CI` workflow now runs on Node **26** (was 22) and sets a `concurrency` group
  (per PR / ref, `cancel-in-progress: true`) so superseded runs are cancelled. Job names
  (and therefore required checks) are unchanged.
- **Platform sync 2026-11-06.** Cursor validated/latest pin **3.27.22 → 3.29.9**
  (download API stable build, matched by a local `cursor --version`; changelog through the
  2026-11-05 Live Apps entry, which does not touch plugins). Install docs use Cursor's
  renamed **Dashboard → Plugins & MCPs** section. OpenCode **1.18.29 →
  1.19.5** (npm `latest`, GitHub Latest and the official installer agree); the separate
  OpenCode 2.x line is documented as unverified because it drops `opencode debug skill`.
  OpenCode 1.19.5 and Codex 0.167.0 were then validated live (isolated config homes):
  `opencode debug skill` resolved `run-plugins-catalog`, and `codex plugin list` resolved
  all three catalog plugins, so both `validated_against` values now match `latest_known`.
  Claude Code (2.1.318) was already current.
- **Cursor 3.11 (+2026-10-20 / desktop 3.27.22):** advance the catalog's Cursor
  validated/latest pin **3.18.9 → 3.27.22** (documentary review: official download API
  stable build plus cursor.com/changelog through Agent SDK GA). Install docs note IDE
  3.23–3.27 changes relevant to catalog consumers (team/org MCP allowlists, service tokens,
  removal of Required team-marketplace plugins, MCP OAuth hosted-callback reliability,
  Resume-after-crash). The supported floor stays **3.18.9**. Cursor-only.
- **Codex 0.167.0 reviewed.** `latest_known` for Codex advances **0.153.4 → 0.167.0**
  after a changelog-only review of 0.163.0–0.167.0 (no portable marketplace schema
  change; 0.165.0's stricter Git marketplace URL validation does not affect this
  catalog's plain GitHub URLs). `.codex-version` tracks 0.167.0; the documentary
  validation baseline stays 0.153.4.

### Added
- **Repo standards (marketplace-gold).** `scripts/validate-marketplace.sh` checks all three
  manifests (and runs `claude plugin validate` when the CLI is present). It is wired into
  `make validate` with the CLI step skipped. Cursor's GitHub-URL sources are reported as
  warnings because Cursor documents only path sources.
  `docs/user/catalog.md` covers catalog maintenance. `config/docs/doc-standards.json` and
  `scripts/check-doc-standards.sh` (`make check-doc-standards`, part of `make validate`)
  hold every human-facing doc to the canonical footer. CODEOWNERS now names the
  supply-chain paths, and the README's plugin table becomes `## Catalog`, with descriptions
  synced to the catalog.
- **`/plugin` Discover/Browse missing-description fix documented (Claude Code
  2.1.265).** Before 2.1.265, browsing a plugin that exists only as a marketplace
  entry (not yet installed) could show no description at all. Re-confirmed all
  three catalog entries (`tamirs-superpowers`, `jose-claudinho`, `headhunter`)
  carry a real one-line `description` in `.claude-plugin/marketplace.json`, so
  every entry now benefits from the fix.
- **Marketplace entry description now authoritative over `plugin.json`'s
  (Claude Code 2.1.265).** Plugin display metadata now prefers the marketplace
  entry's own `description` field over the plugin's own `plugin.json`
  description. Documented in `docs/agent-guidelines/style.md` — this repo's
  `.claude-plugin/marketplace.json` descriptions are now the text Claude Code
  actually shows browsing this catalog, not merely informational metadata.
  Checked via `grep` that no doc here claimed the opposite; none did.
- **`--json` on `claude plugin install/uninstall/update/enable/disable`, and
  `errorDetails`/`noteDetails` on `claude plugin list --json` rows documented
  (Claude Code 2.1.268).** Every plugin lifecycle subcommand now has
  machine-readable output, and a broken or noted catalog install now carries a
  structured reason instead of only a pass/fail row. Documented in the install
  guide's Useful-flags section and as a new Troubleshooting row.
- **`/plugin` menu instant-apply extended to enable/disable, no
  `/reload-plugins` needed (Claude Code 2.1.268).** Previously only a fresh
  `/plugin install` (2.1.221) activated without a reload; enabling/disabling
  from the menu now does too. Documented alongside the existing
  instant-activation note.
- **Plugin/marketplace git-source-URL secret redaction confirmed (Claude Code
  2.1.268).** Error messages no longer echo a token or password embedded in a
  git source URL. This catalog's three manifests already use the
  credential-free `github`+`repo` shorthand, never a raw URL with embedded
  credentials, so no entry here was ever exposed either way — noted in
  `docs/agent-guidelines/security.md` as a defense-in-depth confirmation and a
  standing rule for contributors testing a URL-form source locally.
- **`claude plugin eval` documented (Claude Code 2.1.269).** A new subcommand that runs
  a plugin's own eval suite against Claude Code and produces a scored, reproducible
  JSON+HTML report. Documented in the install guide's Useful-flags section as a way to
  smoke-test a listed plugin — none of this catalog's three plugins ship an eval suite
  of their own yet, but this is the mechanism to point a future one at.
- **Plugin archive extraction hardening noted (Claude Code 2.1.269).** Before 2.1.269, a
  plugin archive extracted for a session could be readable by other local users, keep
  world-writable bits, or leave stale files surviving re-extraction. This catalog's
  three manifests use only `github` sources (never `archive` sources), so no plugin
  installed from here was ever exposed either way — documented in
  `docs/agent-guidelines/security.md` as a defense-in-depth entry alongside the
  existing git-source-URL redaction rule.
- **`--accept-command <sha256>` on `claude plugin install`/`update` documented (Claude
  Code 2.1.271).** Accepts exactly the command a previous `--json` run displayed,
  instead of the broader `-y`. Documented in the install guide's Useful-flags section
  alongside the existing 2.1.268 `--json` note, a natural pairing for a contributor
  scripting a catalog install smoke test.
- **`claude plugin install`/`/plugin install --marketplace <source>` documented (Claude
  Code 2.1.275).** Names the marketplace explicitly instead of relying on the
  `name@marketplace` suffix. Documented in the install guide's Useful-flags section as
  the way to disambiguate a plugin install once both this catalog and a plugin's own
  standalone marketplace are added.
- **Terminal-session syncing of claude.ai skills/plugins documented (Claude Code
  2.1.275).** The `@synced` behavior documented under 2.1.239 (cloud sessions only)
  now also applies to terminal sessions, with `syncClaudeAiSkills: false` /
  `syncClaudeAiPlugins: false` opt-outs. Documented alongside the existing 2.1.239
  section in the install guide.
- **AGENTS.md-as-CLAUDE.md-fallback noted (Claude Code 2.1.277).** In a project with no
  CLAUDE.md, Claude Code now reads AGENTS.md directly. This repo ships both (`CLAUDE.md`
  imports `AGENTS.md`), so nothing changes here, but AGENTS.md now documents that it is
  also read directly by Claude Code on any project lacking a CLAUDE.md of its own.
- **TaskOutput tool removal reviewed (Claude Code 2.1.277).** A breaking change —
  searched every skill, doc, and script in this repo (`search_code` for `TaskOutput`)
  and found zero references, so nothing here is affected.
- **Claude Code 2.1.278 live-CLI confirmation.** The 2.1.275 → 2.1.278 delta below was
  first reviewed by changelog only (no `claude` CLI on that run's runner); this run's
  runner has `claude` 2.1.278 installed, so `claude --version` now confirms the target
  live, and `make validate` plus `make validate-skills` (`claude plugin validate
  --strict --json .agents/skills`) were both re-run against it and passed clean.
- **`installed_plugins.json` commit-staleness fix noted (Claude Code 2.1.280).** Before
  2.1.280, updating a plugin installed from a GitHub repository could leave
  `installed_plugins.json` recording the install-time commit instead of the commit the
  update actually fetched. Directly relevant since all three of this catalog's plugins
  use `github` sources — documented in the install guide's Update section.
- **`manifest.json` skill-trash bug reviewed (Claude Code 2.1.280).** Before 2.1.280, a
  `manifest.json` listing a skill's name could cause Claude Code to wrongly move that
  skill in `~/.claude/skills/` into `.trash/`. Searched this repo end to end and found
  no `manifest.json` anywhere, so this catalog never triggered it — noted as a
  defense-in-depth entry in `docs/agent-guidelines/security.md` for anyone developing a
  plugin skill locally.
- **Claude Code 2.1.280 live-CLI confirmation.** This run's runner has `claude` 2.1.280
  installed and `claude --version` confirms it live, continuing from the prior 2.1.278
  live confirmation (2.1.279 shipped no published changelog entry). `make validate`,
  `make validate-skills`, and `scripts/check-platform-targets.sh --assert-current` were
  all re-run against it and passed clean.
- **`claude plugin update` scope resolution documented (Claude Code 2.1.281).** Without
  `--scope`, the command now resolves the scope a plugin is installed at instead of
  assuming user, so project-scoped installs update without `--scope project`. Documented
  in the install guide's Update section, with the older-CLI workaround.
- **New `claude plugin validate` hook/MCP checks documented (Claude Code 2.1.281).** A
  warning for an unquoted `${CLAUDE_PLUGIN_ROOT}` in shell-form hooks, `.mcp.json` checks
  (silently-dropped entries, undeclared `${user_config.*}`, insecure URLs), and no more
  unknown-field reports for `privacyPolicyUrl`/`supportUrl`. Added a testing-guide bullet
  for validating the plugin repos this catalog lists. This repo itself ships no
  `hooks.json`, `.mcp.json` or `plugin.json` and carries no `privacyPolicyUrl`/`supportUrl`
  workaround, so its own `claude plugin validate --strict .` run has nothing to flag.
- **Claude Code 2.1.281 live-CLI confirmation.** This run's runner has `claude` 2.1.281
  installed; `make validate`, `make validate-skills`,
  `scripts/check-platform-targets.sh --assert-current` and
  `claude plugin validate --strict .` all passed clean against it.
- **`claude plugin install --config <server>.<key>=<value>` and `claude plugin configure
  <plugin>` documented (Claude Code 2.1.285).** Sets a bundled `.mcpb` MCP server's own
  settings at install time instead of a separate `/plugin` → Configure visit, or inspects/
  sets them afterward, including non-interactively with `--values-stdin`. Documented in
  the install guide's Useful-flags section — directly relevant to `headhunter`'s Gmail/
  Calendar/Notion/Todoist integrations — and noted in `docs/agent-guidelines/security.md`
  as the preferred, shell-history-safe way to set a bundled server's secrets.
- **New `claude plugin validate` marketplace-name and style-path checks documented
  (Claude Code 2.1.283).** A `marketplace.json` entry naming a plugin/marketplace Claude
  Code can't actually install now fails validation instead of passing silently, and a
  plugin declaring `outputStyles`/`themes`/`monitors`/`lspServers` paths that are missing
  or outside its own directory is now caught too. Re-ran `claude plugin validate --strict
  .` against this catalog's own manifest (clean) and against all three listed plugin
  repos as a read-only audit (no findings). Documented in
  `docs/agent-guidelines/testing.md` and as a new troubleshooting row.
- **`claude plugin marketplace add` replace-notice documented (Claude Code 2.1.284).**
  Now says when it replaces a marketplace already registered under the same name from a
  different source, and how to undo it. Documented as a new troubleshooting row.
- **`claude plugin uninstall` settings-file safety fix noted (Claude Code 2.1.282).**
  Before 2.1.282, uninstalling a plugin whose settings file still enabled it, or that
  couldn't be read, could silently delete that plugin's saved options/secrets anyway.
  Fixed in 2.1.282 — documented under Uninstall in the install guide and as a new
  troubleshooting row.
- **Claude Code 2.1.286 live-CLI confirmation.** This run's runner has `claude` 2.1.286
  installed; `make validate`, `make validate-skills`,
  `scripts/check-platform-targets.sh --assert-current` and
  `claude plugin validate --strict .` all passed clean against it, covering the full
  2.1.282 → 2.1.286 delta in one pass.

### Changed
- **Platform target: Claude Code `validated_against` and `latest_known` both
  2.1.278** (from 2.1.263), reviewed by changelog for the 2.1.275 → 2.1.278 delta,
  then confirmed live this run — the runner's `claude --version` reports `2.1.278
  (Claude Code)`, matching the target exactly (see below for the prior run's live
  2.1.274 verification). 2.1.276 shipped no itemized entries beyond bug fixes —
  reviewed, nothing to adopt. 2.1.278 changed Auto mode's default classifier for
  API/Enterprise/Bedrock/Vertex/Foundry/gateway users to the server-side one
  (`CLAUDE_CODE_AUTO_MODE_SERVER=0` to opt out) plus a new `/status` row — a
  billing/runtime change with no marketplace-manifest, plugin-source, or
  skill-loading surface here. `scripts/validate-marketplaces.py` (JSON schema +
  plugin-name parity across the three generated manifests), `make validate`, and
  `claude plugin validate --strict --json .agents/skills` were all re-run against
  the live 2.1.278 CLI and passed clean. The
  2.1.275/2.1.277 items adopted above (`--marketplace <source>`, terminal-session
  claude.ai sync, the AGENTS.md fallback note, and the TaskOutput removal review)
  are the only new catalog-facing surface in the 2.1.275 → 2.1.278 delta.
- **Platform target: Claude Code `validated_against` and `latest_known` both
  2.1.281** (from 2.1.278), confirmed live this run — the runner's `claude --version`
  reports `2.1.281 (Claude Code)`, matching the target exactly. 2.1.279 shipped no
  published changelog entry, so the reviewed delta is 2.1.278 → 2.1.281 directly. In
  2.1.281: the `claude plugin update` scope fix and the new `claude plugin validate`
  hook/MCP checks (both adopted above); the `--plugin-dir`, `--channels`, `plugin
  uninstall`, `known_marketplaces.json`, `"attribution": false`, `--agents`,
  `mcp_tool`-hook and `/batch` items, the claude.ai-skill short-name display, and all
  gateway, auto mode, session-resume, `/plugin` UI and platform-specific (VSCode/web/
  Claude Tag/Code Review) entries have no marketplace-manifest, plugin-source, or
  skill-loading surface here. In 2.1.280: Claude Opus 5.5 as the default Opus model and
  more list mouse support (no manifest surface); the `installed_plugins.json`
  commit-staleness fix and the `manifest.json` skill-trash fix (both noted above, in
  Update and in `security.md` respectively); and a disabled-skill icon fix plus
  `/plugin`/`/skills`/`/mcp` icon-consistency fixes (terminal-UI-only). `make validate`,
  `make validate-skills` (`claude plugin validate --strict --json .agents/skills`), and
  `scripts/check-platform-targets.sh --assert-current` were all re-run against the
  live 2.1.281 CLI and passed clean. Prior to
  this run, `validated_against` and `latest_known` reached 2.1.274, validated
  live — the `claude` CLI on that run's runner reported `2.1.274 (Claude Code)`,
  matching the target exactly. Reviewed
  the full 2.1.274 changelog entry line by line, all four items: Git LFS files
  in plugin/marketplace clones now stay pointers instead of downloading — this
  catalog has no LFS-tracked assets (`git lfs ls-files` is empty, no
  `.gitattributes`); a fix for a plugin loaded from a `.zip` being served from a
  stale extraction after overlapping reloads — every plugin here uses
  `"source": "github"`, never `.zip`/archive; a fix for plugins with a top-level
  `$schema` key in `hooks/hooks.json` wrongly showing an 'unknown key' notice —
  this repo ships no `hooks.json` anywhere; and the new
  `CLAUDE_CODE_MCP_STARTUP_WAIT_MS` env var — this catalog defines no MCP
  servers of its own. None of the four touch marketplace-manifest,
  plugin-source, or skill-loading behavior in a way this catalog can act on.
  2.1.273 was reviewed line by line the prior run: every New-Features line
  restated or extended an item already reviewed in the 2.1.271 delta below
  (gateway hint headers, MCP-disconnect notification, `--remote-control`
  session forking, Remote Control fast mode, `/config` panel mouse support,
  `--drain-marker-file`, per-command `allowed_domains`, `omitClaudeMd`,
  `--accept-command <sha256>` — already adopted and documented, the
  `modelPricing` multiplier, and a spinner tip) — nothing new to adopt on a
  second look. None of 2.1.273's Bug Fixes, Improvements, or Changes entries
  touch marketplace-manifest, plugin-source, or skill-loading behavior;
  checked directly for the closest candidates: skills synced from claude.ai
  staying available after an org disables Skills (this catalog's own skill is
  a plain repo skill, never cloud-synced) and sign-in with a Claude account now
  also requesting access to claude.ai plugins (an account-scope change, not a
  marketplace or install-flow change). 2.1.273's VSCode/Windows/Claude-Code-on-
  the-web/Claude-Tag/Code-Review platform-specific entries are all
  host/editor/chat-app-side with zero surface here. Covers the full 2.1.264 →
  2.1.274 delta across six runs: 2.1.264 and 2.1.266 shipped no itemized
  changelog entries beyond bug fixes/reliability improvements — reviewed,
  nothing to adopt; 2.1.270 and 2.1.272 are likewise compatibility-only bug-fix
  releases with nothing to adopt beyond the version bump (2.1.270's one fix was
  a 2.1.269 regression where read-only git commands in Bash unexpectedly
  re-asked for permission in a long-running session). Adopted/documented above
  under Added: the Discover/Browse missing-description fix and the marketplace-
  description-authoritative change (both 2.1.265); the plugin-lifecycle
  `--json` flags, `errorDetails`/`noteDetails` on `plugin list --json`, the
  `/plugin` menu instant-apply extension to enable/disable, and the
  git-source-URL secret redaction confirmation (all 2.1.268); `claude
  plugin eval` plus the plugin-archive-extraction security hardening note
  (both 2.1.269); and `--accept-command <sha256>` on `claude plugin
  install`/`update` (2.1.271). Reviewed and not applicable, checked directly rather than
  assumed: an enterprise `managed-mcp.json` parse-failure fix (2.1.271) — no
  `managed-mcp.json` or managed MCP servers are configured for this personal
  catalog; `omitClaudeMd` agent frontmatter / `--agents` JSON (2.1.271) — this
  catalog ships no custom or plugin subagents; per-command `allowed_domains` on
  Bash/PowerShell/Monitor in auto mode with sandboxing (2.1.271) — this
  catalog's scripts declare no network-domain requirements and this guide
  documents no Bash permission-rule examples; a `modelPricing` multiplier above
  1 (2.1.271) — no gateway/chargeback configuration exists here; SECURITY fixes for a plugin path containing a backslash bypassing
  the symlink containment check (2.1.265) and a marketplace entry path
  containing a backslash bypassing the containment check (2.1.267) — `grep`
  for a backslash across all three manifests found zero hits, and `find . -type
  l` confirms no symlinks anywhere in this repo; `--plugin-dir` for
  multi-plugin local hot-reload (2.1.265) — this repo's contributor workflow
  never drives Claude Code against a local plugin folder; plugin directories
  starting with `..` wrongly refused (2.1.265) — this catalog's entries are
  always `github` sources, never local directories; a plugin's default
  component folder silently skipped on a symlink loop (2.1.265) — no symlinks
  anywhere in this repo; `claude plugin validate` rejecting a plugin path whose
  directory name begins with two dots (2.1.268) — same reason, no
  local-directory plugin paths here; a default monitors file or root
  `SKILL.md` silently skipped when it couldn't be checked (2.1.268) — re-ran
  `claude plugin validate --strict --json .agents/skills` live against the
  2.1.268 CLI and it reports `"success": true` with an empty `contents` array,
  so this catalog's root `SKILL.md` was already checked cleanly either way; a
  bare-`!` deny/ask permission rule leaking beyond its settings source
  (2.1.269) — this catalog documents no `Read()`/`Edit()` permission-rule
  examples anywhere; organization plugins via managed settings not loading in
  headless sessions (2.1.269) — no managed-org marketplace or
  `enabledPlugins` configuration exists here; plugin `headersHelper` consent
  prompts showing a misleading URL path (2.1.269) — none of this catalog's
  three manifests use `headersHelper`; plugin errors showing `[redacted URL]`
  for Windows paths starting with `@` (2.1.269) — no Windows-specific paths or
  scripts here; and skills synced from claude.ai now named
  `anthropic-skills:<name>` (2.1.269) — this catalog's own skill is a plain
  repo skill, never cloud-synced. Everything else in 2.1.264–2.1.274 is
  host/session/UI-side with zero marketplace-manifest, plugin-source, or
  skill-loading surface. `claude plugin validate --strict --json
  .agents/skills` (via `scripts/report-skill-validation.py`) and a full `make
  validate` (regenerate + validate manifests, `make agent:check`, 3 plugins in
  sync, no drift) both passed clean against the live 2.1.274 CLI.
- **Platform target: Claude Code `validated_against` and `latest_known` both
  2.1.286** (from 2.1.281), confirmed live this run — the runner's `claude --version`
  reports `2.1.286 (Claude Code)`, matching the target exactly, covering five releases
  (2.1.282 → 2.1.286) in one pass. 2.1.282: the `claude plugin uninstall`
  settings-safety fix (adopted above). 2.1.283: the two new `claude plugin validate`
  checks (adopted above); `claude plugin details`' MCP-server-count fix and `claude
  plugin marketplace remove` now listing removed plugins (host UX, no manifest
  surface); plugins with no `version` field restoring at their source's newest commit
  when cache is missing (already true of this catalog's three plugins — no behavior
  change here). 2.1.284: the `marketplace add` replace-notice (adopted above); a
  `sparsePaths` marketplace-cloning fix (this catalog sets no `sparsePaths`) and a
  failed-first-install dependency-version-range fix (this catalog's one
  cross-marketplace dependency has never hit that path). 2.1.285: `--config
  <server>.<key>=<value>` and `claude plugin configure` (both adopted above); an SSH
  git-program fix for marketplace/plugin installs and a `plugin disable`/`enable`
  case-mismatch settings fix (this catalog's names are already all lowercase); improved
  marketplace git-address-refused and git-URL-validation error messages (this catalog's
  sources are the credential-free `github`+`repo` shorthand, never a raw URL). 2.1.286:
  plugin errors for a refused marketplace now say why instead of "not found" (a
  refinement of the existing "Marketplace file not found" troubleshooting row); plugin
  installs now refuse npm sources that are git repos or folders and install
  dependencies only from registry packages (this catalog uses only `github` sources,
  per AGENTS.md). Everything else across 2.1.282 → 2.1.286 (Sonnet 5.5's later
  refinements, permission-prompt/list/scrollbar/`/hooks`/`/theme` UI polish, retry/
  fallback/auth/MCP-connection fixes, Remote Control, sandbox, vim mode, and VSCode/
  Cloud sessions/Claude Tag/Code Review platform-specific items) is host/session/UI-side
  with zero marketplace-manifest, plugin-source, or skill-loading surface. `make
  validate`, `make validate-skills` (`claude plugin validate --strict --json
  .agents/skills`), `scripts/check-platform-targets.sh --assert-current`, and `claude
  plugin validate --strict .` were all re-run against the live 2.1.286 CLI and passed
  clean. No manifest schema or field change was needed anywhere in this range. Prior
  to this run, `validated_against` and `latest_known` reached 2.1.281 — see above for
  that delta and the install guide's per-version sections for the full history.
- **Platform target: Claude Code `validated_against` and `latest_known` both advance
  to 2.1.293** (from 2.1.286), confirmed live this run — the runner's `claude
  --version` reports `2.1.293 (Claude Code)`, matching the target exactly, covering
  seven releases (2.1.287 → 2.1.293) in one pass. **2.1.287:** Claude Mods, a new
  plugin component type that runs in-process on Claude Code and the Desktop Code tab.
  This catalog ships no `plugin.json` of its own and so cannot carry one directly, but
  `tamirs-superpowers` already does (`mod/register.tsx`) — confirmed live by
  re-cloning that repo and running `claude plugin test .`: 21/21 mod tests pass.
  Documented in the install guide's What-you-get section. **2.1.289:** fixed `claude
  plugin validate` silently skipping a plugin folder that also held a marketplace
  manifest — directly relevant, since all three listed plugin repos ship both
  `plugin.json` and `marketplace.json` side by side for their standalone install path.
  Re-ran `claude plugin validate --strict --json` against each on the fixed CLI:
  `headhunter` still has its 3 pre-existing unknown-field warnings; `tamirs-superpowers`
  and `jose-claudinho` are clean — and, as part of this re-run, confirmed that
  `tamirs-superpowers`' previously-flagged 27 unquoted-`${CLAUDE_PLUGIN_ROOT}` hooks.json
  warnings are now fixed upstream (zero warnings). **2.1.290:** added `claude plugin
  validate --json`'s `gatingHooks` report; run against `tamirs-superpowers`' mod as an
  audit, surfacing 4 gating hooks with no `.catch` — flagged below under Future
  opportunities for that repo's own nightly, since the fix belongs there, not here.
  **2.1.292:** plugin/skill names over 256 characters are now ignored (checked — the
  longest name anywhere in this catalog or its three plugins is 19 characters);
  `claude plugin test` now reports a mod's `expect` failures instead of passing
  silently (re-verified via the 2.1.287 test run above); and `claude plugin install
  --marketplace <source>` now adds that marketplace first if needed, collapsing
  `marketplace add` + `install` into one command — documented in the install guide's
  Useful-flags section. Reviewed with no catalog surface: 2.1.287's MCP elicitation and
  `alwaysLoad:false` change (no `.mcp.json` here); 2.1.288's `$.ui.selection()` mod API,
  built-in `gh api`, and `--max-findings` (host/mod-dev-side); 2.1.289's teammate
  `agent.spawn` and idle/waiting agent states (mod API only) and the Bash deny/ask
  bypass fix (host security); 2.1.290's `tool.check` `agentId`/`ceiling` and
  `ThemeKey`/`Color` mod-hook typings (mod-dev surface only); 2.1.291 (bug fixes only);
  2.1.292's `prompt.autocomplete` mod event and workflow-agent `agent.spawn` support
  (mod API only) and the stdio MCP protocol-negotiation default (no `.mcp.json` here);
  and 2.1.293's Claude Haiku 5.5, `subagentStatusLine` `agentType`, `isDeferred` on
  `$.tool.register` for mods (relevant to a mod registering its own tools —
  `tamirs-superpowers`' mod registers none today), and the HTTP MCP memory-leak fix
  (none of this catalog's three plugins run an HTTP-type MCP server — all three are
  `stdio`, checked via their own `.mcp.json`). `make validate`, `make validate-skills`,
  `make assert-contract`, `scripts/check-platform-targets.sh --assert-current`, and
  `claude plugin validate --strict .` all passed clean against the live 2.1.293 CLI.
  No manifest schema or field change was needed anywhere in this range.
- **Platform target: Claude Code `validated_against` and `latest_known` both advance
  to 2.1.300** (from 2.1.293), confirmed live this run — the runner's `claude
  --version` reports `2.1.300 (Claude Code)`, matching the target exactly, covering
  seven releases (2.1.294 → 2.1.300; 2.1.297/2.1.298 do not exist as public releases)
  in one pass. The reviewed delta centers on a **hook-failure semantics change spanning
  three releases**, audited against the sibling plugin repos since this catalog ships
  no `hooks.json`/`plugin.json` of its own: **2.1.295** added `onFailure: "block"` for
  command/HTTP hooks; **2.1.299** then changed the *unset default itself* so that an
  action a plugin hook can block is now refused, not let through, when the hook can't
  be handed the call or can't hand back an answer; and **2.1.294** fixed `prompt`/
  `agent` hooks written as natural-language instructions allowing what they should have
  blocked. Re-ran `claude plugin validate --strict --json` against all three listed
  plugin repos on the live 2.1.300 CLI: `tamirs-superpowers`' mod still registers 4
  gating hooks (`agent.spawn`, `prompt.submit`, `tool.call`, `session.compact`) with no
  `.catch` — previously a soft, runtime-dependent finding, now resolved by 2.1.299 to
  fail **closed** (escalated under Future opportunities for that repo's own nightly,
  and documented in the install guide and `docs/agent-guidelines/security.md` and
  `testing.md`). Also newly observed, not tied to a numbered changelog entry: `claude
  plugin validate --strict --json` on 2.1.300 reports a "CLAUDE.md at the plugin root is
  not loaded as project context" warning for all three listed plugin repos, absent from
  the 2026-10-07 audit on 2.1.293. `headhunter` still carries its 3 pre-existing
  unknown-field warnings; `jose-claudinho` is otherwise clean. Re-ran `claude plugin
  test .` against `tamirs-superpowers`' mod suite live: 21/21 pass, unchanged. Reviewed
  with no further catalog surface: 2.1.295's Program Status Protocol, `$.ui.notify` and
  mod-`Button` children (mod-dev/terminal-UI only), the MCP tool-description cut raised
  to 16,384 characters and claude.ai-connector MCP protocol 2026-07-28 default (no
  `.mcp.json` here), and the `claude plugin validate` README-install-line advice (this
  catalog's README already has one); 2.1.296's `code` gateway-policy key,
  `autoCompactWindow` for subagents, the default MCP description/instruction limit
  rising 2,048→4,096, and Sonnet 5.5 cache-read repricing (no gateway, subagents,
  `.mcp.json`, or billing surface here); 2.1.299's `$.prompt.media`/
  `$.session.identity()` for managed-settings mods, idle compaction,
  `UserPromptSubmit` now running before skill/command expansion, and MCP allow rules
  matching only the exact named server (no `.mcp.json` or Bash permission-rule examples
  in this catalog's docs); and 2.1.300's `virtualText` mod decorations,
  `$.ui.view({agentId})`, the new `prompt.change` mod hook, `updatedInput` from
  PreToolUse/PermissionRequest hooks now being validated (all mod-dev/hooks surface for
  `tamirs-superpowers`' own mod, not this manifest-only catalog), and the removal of the
  no-op `--sandbox`/`--no-sandbox` flags from `claude remote-control` (unused by this
  catalog's scripts). `make validate`, `make validate-skills`, `make assert-contract`,
  `scripts/check-platform-targets.sh --assert-current`, and `claude plugin validate
  --strict .` all passed clean against the live 2.1.300 CLI. No manifest schema or
  field change was needed anywhere in this range.

### Fixed
- **`scripts/check-action-pinning.sh` decided its verdict by where it happened to
  look, trusted a waiver that could waive itself, and failed a ref that was already
  correctly pinned.** Five defects, all found by running the checker against a real
  tree rather than against its own fixtures:
  1. `uses:` was matched as a substring anywhere on the line, so the prose
     `**Common errors and their causes:**` parsed as a step named `ca-uses:` and was
     reported as an unpinned ref. The key is now required at the start of the line
     (after optional indentation and a `- ` list marker).
  2. Only `.github/workflows` was scanned, and only `*.yml`/`*.yaml` within it. A list
     of places to look is only as complete as its author's memory; in the sibling
     `tamirs-superpowers` repo that omission hid 18 mutable refs in a scaffold
     templates directory while the checker printed "all action refs are SHA-pinned".
     The scan is now the whole tree — `*.yml`, `*.yaml`, `*.tmpl` and `*.md`, pruning
     `.git`, `node_modules` and `.venv`. Waivers are by `action-pin-ok:` comment,
     never by path. Coverage in this repo goes from 2 files to 28.
  3. With `.md` scanned, prose *explaining* that a movable tag is a movable tag became
     a finding. In Markdown only, fenced blocks are configuration and everything else
     is prose about configuration, so only fenced lines are considered.
  4. The waiver was the same substring match as defect 1 — the token was honoured
     anywhere on the line, so a ref carrying it waived itself and was never reported.
     `docker://ghcr.io/owner/action-pin-ok:v1` is the shape that does it: the docker
     `name:tag` syntax supplies the colon. Only the comment part, after the first
     `#`, can waive now.
  5. The `docker://` branch printed a finding unconditionally, before any digest
     handling — and every finding exits 1. So `docker://img@sha256:<64 hex>`, already
     immutably pinned, failed the check and was told to pin by digest. A gate whose
     own remedy does not clear it is what drives someone to add the path-shaped
     carve-out the header warns against. Docker refs now go through a real digest
     test (`@sha256:` plus exactly 64 lowercase hex); anything else is a movable tag
     and fails. The header said `docker://` was "reported, not failed" — never true,
     since a finding is a failure — and now states the digest rule instead.

  The four are order-dependent and ship as one commit. Widening the roots to `.md`
  before the key-anchored match is in place turns the gate red on prose — verified:
  fix 2 alone reports three findings from this changelog entry's own text.

  Three of the five sit in the code paths whose job is to make findings disappear —
  the waiver and the exemptions — which are under-tested by nature: a bug there is
  silent.

  The self-test gained a fixture per defect (unfenced prose, fenced block, a
  `causes:`-ending `run:` line, a `.yml.tmpl`, a docker ref carrying the waiver token,
  a digest-pinned docker ref, and a *truncated* digest `@sha256:abc123` — the last
  because a check for the literal `@sha256:` with no length or charset test passes
  everything else in the suite),
  and each was verified by reverting its fix and confirming the self-test goes red with
  a distinct message.

  It also gained an **end-to-end case for the scan root itself**. Every other
  assertion calls `scan()` directly, so nothing exercised the root the top level
  actually passes it: reverting `scan "."` to `scan ".github/workflows"` — the exact
  defect that hid 18 refs in the sibling repo — left the whole suite green. The
  coverage bug was invisible to the test written to catch coverage bugs. The script
  now re-invokes itself against a planted tree whose only unpinned ref sits outside
  `.github`, and requires exit 1 exactly: `bash`, because the script uses process
  substitution that POSIX `sh` cannot parse, and an exact code, because exit 2 is a
  usage error rather than a finding. `$0` is resolved before any `cd` for that
  re-invocation. `--help` also no
  longer prints a hardcoded line range that truncates as the header grows.

  No action ref in this repo was ever unpinned — the checker was broken, not the CI.

## [2.0.0] — 2026-09-08

### Added
- **Capability registry (`core/capabilities/platforms.json`).** A single source of truth
  for what this catalog actually does on each of its four targets, with a validation
  command behind every `native` claim. Surfaces the repo does not ship are recorded as
  unverified rather than asserted, and the 14 capabilities this catalog never exercises
  (hooks, MCP, statusline, subagents, and the rest) say so explicitly instead of
  describing the vendor product. The registry's supported-surface set is checked against
  `platform-targets.json`, so the two files can no longer disagree silently.
- **`core/capabilities/schema.json`** describing that registry's shape.
- **`skill-validate` CI job: `make validate-skills` now runs for real on every push
  and pull request.** The job installs `@anthropic-ai/claude-code` on the runner and
  calls `make validate-skills`, so a `SKILL.md` frontmatter error fails the build
  instead of passing silently through the local soft-skip. This closes the follow-up
  that `docs/agent-guidelines/testing.md` had been carrying since the target was added:
  the automation token had no `workflows` scope, so the job had to be added by hand.
  The duplicate `CI` job (which ran the same `make validate` + `make agent:check` as
  the `validate` job) was removed at the same time — the gate ran twice per push.
- **Claude apps gateway `userPluginMarketplacesEnabled`/`userPluginUploadsEnabled`
  documented (Claude Code 2.1.260).** New `desktop` policy keys let an org admin block
  end users from adding their own plugin marketplaces (or uploading local plugins) in
  Claude Desktop. Documented in the install guide's "Managed (enterprise) environments"
  section alongside the existing `strictKnownMarketplaces`/`allowedMarketplaces`
  guidance — an admin who sets `userPluginMarketplacesEnabled: false` blocks users from
  adding this catalog via Desktop's marketplace-add flow regardless of any allowlist.
- **`@synced`-plugin/managed-`enabledPlugins` marketplace-clone-fallback fix documented
  (Claude Code 2.1.261).** Before 2.1.261, a cloud session could discard a plugin
  already synced from claude.ai when managed settings force-enabled that same plugin
  via `enabledPlugins`, then fall back to cloning it from a marketplace — a fallback
  that could itself fail. Documented as an addendum to the install guide's existing
  "Plugins synced from claude.ai" section, which already covers the `name@synced` vs.
  `name@tamirs-marketplace` coexistence rule this fix touches. No managed
  `enabledPlugins` configuration exists for this personal catalog today.
- **`/reload-plugins` in headless sessions documented (Claude Code 2.1.260).**
  `/reload-plugins` now appears in the Claude Code Desktop and SDK command lists, not
  just interactive terminal sessions. Noted in the install guide's Update section
  alongside the existing "`/reload-plugins` does not re-fetch from GitHub" caveat, which
  applies the same way headlessly.
- **`claude plugin validate --json` adopted for skill validation (Claude Code
  2.1.259).** `make validate-skills` now runs `claude plugin validate --strict --json
  .agents/skills` piped through a new `scripts/report-skill-validation.py`, which
  turns the machine-readable report into a short pass/fail summary and carries the
  real pass/fail status as its exit code — same soft-skip behavior as before when the
  `claude` CLI isn't installed locally. Verified against both a clean pass and a
  deliberately broken scratch `SKILL.md` (correct `FAIL`, warning text, and exit 1).
  Documented in the install guide's "Skill frontmatter validation" section and in
  `AGENTS.md`/`docs/agent-guidelines/testing.md`.
- **Marketplace repo URL trailing-slash/dangling-`?`/`#` fix documented (Claude Code
  2.1.259).** A `github.com` marketplace URL pasted into `claude plugin marketplace
  add` with a trailing slash or a dangling `?`/`#` — exactly what a browser address
  bar produces — could previously derive an unusable `.git` clone URL. This catalog's
  own instructions always use the `Tamircohen28/tamirs-marketplace` shorthand (never
  affected), but the fix is documented for anyone who instead pastes the URL.
  Documented in the install guide's plugin-sources section and as a new
  Troubleshooting row.
- **MCP connection/OAuth log credential redaction documented (Claude Code 2.1.257).**
  Debug/error logs for MCP connections and OAuth now redact credentials carried in a
  server's URL or request headers. Noted alongside the existing `headersHelper`
  coverage in the install guide's plugin-sources section — this catalog's entries are
  all public `github` sources with no `headersHelper` in use today, so nothing in
  `.claude-plugin/marketplace.json` changes, but it hardens the exact mechanism already
  documented there for a future private/token-gated entry.
- **Marketplace-refresh-race plugin-skills fix documented (Claude Code 2.1.251).**
  Before 2.1.251, a background session could start with zero plugin skills loaded
  — and stay that way — if another Claude Code process was refreshing the plugin
  marketplace at the same moment. Directly relevant to anyone running multiple
  Claude Code sessions against plugins installed from this catalog. Documented as
  a new Troubleshooting row and in the install guide's new "2.1.248 – 2.1.251"
  section.
- **GitLab `--worktree --tmux` fetch fix documented (Claude Code 2.1.251).** A
  `gitlab.com`-origin worktree no longer tries a doomed GitHub-style fetch first;
  it fetches the GitLab ref directly. Documented alongside the existing GitLab
  marketplace/worktree guidance in the install guide's plugin-sources section.
- **MCP `headersHelper` OAuth-retry-on-401 fix documented (Claude Code 2.1.248).**
  A `headersHelper` that supplies the `Authorization` header is now re-run and the
  call retried on a 401 instead of falling into OAuth discovery — matching what
  this guide always documented `headersHelper` to do. Noted alongside the
  existing `headersHelper` coverage in the install guide's plugin-sources section.
- **Version-less marketplace plugin cache directory fix documented (Claude Code
  2.1.247).** Before 2.1.247, installing a marketplace plugin that has no `version`
  field — installing it into a **second scope** (for example project-scope after an
  earlier user-scope install, or the reverse) could delete the cache directory the
  first scope's install was using. This is directly relevant here: none of this
  catalog's three plugin entries declare a `version` field in
  `.claude-plugin/marketplace.json` (confirmed — `tamirs-superpowers`,
  `jose-claudinho`, and `headhunter` each carry only `name`/`source`/`description`),
  so every install from this catalog is exactly the version-less case the bug
  describes. Fixed in 2.1.247 — documented as a new Troubleshooting row and a note
  in the install guide's Install section for anyone still on an older CLI who
  installs the same catalog plugin in more than one scope.
- **`claude plugin update <name>` bare-name fix and install-error fix documented
  (Claude Code 2.1.246).** `claude plugin update` now works given just a plugin's bare
  name, not only the fully-qualified `name@marketplace` form — documented in the
  install guide's Update section. `claude plugin install <name>` also now reports a
  clear error instead of exiting silently when `~/.claude/plugins/known_marketplaces.json`
  is missing or corrupted — added as a new Troubleshooting row.
- **`managed` connector marker documented (Claude Code 2.1.243).** `/mcp` and
  `/plugins` now show a `managed` badge next to a connector whose authentication
  is centrally controlled by an organization. Documented in the install guide
  right alongside the `name@synced` note, since both are about how Claude Code
  labels a plugin's *auth/source* metadata, not about anything this catalog's
  `.claude-plugin/marketplace.json` needs to change — a plugin installed from
  here via `/plugin install <name>@tamirs-marketplace` is a plain marketplace
  install and doesn't acquire the `managed` label on that basis alone.
- **`name@synced` non-override guarantee documented (Claude Code 2.1.239).** Since
  2.1.239, a plugin synced from claude.ai into a cloud session shows up as
  `name@synced` and works with `claude plugin enable/disable name@synced` — and it
  never overrides a same-named plugin installed from a marketplace like this one.
  Documented in the install guide as reassurance that `tamirs-superpowers@tamirs-marketplace`
  (or any plugin from this catalog) coexists safely with a claude.ai-synced plugin of
  the same name rather than either silently replacing the other.
- **`headersHelper` for marketplace/catalog entries documented (Claude Code
  2.1.238).** A url-typed marketplace or a catalog/`archive`-source entry can now
  declare a `headersHelper` command that mints HTTP headers (e.g. a short-lived
  token) for the catalog fetch and same-origin archive downloads, run only at
  install/update with a `[y/N]` confirmation (or `-y`). Documented in the install
  guide's plugin-sources section as an available capability for a future
  private/token-gated entry — this catalog's `github`-source entries are all
  public, so `.claude-plugin/marketplace.json` itself needs no change. Also noted:
  since 2.1.238, an MCP server's own `headersHelper` (in a project `.mcp.json`, a
  plugin, or an agent file) requires trust-dialog acceptance and runs without
  inherited credential env vars.

- **`make validate-skills`: native skill frontmatter validation (Claude Code
  2.1.233).** 2.1.233 makes `claude plugin validate` check bare `.claude/skills`
  directories and report `SKILL.md` files whose frontmatter fails to parse. This
  new target runs `claude plugin validate --strict .agents/skills`, catching a
  frontmatter regression in this catalog's contributor skill
  (`run-plugins-catalog`) before it silently fails to load, instead of relying on
  manual review. It soft-skips if the `claude` CLI isn't installed locally
  (documented in `AGENTS.md` and `docs/agent-guidelines/testing.md`). **Not yet a
  CI job** — this automation's GitHub App token has no `workflows` scope, so it
  cannot push a `.github/workflows/*.yml` change; wiring `make validate-skills`
  into CI is a one-job follow-up for a human edit.

### Fixed
- **Codex version sync never ran.** `check-platform-targets.sh --sync` stripped only a
  bare leading `v` from the upstream tag, but Codex tags releases as `rust-v<semver>`,
  so the semver guard on the next line rejected every tag and the sync skipped Codex
  without reporting anything. `codex.latest_known` had been frozen at 0.147.0 while
  `.codex-version` said 0.153.4 — two sources of truth disagreeing with nothing
  comparing them. The prefix is now stripped with `sed -E 's/^(rust-)?v//'`.

- **Removed Cursor adoption commits that landed on the Claude Code nightly branch.**
  The rolling `claude-code-update` branch briefly carried the "Cursor 3.11
  (+2026-08-03) Team MCP + Customize" doc adoption and a follow-up install-index
  note, duplicating the separate `cursor-update` nightly PR and putting
  cursor-scoped files in a Claude Code-scoped PR; both are reverted here and live
  only in the cursor PR where they belong.

### Changed
- **BREAKING — the catalog is renamed from `tamirs-plugins` to `tamirs-marketplace`, and the repo from `Tamircohen28/plugins` to `Tamircohen28/tamirs-marketplace`.** The old repo URL still resolves via GitHub's redirect, but the marketplace *identifier* changed, so plugin selectors (`<plugin>@tamirs-plugins`), the local cache path (`~/.claude/plugins/cache/tamirs-plugins/`), and any glob built on that path no longer match. Existing installs must migrate:

  ```
  /plugin marketplace remove tamirs-plugins
  /plugin marketplace add Tamircohen28/tamirs-marketplace
  /plugin install tamirs-superpowers@tamirs-marketplace
  ```

  Consumers that hardcode the cache path — notably `tamirs-superpowers`' statusline and Pushover hooks — are updated in that repo's matching release. The rename makes the name state what the repo is: a marketplace catalog, not a pile of plugins.
- **Vendored standards contract synced 1.3.0 -> 1.7.0.** The vendored copy had drifted
  four minor versions behind canonical and was reporting two findings that no longer
  exist: `S4-03` is retired upstream, and `S4-06` read the legacy branch-protection
  endpoint while hardcoding a required check literally named `CI`. This repo is governed
  by rulesets, so that endpoint 404s and the gate reported "missing required CI status
  check" against a branch that in fact requires four. Both were false positives from the
  stale copy. `check-readme-branding.sh` is now vendored alongside the rest.
- **Codex revalidated to 0.153.4** (from 0.147.0) across `platform-targets.json`, its
  human mirror, the README badge and table, and the Codex install guide. Reviewed every
  release from 0.148.0 through 0.153.4 for plugin/marketplace changes: 0.153.0 added
  remote-marketplace support to the `codex plugin` CLI (#42150) and Git-marketplace
  upgrades from merged configuration (#42149), and #41953's marketplace source policy
  binds only OpenAI-curated plugins. The portable `.agents/plugins/marketplace.json`
  shape is unchanged, so the delta widens how this catalog can be consumed rather than
  narrowing it. `verification_method` now states plainly that Codex is validated
  documentarily, because the Codex CLI is not installed on the review machine.
- **README banner redesigned** from a wordmark on a rectangle into the catalog's actual
  motif: one hub node fanning along four connectors into four target nodes, each
  connector coloured to match the target it feeds. Emoji artwork is gone (it rendered as
  tofu wherever the font was missing), and the SVG now carries a `<title>`/`<desc>`.
- **README badge anchors collapsed onto single lines** — a newline inside an `<a>`
  wrapping a badge `<img>` renders as an underlined gap between badges.
- **OpenCode revalidated against 1.18.29** (was 1.18.11), which unblocks
  `make repo-standards-gate` — the strict `--assert-current` step had been failing on a
  stale OpenCode target. Verified by the method the target itself documents:
  `opencode --version` reported `1.18.29`, and `opencode debug skill` with `skills.paths`
  pointed at `.agents/skills` resolved `run-plugins-catalog` to its `SKILL.md`. The
  1.18.12 → 1.18.29 release notes contain one skills entry (a docs path fix, #42337) and
  no marketplace/plugin-manifest concept, so both OpenCode capability gaps stand.
- **`skills.urls` documented as *not* catalog support.** OpenCode's config schema exposes
  `skills.urls` for fetching skills from a `.well-known/skills/` endpoint; it serves
  individual skills rather than a plugin manifest, so it does not close the marketplace
  gap. Noted in the OpenCode install guide so it is not misread as catalog support.
- **Cursor install guide: fixed a broken `.cursor-version` link and a stale date.** The
  link resolved to `docs/.cursor-version` (one `../` short of the repo root), and the
  "changelog covered through" date still said 2026-08-27 while `.cursor-version` had
  already advanced to 2026-09-02.
- **Cursor 3.11 (+2026-09-02):** advance desktop/`validated_against` **3.18.9** (already pending on this rolling PR) and `changelog_date` **2026-08-27 → 2026-09-02**. Document Cursor **Self-Hosted Machines** / Team Pools / partner sandboxes / computer use, distinct from GitHub Actions self-hosted runners. Cursor-only.
- **Platform target: Claude Code `validated_against` and `latest_known` both
  2.1.263** (from 2.1.259), real direct CLI check — `claude --version` on this run's
  runner reports `2.1.263 (Claude Code)`, continuing the run of live-CLI validation
  since 2.1.257. Covers the 2.1.260 → 2.1.263 delta. 2.1.263 is fix-only with no
  itemized changelog entries — reviewed, nothing to adopt, matching the
  2.1.226/.../2.1.258 fix-only precedent. Adopted/documented above under Added: the
  gateway `userPluginMarketplacesEnabled`/`userPluginUploadsEnabled` policy keys
  (2.1.260), the `@synced`/`enabledPlugins` marketplace-clone-fallback fix (2.1.261),
  and `/reload-plugins`'s headless availability (2.1.260). Reviewed and not applicable,
  checked directly rather than assumed: `/skill-doctor` (2.1.261) — a runtime tool for
  pruning unused *loaded* skills in a live session, a different problem from `make
  validate-skills`'s static `SKILL.md` frontmatter check, so it doesn't fold into that
  target; `bashOutputMaxChars`/`taskOutputMaxChars` and
  `--append-subagent-system-prompt-file` (2.1.261) — this repo's `check-*.sh` scripts
  and `report-skill-validation.py` produce small, bounded output well under any default
  limit, and no script here invokes `claude` with a subagent system prompt; the
  reverted 2.1.259 `Read()`-deny-rule-on-Bash-args change (2.1.260) — this repo
  documents no `Read(...)`/`Edit(...)` permission-rule examples anywhere, checked via
  `grep`; the "marketplace entry path does not stay inside the marketplace directory"
  fix for a **URL-typed** marketplace stored as a directory by a host app (2.1.260) —
  this catalog is always added as a `github` shorthand
  (`Tamircohen28/tamirs-marketplace`), never a raw URL-typed marketplace source;
  model switching staying blocked after a plugin hook load failure, and separately
  after an organization-managed plugin's marketplace failed to load (both 2.1.260) —
  no hooks and no managed-org marketplace configured for this personal catalog; and
  managed `skillOverrides`-alias / `Skill(name)`-deny-rule-on-nested-skill fixes
  (2.1.260) — this catalog's own skill lives at the bare path
  `.agents/skills/run-plugins-catalog`, not behind a plugin-bundled `<dir>:name` alias,
  so neither bug ever applied here. Everything else in the 2.1.260/2.1.261 delta
  (`/diff` panel, `/cost` cache-miss cause, `/advisor` text form,
  `oidc.scope_on_refresh`, and a long run of terminal/Remote-Control/VSCode/Bedrock/
  Vertex/model-picker fixes) is host/session/UI-side with zero marketplace-manifest,
  plugin-source, or skill-loading surface. `claude plugin validate --strict --json
  .agents/skills` (via `scripts/report-skill-validation.py`) and a full `make validate`
  (regenerate + validate manifests, `make agent:check`, 3 plugins in sync, no drift)
  both passed clean against the live 2.1.263 CLI.
- **Platform target: Claude Code `validated_against` and `latest_known` both
  2.1.259** (from `validated_against` 2.1.257 / `latest_known` 2.1.258), real direct
  CLI check — `claude --version` on this run's runner reports `2.1.259 (Claude
  Code)`, the first live CLI available since 2.1.257, closing the changelog-only gap
  left after 2.1.258. No divergence this run: both fields land on 2.1.259 together.
  `claude plugin validate --strict --json .agents/skills` (via the new
  `scripts/report-skill-validation.py`) and a full `make validate` both passed clean
  against the live 2.1.259 CLI. Two 2.1.259 changelog items are catalog-relevant —
  `claude plugin validate --json` (adopted, see Added above) and the marketplace URL
  trailing-slash/dangling-`?`/`#` fix (documented, see Added above) — both checked
  directly. Everything else in 2.1.259 (`managedMcpServers`, `--permission-prompts
  none`, `glab mr` recognition, and a run of host/session/UI-side bug fixes) is
  reviewed and confirmed to touch nothing this catalog's manifests, skills, or
  install flow rely on. The prior 2.1.258 changelog (two host/session-side bug
  fixes, no catalog surface) and the 2.1.252 → 2.1.257 review (documented below)
  remain unchanged by this run's confirmation.
- **Platform target: Claude Code `latest_known` 2.1.258** (from 2.1.257;
  `validated_against` stays 2.1.257 — this run's live `claude --version` still reports
  2.1.257, so the bump advances only the changelog-and-npm-reviewed figure rather than
  claiming a validation that didn't happen, matching the earlier 2.1.235→2.1.236
  divergence). npm's `latest` dist-tag for `@anthropic-ai/claude-code` reports 2.1.258
  (2.1.259 already visible as `next`). The published 2.1.258 changelog has exactly two
  entries, both reviewed directly: a macOS 12 (Monterey) launch-regression fix
  (introduced in 2.1.255) and a fix for remote/scheduled sessions failing with "user
  messages must have non-empty content" after a re-sent permission approval couldn't be
  applied. Both are host/session-side bug fixes with zero marketplace-manifest,
  plugin-source, or skill-loading surface — no new install-guide section content beyond
  a short "Claude Code 2.1.258" summary, and no `features_adopted` entry.
- **Platform target: Claude Code 2.1.257 — `validated_against` and `latest_known`
  both 2.1.257**, real direct CLI check for the fifth run in a row (`claude
  --version` on this run's runner reports 2.1.257). `claude plugin validate
  --strict .agents/skills` and a full `make validate` (regenerate + validate
  manifests, 3 plugins in sync, no drift) both passed clean against the live
  2.1.257 CLI. 2.1.253–2.1.256 do not exist as public releases, so the reviewed
  delta is 2.1.252 → 2.1.257 in full, reviewed line-by-line against the catalog
  surface. Two items had any catalog-adjacent surface at all, checked directly
  rather than assumed: the **plugin symlink component-path rejection** (2.1.257)
  — a broadening of 2.1.251's commands-only path-traversal check to also cover a
  plugin's declared agent, skill, and hooks paths when any of them is a symlink
  escaping the plugin directory; checked directly against
  `.claude-plugin/marketplace.json` and the generated manifests, none of this
  catalog's three plugin entries declare a `commands`, `agents`, `skills`, or
  `hooks` field, and `find . -type l` confirms this repository has no symlinks
  anywhere — not applicable on both counts (see Added, above, for the sibling
  headersHelper log-redaction item). Everything else in 2.1.257 (Claude Fable
  5.1, `timeFormat`/`timeZone` settings, the auto-mode Containment Escape rule,
  `CLAUDE_CODE_SUBAGENT_MODEL_FORCE`, `/effort s`, the stale-sandbox-mask
  `/doctor` warning, the auto-mode outside-working-directory read prompt, gateway
  `/model` picker descriptions, and the long list of host/session/Remote-Control/
  Bedrock-Vertex-Foundry/VS-Code bug fixes and improvements) is host/CLI/editor-
  side with no marketplace-manifest surface. No new `features_adopted` entry —
  nothing catalog-relevant to adopt beyond the two documentation updates above.
- **Platform target: Claude Code 2.1.252 — `validated_against` and `latest_known`
  both 2.1.252**, real direct CLI check for the fourth run in a row (`claude
  --version` on this run's runner reports 2.1.252). `claude plugin validate
  --strict .agents/skills` and a full `make validate` (regenerate + validate
  manifests, 3 plugins in sync, no drift) both passed clean against the live
  2.1.252 CLI. The 2.1.252 changelog delta — four bug fixes, no Added/Improved/
  Changed entries — was reviewed line-by-line against the catalog surface and
  found to have **zero marketplace-manifest impact**: the Bash "task output swap
  refused (tasks dir moved or linked)" fix (macOS Bash-tool internals), the
  "always allow" not saving in a project with no `.claude/settings.local.json`
  yet (host permission-settings persistence), the Remote Control stalling fix for
  Claude Desktop/VS Code-hosted sessions, and the background-task-notification
  API-request-size-limit fix are all host/CLI-side with no plugin, marketplace,
  or skill-loading surface. Re-confirmed still not applicable: the 2.1.251
  plugin-command path-traversal rejection — checked again directly against
  `.claude-plugin/marketplace.json`, none of this catalog's three plugin entries
  declare a `commands` field. No new Troubleshooting rows or install-guide
  sections were needed for this delta.
- **Platform target: Claude Code 2.1.251 — `validated_against` and `latest_known`
  both 2.1.251**, real direct CLI check for the third run in a row (`claude
  --version` on this run's runner reports 2.1.251). `claude plugin validate
  --strict .agents/skills` and a full `make validate` (regenerate + validate
  manifests, 3 plugins in sync, no drift) both passed clean against the live
  2.1.251 CLI. The 2.1.248 → 2.1.251 changelog delta (2.1.249/2.1.250 published no
  changelog specifics beyond "bug fixes and reliability improvements") was
  reviewed line-by-line against the catalog surface. Three items are directly
  about marketplace/catalog/worktree behavior and got a real check against this
  repo, not a rubber stamp: **plugin-command path-traversal rejection** (2.1.251)
  — checked directly against `.claude-plugin/marketplace.json`, none of this
  catalog's three plugin entries declare a `commands` field, so not applicable;
  the **marketplace-refresh-race plugin-skills fix** (2.1.251) — catalog-facing,
  see Added above; and the **GitLab `--worktree --tmux` fetch fix** (2.1.251) —
  see Added above. Also checked: the 2.1.248 MCP `headersHelper` OAuth-retry fix
  (see Added above) and 2.1.248's `experimental.cacheTtl` agent-frontmatter
  setting — this catalog ships no agent definitions of its own, only the
  `run-plugins-catalog` contributor skill. Everything else in
  2.1.248–2.1.251 (`--restricted` mode, `PreModelSwitch`/`PostModelSwitch` hooks,
  live subagent tool-call streaming to Remote Control, the `/usage` spend-limit
  bar and `/cost` prompt-cache line, `claude --help` subcommands, symlink/Grep-
  Glob-deny-rule/Workflow-`scriptPath` security fixes with no plugin-loading
  surface, self-hosted-runner and `claude agents` UI/reliability fixes,
  cross-session messaging on Bedrock/Vertex/Foundry, Remote Control and
  cloud-session fixes, and analytics/gateway/sandbox-settings changes) is
  host/CLI/session-side with no marketplace-manifest surface. `claude
  plugin validate --strict .agents/skills` and `make validate` both passed clean
  against the live 2.1.251 CLI.
- **Platform target: Claude Code 2.1.247 — `validated_against` and `latest_known`
  both 2.1.247**, real direct CLI check for the second run in a row (`claude
  --version` on this run's runner reports 2.1.247). `claude plugin validate --strict
  .agents/skills` and a full `make validate` (regenerate + validate manifests, 3
  plugins in sync, no drift) both passed clean against the live 2.1.247 CLI. The
  2.1.247 changelog delta was reviewed line-by-line against the catalog surface.
  Two items are directly about marketplace/catalog behavior and got a real check
  against this repo, not a rubber stamp: the **version-less plugin cache directory
  fix** — catalog-facing, see Added above, since all three of this catalog's plugin
  entries omit `version`; and **marketplace hardening (control/invisible character
  rejection, escape-safe text)** — checked directly against every plugin `name` and
  `description` string in all three manifests with a Unicode category scan (category
  `C*`, i.e. control/format/surrogate/private-use/unassigned) — **zero hits**, so
  this catalog's entries were already clean and the new host-side rejection changes
  nothing here. Also checked: the `/claude-api` skill Admin API coverage and the new
  `/claude-api cost-optimize` subcommand — this catalog ships no `claude-api` skill
  and no Python/Anthropic-SDK code of its own (unlike a repo that ships plugin
  source), so not applicable, matching the same non-applicability already
  established for sibling catalog-only repos. Everything else in 2.1.247 (the
  `SendFeedback` tool, `spinnerTipsOverride`/`tipsFile` tip rotation, the Bash
  permission-prompt auto-mode tip, arrow-key/history-search input fixes, sub-agent
  model-404 fallback-chain fix, hook/background-agent error-output overflow fix,
  non-Latin Ctrl-shortcut and split mouse-report fixes, Bash sandbox dotfile-symlink
  fix, `/terminal-setup` Zed keymap merge fix, `/rename` silent-confirm fix,
  `/compact`/"Summarize from here" system-prompt fix, background-session
  "opening…" and unbounded-memory-growth fixes, `/install-github-app` SSH messaging,
  background-session shell-logging fix, Remote Control diff reporting, self-hosted
  runner status timing, first-run managed-gateway connectivity fix, cloud-session
  permission-mode display and container-restart fixes, Bedrock/Vertex/Foundry
  MCP-failure messaging, Sonnet 5's full-1M auto-compact window, cross-session
  peer-message collapse, terminal hyperlink/control-character rendering, the PR-badge
  refresh-skip, and the analytics/gateway/sign-in changes) is host/CLI/session-side
  with no marketplace-manifest surface.
- **Platform target: Claude Code 2.1.246 — `validated_against` and `latest_known`
  equal again** (from `validated_against` 2.1.241 / `latest_known` 2.1.245). A live
  `claude` CLI was available this run and reports 2.1.246, so this is a real direct
  validation, not a changelog-only bump — closing the gap the previous two runs left
  open. `claude plugin validate --strict .agents/skills` and a full `make validate`
  (regenerate + validate manifests) both passed clean against the live 2.1.246 CLI.
  The 2.1.246 delta was reviewed against the catalog surface: the plugin-update
  bare-name fix and the marketplace-install error fix (see Added, above); a plugin.json
  UTF-8 BOM install-breaking bug, checked directly — no manifest in this repo carries a
  BOM (`.claude-plugin/marketplace.json`, `.cursor-plugin/marketplace.json`,
  `.agents/plugins/marketplace.json` all start with a bare `{`), and this catalog ships
  no `plugin.json` of its own; a `/reload-plugins` fix for a plugin's `skills/*/SKILL.md`
  layout, checked — this catalog's own skill lives in a bare `.agents/skills` directory,
  not a plugin's `skills/` tree, so unaffected; a skill-frontmatter `<plugin>:`
  name-doubling fix, checked — this catalog's skill frontmatter carries no plugin-name
  prefix, so unaffected. Everything else in 2.1.246 (an Auto mode `/permissions` tab, a
  plugin-cache duplicate-SHA-directory fix, hook-error `${CLAUDE_PLUGIN_ROOT}`
  resolution, an MCP `requiresUserInteraction` permission-prompt fix, subagent
  partial-output-on-`maxTurns`, deferred managed-settings consent prompts, and OTel
  `plugin_id_hash`/`enabled_via` changes) is host/CLI-side with no marketplace-manifest
  surface.
- **Platform target: Claude Code `latest_known` 2.1.245** (from 2.1.241; `validated_against`
  stays 2.1.241 — this run had no live CLI to re-check against, so it advances only the
  changelog-reviewed figure rather than claiming a validation that didn't happen). The
  2.1.242–2.1.245 delta was reviewed against the catalog surface: 2.1.245 (a Linux
  glibc 2.44 startup crash fix, host binary, no catalog impact), 2.1.244/2.1.242 (no
  separately documented changes), and 2.1.243 (the `managed` connector marker — see
  Added, above; a plugin-dependency-with-`marketplace`-field resolution fix scoped to
  dev-time `--plugin-dir` loading, which doesn't affect this catalog's normal install
  path even though `allowCrossMarketplaceDependenciesOn` uses that dependency
  mechanism; a `/reload-plugins` LSP-tool fix, not applicable — no plugin here ships
  an LSP integration). `claude plugin validate --strict .agents/skills` last passed
  clean against the live 2.1.241 CLI on 2026-08-23; not re-run this cycle.
- **Platform target: Claude Code 2.1.241** (from 2.1.238), verified directly from
  `claude --version` on the maintainer machine rather than changelog review alone.
  The 2.1.239 (`name@synced` plugin naming and non-override guarantee, Windows
  cross-session messaging) and 2.1.240/2.1.241 (bug fixes and reliability
  improvements, no changelog specifics) deltas were reviewed against the catalog
  surface. Only 2.1.239's `name@synced` guarantee is catalog-facing (see Added,
  above). `claude plugin validate --strict .agents/skills` re-ran clean on 2.1.241.
- **Platform target: Claude Code 2.1.238** (from 2.1.235, closing the 2.1.236 gap
  opened last run). `validated_against` and `latest_known` are equal again. The
  2.1.236 (`ANTHROPIC_DEFAULT_MODEL`, `notify_when_idle` for cross-session
  `SendMessage`, macOS sandbox wildcard-deny precedence fixes), 2.1.237 (built-in
  Concise output style, LLM-gateway prompt-cache fix) and 2.1.238
  (`keybindingFlavor`, marketplace/catalog `headersHelper`, output-style
  mid-session drift fix, stdio MCP `server/discover`-before-`initialize` fix,
  `claude mcp list`/`get` disabled-server display) deltas were all reviewed
  against the catalog surface. Only `headersHelper` is catalog-facing (see Added,
  above); everything else is editor/host/session-side and touches nothing this
  catalog documents or ships. The `known_marketplaces.json` startup-race fix that
  2.1.238's notes mention was already documented here under 2.1.232, where it
  first shipped — no new entry needed.
- **Platform target: Claude Code 2.1.235** (from 2.1.234). Docs-only bump. The 2.1.235
  delta reviewed against the catalog surface: `.claude-plugin/marketplace.json` stays
  valid as `github` sources, no schema change, nothing removed is relied on, and no
  marketplace-facing behavior changed. The full delta — the opt-in `spellcheck` setting,
  improved permission dialogs and context-limit error messages, Vim mode preserving
  NORMAL mode/cursor position across transcript toggles, and `claude rc` enterprise-gateway
  availability checks for Remote Control, plus the accompanying bug fixes (prompt-cache
  invalidation, nested markdown lists, Shift+Tab permission prompts, notebook approval
  dialogs, slash-command HTML entities, task-list collapse state, cloud session
  memory/CPU) — is editor/host-side and touches nothing this catalog documents or ships.
  `npm` already publishes **2.1.236**, but its changelog entry isn't live yet, so
  `latest_known` is bumped to 2.1.236 while `validated_against` holds at 2.1.235 until
  a future nightly run can read the 2.1.236 delta.
- **Platform target: Claude Code 2.1.234** (from 2.1.233). Docs-only bump. The 2.1.234
  delta reviewed against the catalog surface: `.claude-plugin/marketplace.json` stays
  valid as `github` sources, no schema change, nothing removed is relied on, and no
  marketplace-facing behavior changed. One entry extends documentation already in the
  install guide: the **GitLab MR footer/statusline badge** — an open GitLab MR for the
  current branch now also shows as a badge in the footer/statusline, alongside the
  2.1.233 `--worktree`/`claude agents` MR support already documented. The rest of the
  delta (`CLAUDE_CODE_PROJECT_DIR_NAME`, `selection:clear` keybinding, auto-continue on
  usage-limit reset, account-email-only identification, Windows NT-namespace path-read
  hardening, Remote Control cross-session/org-switch sync, claude-api skill context
  reduction, `/permissions`/`/add-dir` usable mid-turn, `/goal` improvements, removal of
  the "Default teammate model" setting, and background-task notifications moving to
  system-reminders) is host/session-side and touches nothing this catalog documents or
  ships.

- **Cursor 3.11 (+2026-08-27):** advance desktop/`validated_against` **3.16.29 → 3.18.9** and `changelog_date` **2026-08-19 → 2026-08-27**. Document Cloud Agent **Start from scratch**, Origin **Create repo**, **browser preview**, and optional **Vercel publish**. Cursor-only.
- **Cursor 3.11 (+2026-08-19) / desktop 3.16.29:** cumulative rolling window from **3.16.17 → 3.16.29** and changelog **2026-08-17 → 2026-08-19**. Adopt cloud-agent **Subscriptions**, **Custom Modes** (skill → mode via ⌥⏎), **subagents on isolated VMs**, Agent Window **`/goal`** (+ CreateGoal/UpdateGoal), and **non-interruptive steering**. Keep Origin CLI/integrations docs. Cursor-only pins; other platform nightlies untouched.
- **Docs: generalized the internal-references guardrails.** The four places that
  named a specific former employer — the `AGENTS.md` off-limits list,
  `docs/agent-guidelines/security.md`, the contributor requirements in
  `docs/CONTRIBUTING.md`, and the plugin-request checkbox in
  `.github/ISSUE_TEMPLATE/feature_request.yml` — now say `employer-internal`
  instead. The rules themselves are unchanged: no internal URLs, registries,
  credentials, or proprietary IP in this personal, public catalog.
- **Platform target: Claude Code 2.1.233** (from 2.1.232). Docs-only bump plus the
  `make validate-skills` addition above. The 2.1.233 delta reviewed against the catalog surface:
  `.claude-plugin/marketplace.json` stays valid as `github` sources, no schema
  change, nothing removed is relied on. Two entries are documented: the skill
  frontmatter validation described above, and **GitLab merge-request URL support**
  for `--worktree` and the `claude agents` view (MRs display as `!N`) — noted in
  the install guide's plugin-sources section as orthogonal to marketplace installs
  but relevant to anyone working against a GitLab mirror of a plugin repo. Also
  reviewed, host-side with no catalog-facing change: the bundled-skill-alias fix
  for `/checkup` and `/review` reporting "Unknown command" when shadowed by a
  same-named user/project skill (this catalog's plugins don't ship skills named
  `checkup` or `review`, so nothing here was affected, but it's noted in
  troubleshooting for completeness).
- **Platform target: Claude Code 2.1.232** (from 2.1.231). Docs-only bump. The
  2.1.232 delta reviewed against the catalog surface:
  `.claude-plugin/marketplace.json` stays valid as `github` sources, no schema
  change, nothing removed is relied on. Three entries are marketplace-facing and
  are now documented in the Claude Code install guide: **`/plugin install
  plugin@marketplace` refreshes the marketplace first** (troubleshooting now
  gives the version-scoped story: refresh-first on 2.1.232+, refresh-and-retry
  on 2.1.221–2.1.231, manual `marketplace update` before that); **settings
  aliases** — `additionalMarketplaces` / `allowedMarketplaces` accepted as
  friendlier names for `extraKnownMarketplaces` / `strictKnownMarketplaces`
  (managed-environments section shows both spellings, keeping the old names for
  configs that must run on older versions), plus the url-typed
  `blockedMarketplaces` entry now blocking a bare repo URL even when classified
  as a git clone; and **GitLab marketplace sources** — bare `gitlab.com` repo
  URLs (including nested subgroups) clone like `github.com` URLs, noted in the
  plugin-sources section for anyone mirroring this catalog into a GitLab group
  (the catalog itself stays on GitHub). Also now in troubleshooting: the
  2.1.232 fix for a startup race that could silently unregister a marketplace
  via concurrent `known_marketplaces.json` writes. The rest of the delta
  (session naming and `@`-mentions, subagent forking, GitLab token redaction,
  Remote Control and gateway fixes, sandbox `ripgrep` scoping) is host-side and
  touches nothing this catalog documents.
- **Platform target: Claude Code 2.1.231** (from 2.1.228). Docs-only bump. The
  2.1.229 + 2.1.231 delta (no 2.1.230 entry was published) reviewed against the
  catalog surface: `.claude-plugin/marketplace.json` stays valid as `github`
  sources, no schema change, nothing removed is relied on. One entry is
  marketplace-facing and is now documented: **plugin marketplace `command` sources
  (2.1.229)** — a local command prints the plugin directory, re-resolved at each
  session start and applied without a restart, with `mode: "link"` using the
  directory in place. The install guide's plugin-sources section now covers all
  three source types (git, archive 2.1.224+, command 2.1.229+) and points plugin
  developers at command-source link installs instead of hand-editing the plugin
  cache; the catalog's own entries deliberately stay `github` sources, since a
  published catalog must resolve on machines that don't have the plugins checked
  out. Also reviewed, host-side with no catalog change: both releases' MCP OAuth
  redirect-URI fixes, the `/install-github-app` review-workflow fix (this repo
  uses plain CI, not the generated review workflow), marketplace-unrelated crash
  and rendering fixes, and the `/commit-push-pr` auto-approval tightening.
- **Platform target: Claude Code 2.1.228** (from 2.1.226). Docs-only bump. The
  2.1.227 + 2.1.228 delta reviewed against the catalog surface:
  `.claude-plugin/marketplace.json` stays valid, no plugin renames needed, and
  nothing removed is relied on. One entry is marketplace-facing and now documented
  in the Claude Code install guide's managed-environments section: **2.1.228 makes
  marketplace entries merge as whole entries across settings tiers** — previously a
  marketplace redefined in a higher-precedence settings file could inherit another
  tier's custom headers. Also relevant to plugin authors working out of this
  catalog: 2.1.228's background plugin-cache cleanup no longer deletes a plugin's
  cache when its only version is a symlinked development checkout. The rest of the
  delta (self-hosted-runner, Remote Control, and cross-session-messaging fixes, a
  Write-tool rule change for newer models, slash-command menu polish) is host-side
  and touches nothing this catalog documents.
- **Cursor Origin + Builds default (2026-08-17).** Documented [Origin](https://cursor.com/docs/origin) (early-beta Cursor git forge; GitHub remains canonical for this catalog / `Tamircohen28/plugins` redirect) and flipped Cloud Agent Builds language to **now default**. Cursor-only pin bump: `changelog_date` **2026-08-13 → 2026-08-17**; desktop **3.16.17** / feature **3.11** unchanged.
- **Cursor Grok 4.6 + Builds T-1 readiness (2026-08-16).** Install guide documents Grok 4.6 and a T-1 Builds checklist before **2026-08-17**. Cursor-only pins stay **3.16.17** / **3.11** / **2026-08-13**.
- **Cursor desktop 3.16.17 + Builds skipped/staleness docs.** Desktop/`validated_against` pin **3.15.19 → 3.16.17**; install guide documents Builds Skipped checks, 24h staleness default, and install/start/terminals. Feature/date pins stay **3.11** / **2026-08-13**.
- **Cursor Builds Aug-17 readiness + CLI steer/`/goal`.** Install guide documents enable-Builds-now (default **2026-08-17**), team/environment secrets for Builds, CLI steer-while-running, and durable `/goal`. Cursor-only pins stay **3.16.17** / **3.11** / **2026-08-13**.
- **Cursor CLI Aug 11 advancement.** Install guide documents CLI sticky skills and that installed-plugin hooks execute in Cursor CLI once catalogued plugins ship Cursor-native hooks. `cli_changelog_date: 2026-08-11` in `.cursor-version`.
- **Cursor changelog through 2026-08-13 (Cloud Agent Builds).** `.cursor-version` / cursor-only `platform-targets.json` fields keep desktop **3.16.17** + feature **3.11** and advance `changelog_date` to **2026-08-13**. Install guide documents Cloud Agent Builds.
- **Cursor desktop pin → 3.16.17.** `.cursor-version`, cursor fields in `platform-targets.json`, README badge, and install docs track desktop **3.16.17**. Changelog feature coverage remains **3.11** / **2026-08-03**.
- **Cursor docs: `workspaceOpen` + Agent Plugins standard.** Install guide documents the `workspaceOpen` hook and Agent Plugins open-standard support.

## [1.3.0] — 2026-08-03

### Added
- **OpenCode as a fourth supported target.** The four targets this catalog and every plugin in it support are now **Claude Code, Cursor, Codex, and OpenCode**, recorded as `supported_targets` in `platform-targets.json`. OpenCode has no plugin marketplace and no plugin manifest format, so this catalog **cannot** be installed there — each plugin repo is installed directly and OpenCode discovers its skills natively via the `opencode.json` each one ships. Tracked under `targets.opencode.capability_gaps` rather than left implicit.
- **`docs/user/install/` — a detailed guide per target** (`claude-code.md`, `cursor.md`, `codex.md`, `opencode.md`, plus an index). Each has a validated-against/minimum header, prerequisites, install methods, what you get, verification, update, uninstall, and a troubleshooting table.
- `platform-targets.json` schema 1 → 2: `supported_targets` makes the enforced target list data-driven, plus `supported_min_source`, `verified_on`, `verification_method`, `install_doc`, and `capabilities` per target. `scripts/check-platform-targets.sh` reads that list (with a legacy three-target fallback), so adding a fifth target needs no script change.
- `--sync` now refreshes `latest_known` from npm for Claude Code (`@anthropic-ai/claude-code`) and OpenCode (`opencode-ai`), alongside the existing Codex GitHub-releases lookup. Cursor has no public version endpoint and stays manual.
- **Docs: plugin discovery via newer Claude Code CLI/UI (2.1.157–2.1.172).** Quick-start now points at the `/plugin` marketplace search bar, `claude plugin list --enabled/--disabled` filters for the verify step, and the Installed tab's Skills section.
- **Docs: `pluginSuggestionMarketplaces` for teams (2.1.152).** Concepts explains that org admins can allowlist `tamirs-marketplace` so Claude Code surfaces its plugins as context-aware suggestions inside the organization.

### Fixed
- **The Codex install commands in the README, quick-start, and concepts could never have worked.** They documented `codex plugin install <name> --source plugins`; Codex 0.146.0 has no `install` subcommand and no `--source` flag. Verified against `codex plugin add --help`. Corrected everywhere to `codex plugin add <name>@tamirs-marketplace` and `codex plugin list --marketplace tamirs-marketplace`.
- **Removed the dead `production-master` catalog entry.** It pointed at `ProductionMasterAI/production-master-intel`, which 404s. `codex plugin add production-master@tamirs-marketplace` failed with `remote: Repository not found` — the entry listed cleanly and then broke at clone time, which is the worst way for it to fail.
- **Cursor's version floor was fiction.** `0.45.0` predates Cursor's plugin system entirely, so a host at that version could never have imported a team marketplace. Cursor's docs state no minimum for plugins, so the floor is now the version actually validated on (3.14.7).
- Stale `tamirs-superpowers` description — "17 bundled skills" → **26**, in the canonical manifest (and therefore both generated manifests), README, and concepts.

### Changed
- Marketplace version bumped to `1.3.0`.
- Platform targets validated against **Claude Code 2.1.220, Cursor 3.14.7, Codex 0.146.0, OpenCode 1.18.11** — every one read from the CLI itself. Codex moved from `validated_against: 0.40.0` to 0.146.0; `supported_min` stays 0.40.0. Reviewed the Claude Code 2.0.0 → 2.1.220 changelog for marketplace-facing changes: `marketplace.json` stays valid, no renamed plugins (so the 2.1.191 `renames` map is not needed), and no reliance on removed features. `supported_min` stays 2.0.0.
- `AGENTS.md` now names the four targets and requires verifying that a new entry's source repo actually resolves before adding it.

## [1.2.0] — 2026-07-10

### Added
- `docs/engineering/build-and-release/platform-targets.json` and `platform-targets.md`
- `docs/engineering/build-and-release/versioning.md`
- `docs/agent-guidelines/platform-equivalence.md` (catalog vs plugin capabilities)
- `make install`, `make update`, `make uninstall` contributor lifecycle targets
- `make repo-standards-gate`, `assert-contract`, and vendored contract check scripts
- `.agents/skills/run-plugins-catalog/` contributor skill stub
- `.codex/config.toml` stub for Codex contributors
- README author + version badges; platform-target pinned AI badges
- `production-master` row in README plugin table
- Dedicated `CI` job as required branch-protection status check

### Changed
- Marketplace version bumped to `1.2.0`
- `make agent:check` now includes feature-equivalence and platform-targets checks

---

## [1.1.0] — 2026-06-26

### Added
- Codex marketplace manifest at `.agents/plugins/marketplace.json`
- Cursor team marketplace manifest at `.cursor-plugin/marketplace.json`
- `scripts/generate-marketplaces.py` and `scripts/validate-marketplaces.py`
- `make generate` and `make validate` targets
- Multi-platform install instructions for Claude Code, Codex, and Cursor

### Changed
- CI validates all three marketplace manifests and fails on generator drift
- Release workflow regenerates Codex and Cursor manifests when bumping version
- Banner SVG: correct repo name (`plugins-catalog` → `plugins`) and replace hardcoded plugin list with platform description

<!-- Only tagged releases get compare links; v1.2.0 and v1.1.0 predate tagging. -->
[Unreleased]: https://github.com/Tamircohen28/tamirs-marketplace/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/Tamircohen28/tamirs-marketplace/compare/v1.3.0...v2.0.0
[1.3.0]: https://github.com/Tamircohen28/tamirs-marketplace/releases/tag/v1.3.0
