# Platform target versions

`tamirs-marketplace` supports **four** agent targets. This file is the human mirror of
[`platform-targets.json`](platform-targets.json), which is the machine-readable source
enforced by `scripts/check-platform-targets.sh`.

| Platform | Min supported | Validated against | Latest known | Install guide |
|----------|---------------|-------------------|--------------|---------------|
| Claude Code | 2.0.0 | 2.1.346 | 2.1.346 | [claude-code.md](../../user/install/claude-code.md) |
| Cursor | 3.18.9 | 3.33.23 | 3.33.23 | [cursor.md](../../user/install/cursor.md) |
| Codex | 0.40.0 | 0.167.0 | 0.167.0 | [codex.md](../../user/install/codex.md) |
| OpenCode | 1.16.2 | 1.19.5 | 1.19.5 | [opencode.md](../../user/install/opencode.md) |

Claude Code now tracks **2.1.346**, validated live on **2026-12-13**: `claude --version`
on the maintainer machine reports `2.1.346 (Claude Code)`, the newest release in the
published `code.claude.com/docs/en/changelog`. `validated_against` and `latest_known`
both advance **2.1.332 → 2.1.346**. No 2.1.338, 2.1.342, 2.1.343 or 2.1.344 was
published: the sequence jumps 2.1.337 to 2.1.339 and 2.1.341 to 2.1.345.

Live checks against the 2.1.346 CLI: `claude plugin validate --strict .` passed on the
marketplace manifest (`--json`: 0 errors, 0 warnings, 0 notes, every `runs` list empty),
`make validate-skills` passed with 0 findings on `.agents/skills`, and
`scripts/check-platform-targets.sh`, `make validate` and `make agent:check` all passed.
No `bin/` folder exists anywhere in this repo. The reviewed delta:

- **2.1.333 — `claude plugin validate` gains a `Runs` list** of the commands and servers
  a plugin's or marketplace's own files name. Empty for this catalog, whose manifest only
  points at three git sources. Also fixed: `/reload-plugins` and `plugin marketplace add`
  installing only one of a plugin's optional dependencies on a new machine.
- **2.1.334 — host fixes:** `${user_config.KEY}` in plugin skills and agents now uses
  the option's declared default, and a plugin install past a disk-size limit is refused
  with an error. No manifest change.
- **2.1.335 — `requiredByOrganization` in `claude plugin list --json`** marks plugins an
  organization requires. This catalog requires nothing; it matters to an admin who
  force-enables one of its plugins. Cloud sessions also load plugins and mods from a
  repository's `.claude/skills`.
- **2.1.336 — `bin/` files warned on, `--strict` fails;** reversed in **2.1.346**, which
  reports them as a note so `--strict` no longer fails. claude.ai refuses a plugin with
  files in `bin/`. This repo has no `bin/` folder, so neither state affects it. 2.1.336
  also lets `claude plugin update` fall back to HTTPS for GitHub plugins without SSH.
- **2.1.337 — `/plugin install <git address>`:** a `git@`, `https://` or `owner/repo`
  address installs one plugin directly, bypassing any catalog. Documented in
  [claude-code.md](../../user/install/claude-code.md) beside the standalone install.
  Also "Run in background" for a running skill (opt out with `background: false`).
- **2.1.339 — `/plugin install <name>@<marketplace>` installs at user scope at once**,
  and open sessions load newly installed plugins without `/reload-plugins`.
- **2.1.340 — frontmatter over 64 KB no longer loads** for project and plugin skills,
  commands and agents (`/status` names the file); `.agents/skills/run-plugins-catalog`
  is 477 bytes. Accept edits mode now asks before every `mv`, so headless, background
  and scheduled runs in that mode need an allow rule such as `Bash(mv *)`. Most edits to
  a third-party marketplace listing reach users only with a new plugin version or a
  reinstall, and plugin downloads fail when git can't apply an `insteadOf` rewrite.
- **2.1.341 / 2.1.345 — reliability:** plugin installs no longer hang up to 10 minutes
  on an unresponsive npm or git; a marketplace update that brings a bad
  `marketplace.json` no longer unloads its plugins.
- **2.1.346 —** the `bin/` note above, and `claude plugin uninstall` warns when a
  plugin's saved options or secrets may not have been deleted.
- Nothing in 2.1.333 – 2.1.346 changes the marketplace manifest schema or requires a
  change to `.agents/skills` frontmatter.

Prior reviewed delta (2.1.328 → 2.1.332), carried forward unchanged — Claude Code was
tracked at **2.1.332**, reviewed on **2026-11-25** by documentary review of the published
`code.claude.com/docs/en/changelog` (no live CLI on that run). `validated_against` and
`latest_known` both advanced **2.1.327 → 2.1.332**. The reviewed delta:

- **2.1.328 — host/gateway surface only:** auto mode for Opus/Sonnet 4.6 on third-party
  gateways and `"onFailure": "block"` for `mcp_tool` hooks. No marketplace-manifest
  change for a repo with no MCP hooks of its own.
- **2.1.329 — `/status` gains a "Marketplace auto-update" row** naming managed
  marketplaces that get no automatic updates and why. Informational only; this catalog
  is not itself declared under a managed `extraKnownMarketplaces` by default, so the row
  doesn't apply unless an admin pins it that way (see Managed section below).
- **2.1.330 — diagnostics only:** `commandPrinted`/`commandFailed` fields on
  `claude plugin install --json`, and a notice in cloud/self-hosted-runner sessions when
  a marketplace can't be fetched because its repository isn't one of the session's. No
  manifest change needed on this side.
- **2.1.331 — `plugin.json` gains `optionalDependencies`:** a plugin can list
  dependencies that install alongside it but can be disabled or uninstalled
  independently. A per-plugin `plugin.json` field, not a marketplace-catalog field, so
  it does not touch this repo's own `.claude-plugin/marketplace.json` — a real adoption
  opportunity for the three plugins this catalog points to, tracked in Future
  opportunities (`tamirs-superpowers` is covered by its own nightly pass).
- **2.1.331 — managed marketplace auto-update default is changing.** In a future
  release on or after **November 30, 2026**, plugin marketplaces declared in managed
  `extraKnownMarketplaces` will auto-update by default; opt a specific entry out with
  `"autoUpdate": false`. Documented in
  [claude-code.md](../../user/install/claude-code.md)'s Managed (enterprise)
  environments section, since an admin who has pinned
  `Tamircohen28/tamirs-marketplace` there should know this is coming five days from
  this review.
- **2.1.332 — MCP-server-hosted skills (beta)**, shown as `server:skill` in the `/`
  menu, and a new `PreSkillShellCommand` hook event that can refuse a skill or
  command's inline shell commands at load. Host/CLI surface; none of this catalog's
  three plugins ship MCP-server-hosted skills today, and the catalog's own
  `run-plugins-catalog` skill is unaffected since the new hook only gates skills that
  declare one.
- Nothing in 2.1.328 – 2.1.332 touches the marketplace manifest schema or
  `.agents/skills` frontmatter.

Prior reviewed delta (2.1.323 → 2.1.327), carried forward unchanged — Claude Code was
tracked at **2.1.327**, reviewed on **2026-11-18** by documentary review of
the published `anthropics/claude-code` CHANGELOG.md (no live CLI on this run). The
sequence jumps straight from 2.1.323 to 2.1.325 — no 2.1.324 was ever published.
`validated_against` and `latest_known` both advance **2.1.322 → 2.1.327**. The reviewed
delta:

- **2.1.323 — `plugin.json` gains `engines["claude-code"]`:** a plugin outside its
  stated Claude Code version range is now skipped at install/update/load. This is a
  per-plugin `plugin.json` field, not something `.claude-plugin/marketplace.json` (this
  catalog's own manifest) declares, so there is nothing to change here directly — it is
  a real adoption opportunity for the three plugins this catalog points to, tracked in
  Future opportunities and in those repos' own nightly passes (`tamirs-superpowers` is
  covered separately). 2.1.323 also reserves the marketplace names `npm`, `pip`, `uv`,
  `cargo`, `github` and `gh` (`tamirs-marketplace` is unaffected) and fixes one malformed
  `renames` map entry breaking a marketplace's other renames (this manifest declares no
  `renames`).
- **2.1.325 — marketplace `ref` can now pin a full commit ID**, not just a branch or
  tag — with the caveat that a Claude Code older than 2.1.325 can't clone a marketplace
  pinned that way. This catalog's three plugin entries all pin a branch (`master`/`main`),
  so they stay readable on every validated version; noted here so a future switch to a
  commit pin is a deliberate floor-raising decision, not an accident.
- **2.1.325 — scheduled tasks and `/loop` now ask before running a skill that declares
  `allowed-tools` or hooks.** This catalog's own `run-plugins-catalog` skill declares
  `allowed-tools: [Bash]`, so an unattended scheduled task or `/loop` run on 2.1.325+
  now asks before invoking it, unless `Skill(run-plugins-catalog)` is added to
  `permissions.allow`. Documented in
  [claude-code.md](../../user/install/claude-code.md)'s Troubleshooting table — a real
  behavior change for anyone automating this skill, not just a compatibility footnote.
- **2.1.325 — plugin folders with unsafe paths or links are now skipped at load, and
  reported by `claude plugin validate`.** This catalog's own manifest ships no plugin
  files of its own (catalog-only) and `claude plugin validate --strict .` has always
  passed clean, so this only adds a safety net, no regression.
- **2.1.326 — a malformed `plugin.json` display field (`author`, `homepage`, etc.) is
  now tolerated** (the plugin loads instead of being refused). This only relaxes
  validation and cannot regress this catalog's already-clean generated manifests.
- **2.1.327 — no catalog-manifest-relevant change** for a marketplace-only repository;
  its plugin/MCP/hook items are terminal UI fixes (`/plugin` search-box crash, losing
  your place in the MCP tool list) and a `claude mcp add-json` CLI convenience.
- Nothing in 2.1.323 – 2.1.327 touches the marketplace manifest schema or
  `.agents/skills` frontmatter.

Prior reviewed delta (2.1.319 → 2.1.322), carried forward unchanged — Claude Code was
reviewed on **2026-11-11** by documentary review of the published
`anthropics/claude-code` CHANGELOG.md (no live CLI on that run). The sequence jumps
straight from 2.1.319 to 2.1.321 — no 2.1.320 was ever published. `validated_against`
and `latest_known` advanced **2.1.319 → 2.1.322**. The reviewed delta:

- **2.1.321 — two reliability fixes directly relevant to this catalog's installs:**
  plugin auto-updates and `/plugin` marketplace updates no longer download a plugin
  again for every worktree or folder of a repository; and project skills, commands and
  agents no longer stay missing after their folder disappears and comes back
  mid-session (`git stash` and similar), including after entering a worktree.
- **2.1.321 — managed `extraKnownMarketplaces` hardening:** a declared marketplace name
  can no longer be taken over by another source, an entry injected from elsewhere is
  hidden, and plugins the declared marketplace lists are reinstalled from it. Documented
  in [claude-code.md](../../user/install/claude-code.md)'s Managed (enterprise)
  environments section — relevant to admins who pin this catalog via
  `extraKnownMarketplaces`, no manifest change here.
- **2.1.321 — everything else is host/CLI surface:** Fable 5.2 as the default Fable
  model, `claude remote-control --settings`, and a run of security fixes (MCP OAuth
  redirect secrets, Bash permission/sandbox checks, deny-rule coverage of `cp`/`mv`
  destinations) — none touch a marketplace manifest or `.agents/skills` frontmatter.
- **2.1.322 — one line, no catalog surface:** fast mode on Vertex (global/us/eu), a
  billing/performance feature with no plugin or marketplace surface.
- Nothing in 2.1.321/2.1.322 touches a marketplace manifest or `.agents/skills`
  frontmatter.

Prior reviewed delta (2.1.314 → 2.1.318), carried forward unchanged — Claude Code was
confirmed on **2026-11-05** at **2.1.318**, reviewed live directly against the
GitHub releases for `anthropics/claude-code` (the docs changelog page had lagged a few
releases behind what was actually published, so this pass checked releases instead) —
`claude --version` on that run's runner reported `2.1.318 (Claude Code)`, matching the
newest published release exactly, so `validated_against` and `latest_known` land on
**2.1.318** together with no divergence, covering four releases (2.1.314, 2.1.316,
2.1.317, 2.1.318 — 2.1.313 and 2.1.315 are not separate releases, a normal numbering
gap) on top of the prior 2.1.312 confirmation. `make validate`, `make validate-skills`,
`make assert-contract`, `bash scripts/check-agent-drift.sh .`,
`bash scripts/check-feature-equivalence.sh .`, and
`scripts/check-platform-targets.sh --assert-current` all passed clean against it; no
README/badge drift found this cycle. The reviewed delta:

- **2.1.314:** added `permissions.blockWritesOutsideWorkingDirectories` and idle
  compaction in VS Code/Desktop's Code tab, and fixed hooks matching Bash not running on
  commands started by the `Monitor` tool — host/IDE/hooks surface, no manifest field
  this catalog has.
- **2.1.316:** fixed plugin MCP `headersHelper` scripts receiving a corrupted
  `CLAUDE_PLUGIN_ROOT`/server URL when a credential-named environment variable is set to
  a switch value such as `1`. Checked directly (`grep -r headersHelper`): none of this
  catalog's three generated manifests declare a `headersHelper` today, so this fix
  changes nothing here — same conclusion the install guide's existing headersHelper
  section already carries for a future token-gated entry.
- **2.1.317:** added `onFailure: "block"` for Agent SDK hook callbacks and fixed Remote
  Control/SDK hosts wrongly offering "don't ask again" on a mod's tool calls — mod-dev/
  SDK surface; this catalog ships no hooks or mods of its own.
- **2.1.318:** fixed stdio MCP servers that exit on the version probe being re-probed
  every start (a server dying in under 3s for its own reasons is now pinned to the
  legacy handshake for 7 days), and changed `deniedMcpServers` URL entries to also block
  Anthropic-provided servers/connectors by URL, not just by name. Both checked directly:
  this catalog ships no `.mcp.json` stdio server and no MCP-denylist examples in its
  docs, so neither applies.
- None of 2.1.314 → 2.1.318 touches a marketplace manifest or `.agents/skills`
  frontmatter.

Prior reviewed delta (2.1.308 → 2.1.312), carried forward unchanged — Claude Code was
confirmed on **2026-10-31** at **2.1.312**, reviewed live on this run's runner, which at
the time reported `claude --version` as `2.1.316 (Claude Code)`, newer than the official
changelog's newest published entry (`2.1.312`, dated 2026-10-27); that cycle treated the
changelog as the compatibility target rather than the ahead-of-changelog local binary,
covering five releases (2.1.308 → 2.1.312). `make validate`, `make validate-skills`,
`make assert-contract`, `bash scripts/check-agent-drift.sh .`,
`bash scripts/check-feature-equivalence.sh .`, and
`scripts/check-platform-targets.sh --assert-current` all passed clean against it, after
fixing the one finding below. The reviewed delta:

- **2.1.308:** bug-fixes-and-reliability-improvements only, no itemized changelog
  entries.
- **2.1.309 – 2.1.312: no marketplace-manifest surface in the range.** 2.1.309 stopped
  worktree creation/reuse fetching objects on demand in ordinary clones, denied dangerous
  `rm`/`rmdir` instantly in bypass-permissions unattended sessions, made `sed -i` a real
  Bash edit action rather than a simulated preview, and added a sandbox write-list ask
  when sandboxing can't run — worktree-hook/CLI-execution surface, not a marketplace
  concern. 2.1.310 extended the `Monitor` tool to Bedrock/Vertex/Foundry and added
  cloud-session custom-role gating — no catalog surface. 2.1.311 made `DISABLE_COMPACT`
  one-way, dropped the `[1m]` model-name suffix label, and escaped control characters in
  `--output-format json`/`stream-json` output — mod-dev/CLI surface this manifest-only
  catalog has none of. 2.1.312 fixed a subagent's `autoCompactWindow` not lowering a
  session-level `CLAUDE_CODE_AUTO_COMPACT_WINDOW`, and raised the prompt/agent hook
  concurrency cap 12 → 24 — this catalog ships no subagent definitions and no hooks of
  its own, so neither applies. None of 2.1.308 → 2.1.312 touches a marketplace manifest
  or `.agents/skills` frontmatter.
- **Finding, fixed this cycle:** the README's Claude Code badge still read `2.1.306`
  (the version `platform-targets.json` carried *before* the prior PR cycle bumped it to
  2.1.307 without updating the badge) — `scripts/check-platform-targets.sh .
  --assert-current` caught it. Confirmed via `git stash` that the drift predates this
  review, not introduced by it; fixed to `2.1.312` below.
- **Cross-repo check:** re-confirmed `tamirs-superpowers`' four gating hooks
  (`agent.spawn`, `prompt.submit`, `tool.call`, `session.compact`) still all carry
  `.catch(($, e, next) => next(e))` — the 5.0.0/5.0.1 fix tracked since 2.1.299 remains
  resolved upstream, now against that repo's own 2.1.312 cycle (`make test-mods`, 56/56
  passing).

Prior reviewed delta (2.1.301 → 2.1.306):

- **2.1.301 – 2.1.302:** `.catch` on a mod hook now runs only on throw or timeout,
  `$.env.set` resolves `{}`/`{ deny }`, fork subagents default on, `-p`/SDK sessions
  start in `default` permission mode on third-party integrations or with telemetry off,
  and MCP servers negotiating protocol 2026-07-28 without `resultType`/`ttlMs`/
  `cacheScope` no longer show as having no tools — mod-dev/CLI surface, no manifest
  change. 2.1.303 is bug-fixes-and-reliability-improvements only. 2.1.304 added
  `decider: "person"`/`e.isReadOnly` on a mod's `tool.check` event and a cap of 1,024
  hooks/16,384 matcher characters per skill source (mod-dev/skill-loading surface).
  2.1.305 added `sandbox.allowNestedUserNamespaces` and narrowed `allowedMcpServers`
  filtering. 2.1.306 fixed `claude -p` "Not logged in" in cloud sessions and an
  MCP-tools-heavy "prompt is too long" false error — host-side reliability, nothing to
  adopt. None of 2.1.301 → 2.1.306 touches a marketplace manifest.
- **Cross-repo resolution:** the gating-hooks escalation carried in PR #40's Future
  opportunities since the 2.1.299 cycle ("`tamirs-superpowers`' mod has 4 gating hooks
  without a `.catch`") is now resolved upstream in `tamirs-superpowers` 5.0.0/5.0.1
  (confirmed live by that repo's own `claude plugin validate` and `make test-mods`,
  56/56 passing, against 2.1.306). The install guide and
  `docs/agent-guidelines/security.md`/`testing.md` no longer carry it as an open item.

Prior reviewed delta (2.1.294 → 2.1.300):

- **2.1.294 – 2.1.299: a hook-failure semantics change spanning three releases.** This
  manifest-only catalog ships no `hooks.json`/`plugin.json` itself, so this was audited
  against the sibling plugin repos instead. 2.1.295 added `onFailure: "block"` for
  command/HTTP hooks (a hook that can't start, times out, or exits unexpectedly now
  blocks the action under that explicit setting); 2.1.299 then changed the **unset
  default itself** — an action a plugin hook can block is now *refused*, not let
  through, when the hook can't be handed the call or can't hand back an answer; and
  2.1.294 separately fixed `prompt`/`agent` hooks written as natural-language
  instructions allowing what they should have blocked. Re-ran `claude plugin validate
  --strict --json` against all three listed plugin repos on the live 2.1.300 CLI:
  `tamirs-superpowers`' mod (`mod/register.tsx`) still registers its 4 gating hooks
  (`agent.spawn`, `prompt.submit`, `tool.call`, `session.compact`) with no `.catch` —
  previously a soft finding ("fails open or closed depending on the mod runtime's own
  default"), now resolved by 2.1.299 to fail **closed**: safer by default, but an
  unhandled exception in any of those four hooks now blocks an action it would have let
  through before. Escalated below under Future opportunities for that repo's own
  nightly — not actionable from this manifest-only catalog.
- **New, undated finding:** `claude plugin validate --strict --json` on the live 2.1.300
  CLI reports a "CLAUDE.md at the plugin root is not loaded as project context" warning
  for all three listed plugin repos (each ships a root `CLAUDE.md` beside
  `.claude-plugin/plugin.json`), not present in the 2026-10-07 audit on 2.1.293 and not
  tied to a specific numbered changelog entry in the 2.1.294 → 2.1.300 range. `headhunter`
  still separately carries its 3 pre-existing unknown-field warnings
  (`engines`/`peerDependencies`/`requiredEnvVars`); `jose-claudinho` is otherwise clean.
  Flagged for those repos' own maintenance, not actionable here.
- **2.1.300:** Re-ran `claude plugin test .` against `tamirs-superpowers`' mod suite
  live: 21/21 pass, unchanged from the 2.1.293 run. Reviewed with no catalog surface:
  `virtualText` mod decorations, `$.ui.view({agentId})`, the new `prompt.change` mod
  hook, `updatedInput` from PreToolUse/PermissionRequest hooks now being validated (all
  mod-dev/hooks surface relevant to `tamirs-superpowers`' own mod, not to this
  manifest-only catalog), and the removal of the no-op `--sandbox`/`--no-sandbox` flags
  from `claude remote-control` (this catalog's scripts never invoke it).
Reviewed and found no further catalog surface across the whole range: 2.1.295's Program
Status Protocol, `$.ui.notify` and mod-`Button` children (mod-dev/terminal-UI only), the
MCP tool-description cut raised to 16,384 characters and claude.ai-connector MCP
protocol 2026-07-28 default (no `.mcp.json` here), and the README-install-line advice in
`claude plugin validate` (this catalog's own README already has one); 2.1.296's `code`
gateway-policy key, `autoCompactWindow` for subagents, the default MCP
description/instruction limit rising 2,048→4,096, and Sonnet 5.5 cache-read pricing (no
gateway, subagents, `.mcp.json`, or billing surface here); and 2.1.299's
`$.prompt.media`/`$.session.identity()` for managed-settings mods, idle compaction,
`UserPromptSubmit` now running before skill/command expansion, and MCP allow rules
matching only the exact named server (no `.mcp.json` or Bash permission-rule examples
in this catalog's docs — checked directly). None of the 2.1.294 → 2.1.300 delta requires
a manifest schema or field change. `claude plugin validate --strict --json
.agents/skills` (via `make validate-skills`) and the structural checks
(`scripts/validate-marketplaces.py`: JSON schema and plugin-name parity across the
three generated manifests) were both re-run live against the 2.1.300 CLI and passed.
The full 2.1.264 → 2.1.293 history (2.1.275's `--marketplace <source>` and
terminal-session claude.ai sync, 2.1.277's AGENTS.md fallback and TaskOutput removal,
2.1.278's auto-mode classifier change, 2.1.280's `installed_plugins.json` and
`manifest.json` fixes, 2.1.281's `claude plugin update` scope fix and hook/MCP validate
checks, 2.1.282's uninstall settings-safety fix, 2.1.283's validate checks, 2.1.284's
marketplace-add replace-notice, 2.1.285's `--config`/`configure`, 2.1.286's npm install
restriction, 2.1.287's Claude Mods, 2.1.289's plugin-folder validate-skip fix, 2.1.290's
gating-hooks report, and 2.1.292's name-length cap/test-`expect`-fix/marketplace
autoadd) remains documented in the install guide's per-version sections; nothing about
those prior reviews changes now. Codex was revalidated against the **0.153.4**
release on
**2026-09-08** by comparing the 0.148.0 → 0.153.4 release delta with this catalog's
`.agents/plugins/marketplace.json` installation surface. That delta is additive for
catalogs: 0.153.0 added remote-marketplace support to the `codex plugin` CLI (#42150)
and began upgrading Git marketplaces from merged configuration (#42149), while #41953's
marketplace source policy applies only to OpenAI-curated plugins. The portable catalog
shape is unchanged. Codex is validated documentarily — the CLI is not installed on the
review machine, which is why `verification_method` in the JSON says so rather than
implying a live run. Cursor was revalidated documentarily against desktop **3.33.23** on **2026-11-15**
(official download API stable build, matched by the review machine's `cursor --version`;
changelog through the date-only **2026-11-06** Voice Chat entry (prior Live Apps **2026-11-05**); CLI through **2026-11-17**). The **3.18.9** floor is unchanged. OpenCode
was revalidated against **1.18.29** on **2026-09-08** — `opencode --version` reported
`1.18.29` on the maintainer machine, and `opencode debug skill` with `skills.paths`
pointed at this repo's `.agents/skills` resolved `run-plugins-catalog` to its `SKILL.md`,
so native skill discovery still works unchanged. Reviewing the 1.18.12 → 1.18.29 release
notes turned up exactly one skills-related entry (a docs path fix, #42337) and no
plugin-marketplace or plugin-manifest concept, so both OpenCode capability gaps below
stand as written. Claude Code's **2026-11-06** live-CLI confirmation (above) is among the most
recent verifications of any target, and `last_reviewed` is that date. Each target's
`verification_method` in the JSON records exactly how.

## OpenCode 1.19.5 currency and the 2.x line (2026-11-06)

`latest_known` advances **1.18.29 → 1.19.5**, the version npm's `opencode-ai` `latest` tag,
GitHub's "Latest" release and the official `opencode.ai/install` script ("This installer
only installs OpenCode 1") all agree on. `validated_against` also advances to **1.19.5**: `npx opencode-ai@1.19.5
debug skill`, run with an isolated `XDG_CONFIG_HOME` and `OPENCODE_CONFIG_CONTENT` pointing
`skills.paths` at this repo's `.agents/skills`, resolved `run-plugins-catalog` to its
`SKILL.md`.

A separate **OpenCode 2.x** line (v2.2.5, 2026-10-30) is published on GitHub but is not the
installer's default. On 2.2.5 `opencode debug` no longer has a `skill` subcommand, so the
verification method this repo uses (`opencode debug skill`) is 1.x-only. Re-check skill
discovery before claiming any 2.x support.

## Codex 0.167.0 live validation (2026-11-06)

`validated_against` advances **0.153.4 → 0.167.0** on a live run, the first since the
documentary baseline: `npx @openai/codex@0.167.0` with an isolated `CODEX_HOME` ran
`codex plugin marketplace add Tamircohen28/tamirs-marketplace`, and `codex plugin list`
resolved `.agents/plugins/marketplace.json` with all three plugins and their https Git
sources.

## Codex 0.163.0–0.167.0 compatibility review (2026-11-06)

Changelog-only review of every stable Codex release from 0.163.0 through 0.167.0
(published 2026-11-06); no live CLI run, so the documentary validation baseline stays
**0.153.4** and `latest_known` advances to **0.167.0**.

- **0.167.0** — `codex agents --no-daemon` command center, backend switching in the
  session picker, TUI plugin mentions loaded from installed plugins, session plugin
  overrides applied on MCP config refresh, app settings in plugin configuration, and
  remote plugin bundle URLs kept out of diagnostics. All host-side.
- **0.166.0** — native `codex doctor --network-only` and `codex queue --resume`; host-side.
- **0.165.0** — Git marketplace URL validation now rejects unsafe backslashes in HTTP(S)
  URL userinfo. This catalog's GitHub source URLs carry no userinfo, so no rewrite is
  needed. Vertex AI provider, memory v2 and session filtering are host features.
- **0.163.0–0.164.0** — steering, parallel read-only tools, `/config`, `/presets`, inline
  `/model`/`/permissions`, enterprise MCP OAuth sign-in; host features.

None of these change the portable `.agents/plugins/marketplace.json` schema or this
catalog's install commands.

## Two corrected version floors

Both of these were fiction before 2026-08-03:

- **Cursor `0.45.0`** predates Cursor's plugin system entirely — a 0.x release could never
  have imported a team marketplace. Cursor's docs state **no** minimum version for plugins,
  so the floor is now the version this catalog was actually validated on (3.18.9) rather
  than a guess.
- **Codex `0.40.0`** is kept as the floor because that is the earliest release this catalog
  has claimed `.agents/plugins/marketplace.json` support for. The catalog was exercised on
  0.146.0 and revalidated through 0.153.4's portable Agent Plugin catalog support.

## What "supported" means per target

This repo is a **catalog**, not a plugin: it holds marketplace manifests only, and the
plugin source lives in each plugin's own repository. So "supported" means different things
on different hosts.

| Target | Catalog install | Manifest read | Notes |
|--------|-----------------|---------------|-------|
| Claude Code | ✅ `claude plugin marketplace add` | `.claude-plugin/marketplace.json` | Canonical manifest — the other two are generated from it |
| Cursor | ✅ Dashboard → Import from Repo | `.cursor-plugin/marketplace.json` | Teams/Enterprise feature; no CLI equivalent |
| Codex | ✅ `codex plugin marketplace add` | `.agents/plugins/marketplace.json` | **Not** `.codex-plugin/marketplace.json`; compatible with 0.153.4 portable Agent Plugin catalogs |
| OpenCode | ❌ no marketplace concept | — | Install each plugin repo directly; see below |

### OpenCode

OpenCode has no plugin marketplace and no plugin manifest format, so **this catalog cannot
be added as an install source there**. That is a platform gap, not an omission — it is
recorded under `targets.opencode.capability_gaps` in the JSON.

What works instead: every plugin in this catalog ships its own `opencode.json` and its own
OpenCode install guide. Clone the plugin repo and OpenCode discovers its skills natively
via `skills.paths`. The plugin table in the [README](../../../README.md) is the discovery
surface that a marketplace would otherwise provide.

## Keeping this current

```bash
make platform-targets-sync    # refresh latest_known from npm / GitHub releases
make validate                 # regenerate manifests and re-check everything
```

`--sync` refreshes `latest_known` for Claude Code (`@anthropic-ai/claude-code`), OpenCode
(`opencode-ai`), and Codex (GitHub releases). **Cursor has no public version endpoint**, so
its entry is bumped by hand — read `cursor --version` and update the JSON.

`scripts/check-platform-targets.sh` enforces that every target listed in `supported_targets`
has a `validated_against` value and a matching README badge. The target list is data-driven:
adding a fifth target means adding it to `supported_targets`, and the check picks it up with
no script change.

---

<p align="center"><a href="https://github.com/Tamircohen28">Have a Question?</a>&nbsp;·&nbsp;<a href="https://github.com/Tamircohen28/tamirs-marketplace/issues/new/choose">Open an Issue</a></p>
