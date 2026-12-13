# Install — Claude Code

| | |
|---|---|
| **Validated against** | Claude Code **2.1.346** |
| **Minimum supported** | **2.0.0** |
| **Marketplace manifest** | `.claude-plugin/marketplace.json` (canonical) |
| **Official docs** | [Marketplaces](https://code.claude.com/docs/en/plugin-marketplaces) · [Plugins reference](https://code.claude.com/docs/en/plugins-reference) |

Check your version:

```bash
claude --version
```

## Prerequisites

- Claude Code 2.0.0 or newer — 2.1.346 is what this release was validated on
- Nothing else. Installing plugins needs no Python and no clone; Python 3 is a
  **contributor**-only dependency for `make generate`.

## Install

```bash
# 1. Add the catalog
claude plugin marketplace add Tamircohen28/tamirs-marketplace

# 2. Install the plugins you want
claude plugin install tamirs-superpowers@tamirs-marketplace
claude plugin install jose-claudinho@tamirs-marketplace
claude plugin install headhunter@tamirs-marketplace

# 3. Verify
claude plugin list
```

> **Installing a catalog plugin in more than one scope?** Before Claude Code 2.1.247,
> installing a plugin that declares no `version` field into a **second scope** (say,
> project-scope after an earlier user-scope install, or the reverse) could delete the
> cache directory the first scope's install was using. None of this catalog's three
> plugins declare a `version` field, so this applied to every plugin here. Fixed in
> 2.1.247 — on an older CLI, avoid installing the same catalog plugin into two scopes
> at once, or upgrade first.

Inside an interactive session, the slash-command equivalent:

```text
/plugin marketplace add Tamircohen28/tamirs-marketplace
/plugin install tamirs-superpowers@tamirs-marketplace
/doctor
```

Since Claude Code 2.1.221, plugins installed with `/plugin install` activate immediately
when safe — no new session needed. On older versions (or when instant activation isn't
safe), open a **new** session after installing — skills load at session start. Since
2.1.268, installing, enabling, or disabling a plugin from the `/plugin` menu also takes
effect as soon as you close the menu — `/reload-plugins` is no longer needed afterwards
for any of the three, whereas before only a fresh install activated instantly.

## What you get

| Plugin | What it adds |
|--------|--------------|
| `tamirs-superpowers` | 26 skills, worktree hooks, statusline, MCP server stubs, and a Mod |
| `jose-claudinho` | Fantasy World Cup 2026 manager — market/team/league MCP tools |
| `headhunter` | Job-search CRM — pipeline, interviews, Gmail/Calendar/Notion/Todoist |

Each plugin's own repo documents its skills, commands, and integrations in detail. If a
plugin bundles a `.mcpb` MCP server (for example the integrations `headhunter` connects
to), see the `--config` flag under Useful flags below to set that server's own settings
at install time instead of a separate `/plugin` → Configure step.

**`tamirs-superpowers` ships a Claude Mod (2.1.287+).** Mods are a plugin component that
runs in-process on Claude Code and the Claude Desktop Code tab — unlike a bash hook, a
mod can draw a pane, draw the band above the prompt, and react to state the host pushes
mid-session. `tamirs-superpowers`' mod (`mod/register.tsx`) adds an `/objective` pane,
a rate-limit warning band, a Desktop usage line, and optional semantic skill suggestion.
It is additive: every bash hook it overlaps with keeps running as the fallback on an
older CLI, `--safe-mode`, or a host (Codex, Cursor) that has no mod runtime. Nothing to
configure — it loads automatically once the plugin is installed on 2.1.287+.

> **Since Claude Code 2.1.299, a gating hook that throws or can't answer now blocks the
> action instead of letting it through.** `tamirs-superpowers`' mod registers 4 gating
> hooks (`agent.spawn`, `prompt.submit`, `tool.call`, `session.compact`) with no `.catch`
> — previously an unhandled exception there could fail open or closed depending on the
> mod runtime's own default; as of 2.1.299 it fails **closed** (the call is refused).
> Safer by default, but worth knowing if one of those hooks ever throws unexpectedly —
> see `docs/agent-guidelines/security.md` and Future opportunities below.

## Useful flags (2.1.163+)

- `/plugin` has a **search bar** when browsing the marketplace — type instead of scrolling.
- `claude plugin list --enabled` / `--disabled` filters the verify step to what's active.
- The `/plugin` Installed tab has a **Skills** section listing every skill each plugin
  contributes.
- `claude plugin details <name>` prints a component inventory and projected token cost.
- Since Claude Code 2.1.268, `claude plugin install`, `uninstall`, `update`, `enable`, and
  `disable` all accept `--json` for machine-readable output — useful for a scripted
  install smoke test instead of parsing human-readable text, e.g.:
  ```bash
  claude plugin install headhunter@tamirs-marketplace --json
  ```
  `claude plugin list --json` also gained per-row `errorDetails` and `noteDetails` fields
  in 2.1.268, surfacing why a specific plugin failed to load or has a note attached
  without re-running `/doctor` or reading terminal output by hand.
- Since Claude Code 2.1.271, `claude plugin install` and `claude plugin update` also
  accept `--accept-command <sha256>`, which accepts exactly the command a previous
  `--json` run displayed — pinning acceptance to the specific reviewed command instead
  of the broader `-y`, e.g.:
  ```bash
  claude plugin install headhunter@tamirs-marketplace --json   # note the sha256 it prints
  claude plugin install headhunter@tamirs-marketplace --accept-command <that sha256>
  ```
- Since Claude Code 2.1.269, `claude plugin eval` runs a plugin's own eval suite against
  Claude Code and produces a scored, reproducible report (JSON and HTML — see `claude
  plugin eval --help`). `tamirs-superpowers` and `jose-claudinho` now ship `evals/`
  directories under some of their skills; `headhunter` still ships none. Separately,
  `claude plugin test [dir]` runs a **mod's** own test suite (not a skill eval) —
  `tamirs-superpowers`' `mod/mods.test.tsx` passes 21/21 live against 2.1.300, and since
  2.1.292 a failing `expect` inside a hook test is reported instead of silently passing.
- Since Claude Code 2.1.275, `claude plugin install`/`/plugin install` accepts
  `--marketplace <source>` to name the marketplace explicitly instead of relying on the
  `name@marketplace` suffix, e.g. `claude plugin install headhunter --marketplace
  tamirs-marketplace`. Useful once you've also added `Tamircohen28/headhunter`'s own
  standalone marketplace (see "Installing a plugin standalone instead" below) — with
  both added, a bare `headhunter` install could otherwise resolve ambiguously; naming
  `--marketplace tamirs-marketplace` (or `--marketplace headhunter`) picks the source
  without needing the fully-qualified `name@marketplace` form. **Since Claude Code
  2.1.292**, `--marketplace <source>` also adds that marketplace first if it isn't
  already added (under the same checks as `plugin marketplace add`), so a first-time
  install collapses to one command instead of two:
  ```bash
  claude plugin install headhunter --marketplace Tamircohen28/tamirs-marketplace
  ```
  No prior `claude plugin marketplace add` needed — this is now the shortest path from
  nothing installed to one plugin running.
- Since Claude Code 2.1.285, `claude plugin install` accepts
  `--config <server>.<key>=<value>` (repeatable) to set a bundled `.mcpb` MCP server's
  own settings at install time, so it starts right away instead of needing a separate
  `/plugin` → Configure visit afterward. Relevant to `headhunter`'s Gmail/Calendar/
  Notion/Todoist integrations if that plugin bundles its MCP servers as `.mcpb`, e.g.:
  ```bash
  claude plugin install headhunter@tamirs-marketplace --config gmail.account=you@example.com
  ```
  Also since 2.1.285, `claude plugin configure <plugin>` shows a plugin's options and
  which are still unset, or — paired with `--config` above for scripting — saves new
  values read from stdin with `--values-stdin` instead of the interactive form:
  ```bash
  claude plugin configure headhunter@tamirs-marketplace
  echo '{"gmail.account":"you@example.com"}' | claude plugin configure headhunter@tamirs-marketplace --values-stdin
  ```
  Prefer `--values-stdin` or `--config` over typing a secret value where your shell
  history could capture it.

## Update

```bash
claude plugin marketplace update tamirs-marketplace
claude plugin update tamirs-superpowers@tamirs-marketplace
```

> **Claude Code caches installed plugins by the `version` field in the plugin's
> `plugin.json`.** If a plugin release did not bump its version, `plugin update` is a no-op
> — you stay on the cached copy. `/reload-plugins` does **not** re-fetch from GitHub; it
> only reloads what is already cached. Since 2.1.260, `/reload-plugins` also appears in
> the Claude Code Desktop app and SDK command lists, not just interactive terminal
> sessions — the "reloads cache, doesn't re-fetch" caveat above applies there the same
> way.

Since Claude Code 2.1.246, `claude plugin update <name>` also works given just the
plugin's **bare name** — before, only the fully-qualified `name@marketplace` form
resolved, and `claude plugin update tamirs-superpowers` (without `@tamirs-marketplace`)
failed. Both forms now work; the fully-qualified form above stays the recommended one
when a plugin name might exist in more than one marketplace you've added.

Since Claude Code 2.1.281, `claude plugin update` without `--scope` resolves the scope
the plugin is actually installed at instead of assuming user scope. Before that, updating
a **project-scoped** install (for example one committed via a repo's
`.claude/settings.json`) failed unless you passed `--scope project` explicitly. On an
older CLI, pass `--scope project` (or `--scope local`) for those installs; on 2.1.281+
the bare form works.

Updating the *catalog* (`marketplace update`) refreshes the plugin list — which plugins
exist and where they point. Updating a *plugin* fetches its source.

> **Before Claude Code 2.1.280,** updating a plugin installed from a GitHub repository
> (as all three of this catalog's plugins are) could leave `installed_plugins.json`
> pointing at the **install-time commit** instead of the commit `plugin update` actually
> fetched — so the recorded commit could silently lag what you're really running. Fixed
> in 2.1.280. This never changed what code Claude Code loaded, only what commit the
> lockfile-style record claimed; on an older CLI, don't rely on `installed_plugins.json`
> alone to know which commit of `tamirs-superpowers`, `jose-claudinho`, or `headhunter`
> you're on after an update — re-check with `claude plugin list --json`, or upgrade.

### Plugins synced from claude.ai (2.1.239+, terminal sessions since 2.1.275)

Since Claude Code 2.1.239, a plugin synced into a cloud session from claude.ai shows up
as `name@synced` — a distinct install source from `name@tamirs-marketplace` — and it
works with `claude plugin enable/disable name@synced` like any other install. Critically,
a `@synced` plugin **never overrides** a same-named plugin you installed from a
marketplace. So if you've installed `tamirs-superpowers@tamirs-marketplace` and later a
cloud session also syncs a plugin named `tamirs-superpowers` from claude.ai, the two
coexist as separate entries (`tamirs-superpowers@tamirs-marketplace` and
`tamirs-superpowers@synced`) rather than one silently replacing the other. Nothing to do
here — just don't be surprised to see both listed in `claude plugin list`.

Since Claude Code 2.1.275, this syncing is no longer cloud-session-only: skills and
plugins enabled on your claude.ai account now also sync into **terminal** sessions the
same way, showing up with the same `@synced` suffix and the same non-override guarantee
above. If you don't want that — for example to keep a terminal session limited to what
this catalog installs — opt out per-machine with `syncClaudeAiSkills: false` and/or
`syncClaudeAiPlugins: false` in settings. This catalog does not set either key itself;
it's a personal preference for how you want claude.ai account state to show up locally.

Since Claude Code 2.1.243, `/mcp` and `/plugins` also show a **`managed`** marker next to
a connector whose authentication your organization controls centrally. That marker is
about *auth management*, not install source — a plugin installed from this catalog via
`/plugin install <name>@tamirs-marketplace` is a plain marketplace install either way, and
never shows as `managed` on that basis alone.

Before Claude Code 2.1.261, a cloud session could **discard** a plugin already synced from
claude.ai when managed settings force-enabled that same plugin by name via `enabledPlugins`
— the session then fell back to cloning it from a marketplace instead, and that fallback
clone could itself fail, leaving the plugin missing either way. Fixed in 2.1.261. No
managed `enabledPlugins` configuration exists for this personal catalog today, so this
was never exercised here, but it's worth knowing if any of these three plugins are ever
force-enabled by name inside an organization that also syncs plugins from claude.ai.

## Installing a plugin standalone instead

Every plugin in this catalog also carries its own `.claude-plugin/marketplace.json`, so you
can skip the catalog entirely:

```text
/plugin marketplace add TamirCohen28/headhunter
/plugin install headhunter@headhunter
```

### Install one plugin from its git address (2.1.337+)

Since Claude Code 2.1.337, `/plugin install` in the terminal also takes a plugin's **git
address** directly, so a single plugin installs and is usable right away with no
marketplace added at all. It accepts the three address forms git does:

```text
/plugin install Tamircohen28/headhunter
/plugin install https://github.com/Tamircohen28/headhunter.git
/plugin install git@github.com:Tamircohen28/headhunter.git
```

Use the `owner/repo` or `https://` form unless you have SSH keys set up for GitHub. This
path bypasses the catalog: you get the plugin, but not `tamirs-marketplace` in
`claude plugin marketplace list`, so `claude plugin marketplace update tamirs-marketplace`
won't refresh it. Prefer the catalog install above when you want all three plugins kept
current together. On a CLI older than 2.1.337, use the two-step standalone install
instead.

## Plugin sources: git, archive, and command (2.1.224+ / 2.1.229+)

Every entry in this catalog is a `github` source pinned to a branch — installing fetches
the plugin's repo over git, and `plugin update` tracks that branch. Since Claude Code
2.1.224, marketplaces can alternatively distribute a plugin as an **`archive` source**: a
zip downloaded over HTTPS, with no git or npm required and optional SHA-256 pinning for
integrity. Since 2.1.229 there is also a **`command` source**: a local command prints the
plugin directory, the result is re-resolved at every session start and applied without a
restart, and `mode: "link"` uses the printed directory in place — built for cases where
another tool (an IDE, a monorepo script, a dev clone) owns the plugin's location. This
catalog itself offers neither — its entries stay `github` sources, and nothing changes
for installs from here — but plugin *developers* working on any plugin in this family
should prefer a local command-source entry with `mode: "link"` over hand-editing the
plugin cache; each plugin repo's development docs cover the pattern.

Since Claude Code 2.1.232, marketplaces themselves can also live on **GitLab**: a bare
`gitlab.com` repo URL (including nested subgroups) passed to `/plugin marketplace add`
clones just like a `github.com` URL, and clone auth-failure hints now name your actual
git host. This catalog stays on GitHub — nothing changes for installs from here — but
if you mirror or fork this catalog into a GitLab group, the mirror is now addable
directly by its repo URL. Since 2.1.233, GitLab merge-request URLs are also accepted by
`--worktree` and shown in the `claude agents` view (as `!N`) — orthogonal to marketplace
installs, but relevant if you work against a GitLab mirror of a plugin repo. Since 2.1.234,
an open GitLab MR for the current branch also shows as a badge in the footer/statusline,
extending the same MR-awareness to the session UI. Since 2.1.251, `--worktree --tmux`
against a `gitlab.com`-origin repo fetches the GitLab ref directly instead of first
attempting a doomed GitHub-style fetch — a startup-latency fix for anyone driving a
GitLab mirror of a plugin repo this way. Since 2.1.259, adding a marketplace by pasting
its `github.com` repo URL directly (instead of the `owner/repo` shorthand this guide's
Install section uses) no longer breaks if the pasted URL has a trailing slash or a
dangling `?`/`#` — for example a URL copied straight from a browser address bar. Before
2.1.259 that could produce an unusable `.git` clone URL and a failed `marketplace add`.
This catalog's own install instructions always use the `Tamircohen28/tamirs-marketplace`
shorthand, which was never affected, but the fix helps anyone who instead pastes the
full `https://github.com/Tamircohen28/tamirs-marketplace/` URL (trailing slash and all,
as a browser address bar would show it) into `claude plugin marketplace add`.

Since Claude Code 2.1.238, a **url-typed marketplace** or a catalog/`archive`-source entry
can declare a `headersHelper` — a local command that mints HTTP headers (for example a
short-lived token) for the marketplace catalog fetch and any same-origin archive downloads.
It runs only at install/update time, and Claude Code shows a `[y/N]` confirmation before
running it (skippable with `-y`). This catalog's entries are all public `github` sources —
no auth is needed to fetch them, so nothing in `.claude-plugin/marketplace.json` uses
`headersHelper` today — but it's now the documented answer if a future plugin here (or a
fork of this catalog) needs a private or token-gated archive/catalog source. Separately,
since 2.1.238 an MCP server's own `headersHelper` (in a project `.mcp.json`, a plugin, or
an agent file) requires trust-dialog acceptance and runs without inherited credential
env vars — relevant to `tamirs-superpowers`' MCP server stubs if any of them add header-based
auth, though none currently do. Since 2.1.248, a `headersHelper` that supplies the
`Authorization` header no longer falls into OAuth discovery on a 401 — the helper is
re-run and the call retried, matching how this was always documented to behave. Since
2.1.257, MCP connection and OAuth debug/error logs also redact any credentials carried
in a server's URL or request headers — hardening the same mechanism for whenever a
future private/token-gated entry here does put a token in a `headersHelper` response.

## Uninstall

```bash
claude plugin uninstall headhunter@tamirs-marketplace
claude plugin marketplace remove tamirs-marketplace
```

> **Before Claude Code 2.1.282,** uninstalling a plugin whose settings file still
> enabled it, or that couldn't be read, could silently delete that plugin's saved
> options and secrets anyway. Fixed in 2.1.282 — `claude plugin uninstall` now stops and
> names the offending file instead. On an older CLI, check `/plugin` → Manage (or the
> settings file `claude plugin uninstall` would have touched) before assuming an
> uninstall that reported success actually cleared a plugin's saved config cleanly.

## Managed (enterprise) environments

Since Claude Code 2.1.223, the `strictKnownMarketplaces` and `blockedMarketplaces`
managed settings accept **owner wildcards**. An admin who wants to allow this catalog
*and* every standalone plugin repo it points at can allowlist the owner once instead
of enumerating repos:

```json
{ "strictKnownMarketplaces": ["Tamircohen28/*"] }
```

That covers `Tamircohen28/plugins` (this catalog) plus the standalone marketplaces the
plugins ship themselves (e.g. `Tamircohen28/tamirs-superpowers`, `TamirCohen28/headhunter`).
On versions older than 2.1.223, list each repo explicitly. The same wildcard form works
in `blockedMarketplaces`.

Since Claude Code 2.1.232, settings files also accept **`allowedMarketplaces`** as a
friendlier alias for `strictKnownMarketplaces`, and **`additionalMarketplaces`** as an
alias for `extraKnownMarketplaces` — the example above can be written
`{ "allowedMarketplaces": ["Tamircohen28/*"] }` on 2.1.232+. The original names keep
working, so settings that must run on older versions should stay on them. Also since
2.1.232, a url-typed `blockedMarketplaces` entry for a bare repo URL keeps blocking
that URL even when the CLI classifies it as a git clone — closing a gap where a
blocked marketplace could slip through under a different source classification.

Since Claude Code 2.1.228, marketplace entries defined in **settings files merge as
whole entries** across settings tiers. Before that, a marketplace redefined in a
higher-precedence tier (say, a user settings file overriding a managed one) could
silently inherit another tier's custom headers — for a catalog fetched over plain
git like this one that was mostly invisible, but if you pin marketplaces with custom
HTTP headers in one tier and redefine the same entry in another, 2.1.228 is where
the two stop bleeding into each other.

Since Claude Code 2.1.260, the Claude apps gateway's `desktop` policy block accepts two
newer Claude Desktop keys: **`userPluginMarketplacesEnabled`** and
**`userPluginUploadsEnabled`**. An admin who sets `userPluginMarketplacesEnabled: false`
blocks end users from adding their *own* plugin marketplaces (including this one) via
Claude Desktop's marketplace-add flow, regardless of any `strictKnownMarketplaces`/
`allowedMarketplaces` allowlist; `userPluginUploadsEnabled: false` similarly blocks
uploading a local plugin. This catalog sets neither key itself — they live in the
consuming organization's own gateway policy — but they're the relevant switch if a
managed Desktop fleet needs to allow (or block) users adding `Tamircohen28/tamirs-marketplace`
themselves. Requires Claude Desktop 1.15200.0 or later to read the newer list form the
gateway sends (also since 2.1.260); older desktops ignore it.

Since Claude Code 2.1.321, managed **`extraKnownMarketplaces`** is harder to spoof: a
marketplace name an admin has declared there can no longer be added from another
source, an entry for that name injected from elsewhere is hidden, and the plugins the
declared marketplace lists are reinstalled from it. An admin who pins this catalog by
declaring `Tamircohen28/tamirs-marketplace` under `extraKnownMarketplaces` gets this
protection automatically on 2.1.321+; on older CLIs a same-named marketplace added from
another source could shadow the declared one.

**Coming since Claude Code 2.1.331 — managed marketplaces default to auto-update.** In a
future release on or after **November 30, 2026**, a plugin marketplace declared under
managed `extraKnownMarketplaces` will auto-update by default. An admin who has pinned
`Tamircohen28/tamirs-marketplace` there and wants to control exactly when its plugins
update should set `"autoUpdate": false` on that entry before this takes effect; `/status`
(since 2.1.329) lists which managed marketplaces currently get no automatic updates, and
why.

## Claude Code 2.1.333 – 2.1.346

Validated live on **2026-12-13** against a local `claude --version` of
`2.1.346 (Claude Code)`, the newest release in the published
[changelog](https://code.claude.com/docs/en/changelog). `validated_against` and
`latest_known` advance **2.1.332 → 2.1.346**. No 2.1.338, 2.1.342, 2.1.343 or 2.1.344
was published. `claude plugin validate --strict .` passed on this catalog's manifest
and `make validate-skills` passed with 0 findings on `.agents/skills`.

- **2.1.333:** `claude plugin validate` lists, under `Runs`, the commands and servers a
  plugin's or marketplace's own files name. This catalog's list is empty: its manifest
  only points at three git sources.
- **2.1.335 — `requiredByOrganization` in `claude plugin list --json`:** a plugin your
  organization requires carries this field, so a script that reads the list can tell an
  admin-required catalog plugin from one you installed yourself.
- **2.1.336 — `bin/` folders:** `claude plugin validate` warns on files in a plugin's
  `bin/` folder, which claude.ai refuses, and `--strict` fails on them. **2.1.346** turns
  the warning into a note, so `--strict` passes again. This catalog has no `bin/` folder.
  Also since 2.1.336, `claude plugin update` falls back to HTTPS for a GitHub plugin when
  SSH isn't set up.
- **2.1.337 — `/plugin install <git address>`:** installs one plugin straight from a
  `git@`, `https://` or `owner/repo` address. See
  [Install one plugin from its git address](#install-one-plugin-from-its-git-address-21337).
- **2.1.339:** `/plugin install <name>@tamirs-marketplace` installs at user scope as
  soon as you type it instead of opening the details screen, and open sessions load a
  newly installed plugin without `/reload-plugins`.
- **2.1.340 — 64 KB frontmatter limit:** a project or plugin skill, command or agent
  whose frontmatter is over 64 KB no longer loads, and `/status` names the file. This
  catalog's `run-plugins-catalog` skill has 477 bytes of frontmatter.
- **2.1.340 — accept edits mode asks before every `mv`.** A headless, background or
  scheduled run in accept edits mode now stalls on its first `mv` unless an allow rule
  such as `Bash(mv *)` is set. Add one to the settings of any automation that runs a
  catalog plugin's skills unattended in that mode.
- **2.1.340:** most edits to a third-party marketplace's listing of a plugin reach you
  only with a new plugin version or a reinstall, and plugin downloads fail when git
  can't apply an `insteadOf` address rewrite from your git template.
- **2.1.341 / 2.1.345 — reliability:** plugin installs no longer hang for up to 10
  minutes when npm or git doesn't respond, and a marketplace update that brings a bad
  `marketplace.json` no longer stops that marketplace's plugins loading.
- **2.1.346:** `claude plugin uninstall` and `/plugin` warn when a plugin's saved options
  or secrets may not have been deleted, and say what to do next.
- Nothing in 2.1.333 – 2.1.346 changes the marketplace manifest schema or requires a
  change to `.agents/skills` frontmatter.

## Claude Code 2.1.328 – 2.1.332

Reviewed 2026-11-25 by documentary review of the published
[changelog](https://code.claude.com/docs/en/changelog) (no live CLI on this run).
`validated_against` and `latest_known` advance **2.1.327 → 2.1.332**.

- **2.1.328:** host/gateway surface only (auto mode for Opus/Sonnet 4.6 on third-party
  gateways, `"onFailure": "block"` for `mcp_tool` hooks) — no catalog-manifest change.
- **2.1.329:** `/status` gains a "Marketplace auto-update" row naming managed
  marketplaces with no automatic updates and why — informational, no manifest change.
- **2.1.330:** `claude plugin install --json` gains `commandPrinted`/`commandFailed`
  diagnostic fields, and cloud/self-hosted-runner sessions get a notice when a
  marketplace can't be fetched because its repo isn't one of the session's — no manifest
  change needed on this side.
- **2.1.331 — `plugin.json` gains `optionalDependencies`:** a plugin can list
  dependencies that install alongside it but can be disabled or uninstalled
  independently. This is a per-plugin `plugin.json` field, not a marketplace-catalog
  field, so `.claude-plugin/marketplace.json` needs no change here — see Future
  opportunities for which of this catalog's plugins could use it.
- **2.1.331 — managed marketplace auto-update default change**, documented above under
  Managed (enterprise) environments.
- **2.1.332:** adds MCP-server-hosted skills (beta, `server:skill` in the `/` menu) and
  a `PreSkillShellCommand` hook event that can refuse a skill or command's inline shell
  commands at load. None of this catalog's three plugins ship MCP-server-hosted skills
  today; the catalog's own `run-plugins-catalog` skill is unaffected since the hook only
  gates skills that declare one.
- Nothing in 2.1.328 – 2.1.332 touches the marketplace manifest schema or
  `.agents/skills` frontmatter.

## Claude Code 2.1.323 – 2.1.327

Documentary review on **2026-11-18** against the published `anthropics/claude-code`
CHANGELOG.md (no live CLI available this run). `validated_against` and `latest_known`
advance **2.1.322 → 2.1.327** — the release sequence jumps straight from 2.1.323 to
2.1.325, so there is no 2.1.324.

- **2.1.323 — `plugin.json` gains `engines["claude-code"]`:** a plugin outside its
  stated Claude Code version range is skipped at install, update and load time, and
  install/update now pick the newest version that fits. This is a per-plugin
  `plugin.json` field, not a field this catalog's own
  `.claude-plugin/marketplace.json` declares, so there is nothing to change in this
  repo directly — but it is a real opportunity for the three plugins this catalog
  points to (see Future opportunities below).
- **2.1.323 — reserved marketplace names:** `npm`, `pip`, `uv`, `cargo`, `github` and
  `gh` are now refused as marketplace names. `tamirs-marketplace` is unaffected.
- **2.1.323 — fixed one malformed `renames` map entry breaking a marketplace's other
  renames.** This catalog's manifest declares no `renames`, so unaffected.
- **2.1.325 — marketplace `ref` can pin a full commit ID** on any branch or tag, not
  just a branch/tag name — with the caveat that a Claude Code **older than 2.1.325**
  cannot clone a marketplace pinned that way. This catalog's three plugin entries all
  pin a branch (`master`/`main`), so nothing changes today; noted here so a future
  switch to a commit pin is a deliberate choice about the minimum version it would
  require, not an accident.
- **2.1.325 — scheduled tasks and `/loop` now ask before running a skill that declares
  `allowed-tools` or hooks.** This catalog's own `run-plugins-catalog` skill declares
  `allowed-tools: [Bash]` (see `.agents/skills/run-plugins-catalog/SKILL.md`), so an
  unattended scheduled task or `/loop` run on 2.1.325+ now asks for confirmation before
  invoking it — add `Skill(run-plugins-catalog)` to `permissions.allow` to keep running
  it unattended. Added to the Troubleshooting table below.
- **2.1.325 — plugin loading now skips, and `claude plugin validate` now reports,
  some unsafe paths and links in a plugin's folder.** This catalog ships no plugin
  files of its own (catalog-only) and `claude plugin validate --strict .` has always
  passed clean on its manifest, so this only adds a safety net.
- **2.1.326 — a malformed `plugin.json` display field (`author`, `homepage`, and
  similar) is now tolerated:** the plugin loads instead of being refused. This only
  relaxes validation and cannot regress this catalog's already-clean generated
  manifests.
- **2.1.327 — no catalog-manifest-relevant change** for a marketplace-only repository:
  its plugin/MCP/hook items this release are terminal-UI fixes (a `/plugin` search-box
  crash, losing your place in the MCP tool list after going back from a tool) and a
  `claude mcp add-json <name> -` CLI convenience for reading server JSON from stdin.
- Nothing in 2.1.323 – 2.1.327 touches the marketplace manifest schema or
  `.agents/skills` frontmatter.

## Claude Code 2.1.319 – 2.1.322

Documentary review on **2026-11-11** against the published `anthropics/claude-code`
CHANGELOG.md (no live CLI available this run). `validated_against` and `latest_known`
advance **2.1.319 → 2.1.322** — the release sequence jumps straight from 2.1.319 to
2.1.321, so there is no 2.1.320.

- **2.1.321 — two reliability fixes land directly on this catalog's installs:** plugin
  auto-updates and `/plugin` marketplace updates no longer download a plugin again for
  every worktree or folder of a repository; and project skills, commands and agents no
  longer stay missing after their folder disappears and comes back mid-session (for
  example `git stash`), including after entering a worktree.
- **2.1.321 — managed `extraKnownMarketplaces` hardening**, documented above under
  Managed (enterprise) environments.
- **2.1.321 — everything else is host/CLI surface with no catalog impact:** Claude
  Fable 5.2 as the default Fable model, a `--settings` flag for `claude remote-control`,
  and a batch of security fixes (MCP OAuth redirect secrets, Bash permission/sandbox
  checks, deny-rule coverage of `cp`/`mv` destinations).
- **2.1.322 — one line, no catalog surface:** fast mode on Vertex (global/us/eu
  regions), a billing/performance feature with no plugin or marketplace surface.
- Nothing in 2.1.321 or 2.1.322 touches the marketplace manifest schema or
  `.agents/skills` frontmatter.

> **Note for maintainers:** this file's version-range sections below jump from
> 2.1.294 – 2.1.300 to this one. The 2.1.301 – 2.1.318 range was validated in
> `platform-targets.json`/`.md` and `CHANGELOG.md` across earlier passes, but a
> matching narrative section was never backfilled here — flagged in this PR's Future
> opportunities rather than reconstructed from memory.

## Claude Code 2.1.294 – 2.1.300

Reviewed for catalog impact against the published changelog, then confirmed live —
this run's runner has the `claude` CLI installed and `claude --version` reports
`2.1.300 (Claude Code)`, matching the target exactly. `validated_against` and
`latest_known` both advance from 2.1.293 to **2.1.300** together — no divergence,
covering seven releases (2.1.294 → 2.1.300; 2.1.297 and 2.1.298 do not exist as public
releases). `make validate`, `make validate-skills`, `make assert-contract`,
`scripts/check-platform-targets.sh --assert-current`, and `claude plugin validate
--strict .` on the marketplace manifest all passed clean against the live 2.1.300 CLI.

- **2.1.294 – 2.1.299: a hook-failure semantics change spanning three releases.** This
  catalog ships no `hooks.json`/`plugin.json` of its own, so the audit ran against the
  sibling plugin repos instead. **2.1.295** added `onFailure: "block"` for command/HTTP
  hooks — a hook that can't start, times out, or exits with an unexpected code now
  blocks the action under that explicit setting, instead of letting it through.
  **2.1.299** then changed the **unset default itself**: an action a plugin hook can
  block is now *refused*, not let through, when the hook can't be handed the call or
  can't hand back an answer. **2.1.294** separately fixed `prompt`/`agent` hooks written
  as natural-language instructions (e.g. "Block commands that...") allowing what they
  should have blocked, and improved how Stop/SubagentStop instruction-style hooks are
  judged. Re-ran `claude plugin validate --strict --json` against all three listed
  plugin repos on the live 2.1.300 CLI as a deeper audit: `tamirs-superpowers`' mod
  (`mod/register.tsx`) still registers its 4 gating hooks (`agent.spawn`,
  `prompt.submit`, `tool.call`, `session.compact`) with no `.catch` — previously a soft
  finding ("fails open or closed depending on the mod runtime's own default"), now
  **resolved by 2.1.299 to fail closed**: a safer default, but an unhandled exception in
  any of those four hooks now blocks an action it would have let through before.
  Documented above in What-you-get as a new warning box, and escalated below under
  Future opportunities for that repo's own nightly — not actionable from this
  manifest-only catalog. Separately, `tamirs-superpowers`' bash `PreToolUse` command
  hooks (`hooks/hooks.json` — e.g. `protect-other-branches.sh` with a 15s timeout) set
  no explicit `onFailure`, so they now also fall under 2.1.299's new fail-closed default
  rather than the old implicit behavior; worth that repo re-checking each hook's timeout
  against its own tolerance for a now-blocking failure.
- **New, undated finding:** `claude plugin validate --strict --json` on the live 2.1.300
  CLI reports a "CLAUDE.md at the plugin root is not loaded as project context" warning
  for all three listed plugin repos (each ships a root `CLAUDE.md` beside
  `.claude-plugin/plugin.json`), which was not present in the 2026-10-07 audit on
  2.1.293 and is not tied to a specific numbered changelog entry in this range.
  `headhunter` still separately carries its 3 pre-existing unknown-field warnings
  (`engines`/`peerDependencies`/`requiredEnvVars`, unchanged); `jose-claudinho` is
  otherwise clean. Flagged for those repos' own maintenance, not actionable here.
- **2.1.300:** Re-ran `claude plugin test .` against `tamirs-superpowers`' mod suite
  live: **21/21 pass**, unchanged from the 2.1.293 run (re-confirmed above in Useful
  flags). Reviewed with no catalog surface: `virtualText` mod decorations,
  `$.ui.view({agentId})`, the new `prompt.change` mod hook (raised when the prompt box's
  text changes without a typed edit), and `updatedInput` from PreToolUse/
  PermissionRequest hooks now being validated like Claude's own input (all mod-dev/hooks
  surface relevant to `tamirs-superpowers`' own mod and hooks, not to this manifest-only
  catalog — worth that repo's own review) — and the removal of the no-op
  `--sandbox`/`--no-sandbox` flags from `claude remote-control` (this catalog's scripts
  never invoke `claude remote-control`).
- **Reviewed with no catalog surface, the rest of the range:** 2.1.295's Program Status
  Protocol (OSC 7501), `$.ui.notify` and mod-`Button` children (mod-dev/terminal-UI
  only), the MCP tool-description cut raised from 2,048 to 16,384 characters and
  claude.ai connectors negotiating MCP protocol 2026-07-28 by default (no `.mcp.json`
  here), and the new `claude plugin validate` advice when a plugin's README has no
  install line (this catalog's own README already has one — confirmed clean, no
  `--strict` exit-code effect either way). 2.1.296's `code` key on the Claude apps
  gateway's `managed.policies[]`, `autoCompactWindow` for subagent frontmatter, the
  default MCP description/instruction limit rising from 2,048 to 4,096 characters, and
  Sonnet 5.5 cache-read repricing (no gateway, subagents, `.mcp.json`, or billing surface
  in this personal, manifest-only catalog). 2.1.299's `$.prompt.media` and
  `$.session.identity()` for managed-settings mods, idle compaction in the terminal,
  `UserPromptSubmit` hooks now running before skill/custom-command expansion, and MCP
  allow rules matching only the exact named server instead of any prefix (no `.mcp.json`
  and no Bash/MCP permission-rule examples anywhere in this catalog's docs — checked
  directly, same reasoning as every prior permission-rule review in this history).
  Platform-specific and host/session/UI-only entries throughout 2.1.294 → 2.1.300 not
  named above have zero marketplace-manifest, plugin-source, or skill-loading surface.

None of the 2.1.294 → 2.1.300 delta requires a manifest schema or field change.

## Claude Code 2.1.287 – 2.1.293

Reviewed for catalog impact against the published changelog, then confirmed live —
this run's runner has the `claude` CLI installed and `claude --version` reports
`2.1.293 (Claude Code)`, matching the target exactly. `validated_against` and
`latest_known` both advance from 2.1.286 to **2.1.293** together — no divergence,
covering seven releases in one pass. `make validate`, `make validate-skills`, `make
assert-contract`, `scripts/check-platform-targets.sh --assert-current`, and `claude
plugin validate --strict .` on the marketplace manifest all passed clean against the
live 2.1.293 CLI.

- **2.1.287: Claude Mods.** A new plugin component type — a mod runs in-process on
  Claude Code and the Claude Desktop Code tab, able to draw a pane or the band above
  the prompt and react to state the host pushes, none of which a bash hook can do.
  This catalog ships no `plugin.json` of its own, so it cannot carry a mod directly,
  but `tamirs-superpowers` already does (`mod/register.tsx`). Re-cloned that repo
  (read-only) and ran `claude plugin test .` live: **21/21 mod tests pass** on
  2.1.293. Documented above under What you get. The same release's MCP server URL
  prompts/elicitation (`bareElicitationCapability`) and `alwaysLoad:false` semantics
  change have no surface here — this catalog ships no `.mcp.json`.
- **2.1.289: `claude plugin validate` no longer skips a plugin folder that also holds
  a marketplace manifest.** This is directly relevant to all three listed plugin
  repos — each ships both `.claude-plugin/plugin.json` and
  `.claude-plugin/marketplace.json` side by side, for the standalone install path
  documented below. Re-ran `claude plugin validate --strict --json` against each repo
  on this fixed CLI: `headhunter` still carries its 3 pre-existing unknown-field
  warnings (`engines`/`peerDependencies`/`requiredEnvVars`, unchanged from the last
  pass); `tamirs-superpowers` and `jose-claudinho` are clean. As part of the same
  audit, the `tamirs-superpowers` hooks.json issue flagged as a Future opportunity in
  the prior (2.1.282 – 2.1.286) pass below — 27 warnings for an unquoted
  `${CLAUDE_PLUGIN_ROOT}` — is now **confirmed fixed upstream**: zero warnings.
- **2.1.290: `claude plugin validate --json` gating-hooks report.** Each gating hook a
  plugin registers now lists whether it has a `.catch`. Empty for this catalog's own
  manifest (no `plugin.json` here); run as a deeper audit against
  `tamirs-superpowers`' mod, which surfaced **4 gating hooks with no `.catch`**
  (`agent.spawn`, `prompt.submit`, `tool.call`, `session.compact`) — flagged below
  under Future opportunities, since the fix belongs in that repo, not this one.
- **2.1.292: three catalog-relevant changes.**
  1. Plugin/skill names over 256 characters are now ignored at load time. Checked
     every name in this catalog's manifest and all three plugin repos' own manifests
     — the longest is `tamirs-superpowers` at 19 characters, far under the cap.
  2. `claude plugin test` now fails when an `expect` inside a mod's hook test fails,
     instead of passing silently — re-ran it live against `tamirs-superpowers`' mod
     suite (the only one of the three with a mod): 21 pass, 0 fail.
  3. `claude plugin install --marketplace <source>` now adds that marketplace first
     if it isn't already added, instead of only selecting among marketplaces already
     added. Documented above in Useful flags as a new one-step install path.
  Reviewed with no catalog surface: the `prompt.autocomplete` mod event, prompt
  caching in `$.model.complete`, workflow agents in the `agent.spawn` mod hook (all
  mod-dev-only), and the stdio MCP protocol-negotiation default change (no `.mcp.json`
  here).
- **2.1.293:** Reviewed with no catalog surface: Claude Haiku 5.5 and `agentType` in
  `subagentStatusLine` (host/session-side); `isDeferred` on `$.tool.register` for mods
  (relevant to a mod registering its own tools — `tamirs-superpowers`' mod registers
  none today); the HTTP MCP memory-leak fix (this catalog ships no `.mcp.json`
  anywhere, and none of the three listed plugins' own manifests declare an HTTP MCP
  server either, per a `grep` of their `plugin.json`/`.mcp.json` files during this
  pass).
- **2.1.288 and 2.1.291:** reviewed, no catalog-facing entries. 2.1.288 added
  `$.ui.selection()` (mod API), built-in `gh api` for cloud sessions, and
  `--max-findings` for `/code-review` — all host/mod-dev-side. 2.1.291 shipped bug
  fixes only.

Codex, Cursor, and OpenCode values in this shared platform-target file are untouched
by this pass. See `docs/engineering/build-and-release/platform-targets.md` for the
machine-readable `verification_method` this section summarizes.

## Claude Code 2.1.282 – 2.1.286

Reviewed for catalog impact against the published changelog, then confirmed live —
this run's runner has the `claude` CLI installed and `claude --version` reports
`2.1.286 (Claude Code)`, matching the target exactly. `validated_against` and
`latest_known` both advance from 2.1.281 to **2.1.286** together — no divergence,
covering five releases in one pass. `make validate` (regenerate + validate manifests,
`make agent:check`, 3 plugins in sync, no drift), `make validate-skills` (`claude plugin
validate --strict --json .agents/skills`), `scripts/check-platform-targets.sh
--assert-current`, and `claude plugin validate --strict .` on the marketplace manifest
all passed clean against the live 2.1.286 CLI.

- **2.1.282:** Fixed `claude plugin uninstall` silently deleting a plugin's saved
  options/secrets when its settings file still enabled it or couldn't be read. Documented
  above under Uninstall and as a new troubleshooting row.
- **2.1.283:** Added two `claude plugin validate` checks: a `marketplace.json` entry
  naming a plugin/marketplace Claude Code can't actually install now fails validation
  instead of passing silently, and a plugin declaring `outputStyles`/`themes`/`monitors`/
  `lspServers` paths that are missing or outside its own directory is now caught too.
  Re-ran `claude plugin validate --strict .` against this catalog's own manifest (clean)
  and, as an audit, against all three listed plugin repos' `plugin.json` (read-only
  clones; no findings — none declare those fields). Documented in
  `docs/agent-guidelines/testing.md` and as a new troubleshooting row. Also fixed
  `claude plugin details` showing 0 MCP servers for a plugin that declares them in
  `plugin.json`, `claude plugin marketplace remove` now listing which installed plugins
  it removed, and plugins with no `version` field (all three of this catalog's) restoring
  at their source's newest commit rather than the installed one when the cache is
  missing — all host-lifecycle behavior already matching how this catalog's plugins
  track their source branch, so nothing changed in practice.
- **2.1.284:** Improved `claude plugin marketplace add` to say when it replaces a
  marketplace already added under the same name from a different source, and how to undo
  it — documented as a new troubleshooting row. Also fixed a `sparsePaths` marketplace
  cloning empty and replacing a working local copy on older git (this catalog's manifest
  sets no `sparsePaths` — checked via `grep`) and a failed first `claude plugin install`
  leaving the plugin enabled when a dependency's version range couldn't be met (this
  catalog's one cross-marketplace dependency, `allowCrossMarketplaceDependenciesOn:
  [superpowers-dev]`, has never hit this path in review).
- **2.1.285:** Added **`claude plugin install --config <server>.<key>=<value>`** and
  **`claude plugin configure <plugin>`**, documented above in Useful flags — the most
  directly useful addition in this range, since it lets a bundled `.mcpb` MCP server's
  settings be set at install time instead of a separate Configure step, and
  `--values-stdin` gives a non-interactive, shell-history-safe way to set them. Noted in
  `docs/agent-guidelines/security.md`. Also fixed plugin/marketplace installs over SSH
  ignoring `GIT_SSH`/`core.sshCommand` (new troubleshooting row), `claude plugin disable`/
  `enable` with a full `name@marketplace` id touching a settings entry in the wrong
  letter case (this catalog's own name and all three plugin names are already
  consistently lowercase), and improved marketplace git-address-refused and
  git-URL-validation error messages (this catalog's sources are the credential-free
  `github`+`repo` shorthand, never a raw URL, so these messages were never triggered by
  this catalog's own entries either way).
- **2.1.286:** Fixed plugin errors for a marketplace Claude Code refuses to load to say
  why and how to fix it instead of "not found" — a refinement of the existing
  `Marketplace file not found` troubleshooting row above. Changed plugin installs to
  refuse npm sources that are git repositories or folders and to install plugin
  dependencies only from registry packages — this catalog's manifests use only `github`
  sources (AGENTS.md: "Never change `source: github`"), so unaffected.

The remaining 2.1.282 – 2.1.286 entries (Claude Sonnet 5.5's later refinements, the
permission-prompt/list/scrollbar and `/hooks`/`/theme` UI polish, retry/fallback/
auth/MCP-connection fixes, Remote Control, sandbox, vim mode, and the VSCode/Cloud
sessions/Claude Tag/Code Review platform-specific items) are host/session/UI-side with
zero marketplace-manifest, plugin-source, or skill-loading surface. Nothing in this range
requires a manifest schema or field change.

## Claude Code 2.1.281

Reviewed for catalog impact against the published changelog, then confirmed live —
this run's runner has the `claude` CLI installed and `claude --version` reports
`2.1.281 (Claude Code)`, matching the target exactly. `make validate` (regenerate +
validate manifests, `make agent:check`, 3 plugins in sync, no drift),
`make validate-skills` (`claude plugin validate --strict --json .agents/skills`), and
`scripts/check-platform-targets.sh --assert-current` were all re-run against that live
CLI and passed clean, as did `claude plugin validate --strict .` on the marketplace
manifest. `validated_against` and `latest_known` both advance from 2.1.280 to **2.1.281**
together — no divergence.

- Fixed `claude plugin update` failing for project-scoped plugins when `--scope` is
  omitted — it now resolves the scope the plugin is installed at. Documented above in
  Update.
- Added **`claude plugin validate` checks** relevant to anyone maintaining one of the
  three catalog plugins: a warning when a shell-form hook leaves `${CLAUDE_PLUGIN_ROOT}`
  unquoted (it breaks on plugin paths with spaces; quote it or use exec form
  `{"command": ..., "args": [...]}`), MCP server checks on `.mcp.json` (entries silently
  dropped at load, undeclared `${user_config.*}` references, insecure URLs), and
  `privacyPolicyUrl`/`supportUrl`/other listing metadata in `plugin.json` are no longer
  reported as unknown fields. Plugin hook-failure errors also now name the offending
  plugin. This catalog ships no `hooks.json`, `.mcp.json` or `plugin.json` (checked with
  a repo-wide `find`) and its manifest carries no `privacyPolicyUrl`/`supportUrl`
  workaround, so nothing here is flagged — the checks apply to the plugin repos. See
  `docs/agent-guidelines/testing.md`.
- Fixed `--plugin-dir` on a folder of plugins that also has a
  `.claude-plugin/marketplace.json` loading one empty plugin, and `--channels` plugin
  entries now requiring the installed plugin's name to match as well as its marketplace.
  This catalog is added with `marketplace add`, not `--plugin-dir`, so neither changes
  its install flow; anyone testing it locally with `--plugin-dir` on a checkout should
  use 2.1.281+.
- Fixed `claude plugin uninstall` refusing to remove a disabled project-scope plugin, and
  `known_marketplaces.json` recording a marketplace as refreshed when its remote was
  unreachable and `CLAUDE_CODE_PLUGIN_KEEP_MARKETPLACE_ON_FAILURE` kept the old clone —
  host-side lifecycle fixes with no manifest surface.
- Skills synced from claude.ai now show by short name (not `anthropic-skills:<name>`) in
  `/`, `/skills`, `/context` and `/plugin` when no other command uses it — display only;
  this catalog's own skill is a plain repo skill.
- Added `"attribution": false` in `settings.json`, `--agents` JSON-file support,
  `mcp_tool` hooks waiting for MCP connect on blocking events, and `/batch` with a
  WorktreeCreate hook. Reviewed: this repo commits no Claude Code settings (its commit
  convention keeps the `Co-Authored-By` trailer), ships no subagents and no hooks, so
  nothing to adopt here.

The rest of 2.1.281 (Claude apps gateway `assume_role`/`guardrail`/telemetry config,
auto mode and dangerous-`rm` changes, session-resume and prompt-cache fixes, `/plugin`
and list-UI polish, vim mode, and the VSCode/web/Claude Tag/Code Review items) is
host/session/UI-side with zero marketplace-manifest, plugin-source, or skill-loading
surface. Nothing in 2.1.281 requires a manifest schema or field change.

## Claude Code 2.1.280

Reviewed for catalog impact against the published changelog, then confirmed live —
this run's runner has the `claude` CLI installed and `claude --version` reports
`2.1.280 (Claude Code)`, matching the target exactly. `make validate` (regenerate +
validate manifests, `make agent:check`, 3 plugins in sync, no drift) and
`make validate-skills` (`claude plugin validate --strict --json .agents/skills`) were
both re-run against that live CLI and passed clean, as was
`scripts/check-platform-targets.sh --assert-current`. `validated_against` and
`latest_known` both advance from 2.1.278 to **2.1.280** together — no divergence.
2.1.279 shipped no published changelog entry, so the reviewed delta is 2.1.278 → 2.1.280
directly.

- Added **Claude Opus 5.5** as the new default Opus model, and mouse support to more
  lists including `/skills list` and the `/plugin` skill state options — both host/model
  changes with no marketplace-manifest, plugin-source, or skill-loading surface here.
- Fixed `installed_plugins.json` keeping the **install-time commit** after updating a
  plugin installed from a GitHub repository — documented above in Update, since all
  three of this catalog's plugins use `github` sources and are exactly the install shape
  this fix applies to.
- Fixed skills in `~/.claude/skills/` being wrongly moved to `.trash/` when a
  `manifest.json` listed their names. Checked this repo end to end: no `manifest.json`
  exists anywhere in this tree (`.agents/skills/run-plugins-catalog/` ships only a
  `SKILL.md`, and none of the three plugin manifests this catalog points to are
  `manifest.json`-named), so this catalog itself never triggered the bug — but it's
  worth flagging for anyone packaging a plugin skill with a `manifest.json` alongside it
  (see `docs/agent-guidelines/security.md`).
- Fixed a disabled skill showing the same red ✘ as a failed-to-load plugin — a disabled
  skill now shows a dim ◯ instead, distinguishing "you turned this off" from "this
  failed to load." Fixed `/plugin`/`/skills`/`/mcp` search-box and `⚠`-vs-`△` icon
  display inconsistencies. All four are terminal-UI-only fixes with nothing for this
  catalog's docs to change — this guide never depicted or relied on those glyphs.

Nothing in 2.1.280 requires a manifest schema or field change, and nothing new was
adopted beyond documenting the `installed_plugins.json` commit fix above.

## Claude Code 2.1.275 – 2.1.278

Reviewed for catalog impact against the published changelog on 2026-09-20 (no `claude`
CLI on that run's runner). Confirmed live the following run, 2026-09-21 — that runner had
the `claude` CLI installed and `claude --version` reported `2.1.278 (Claude Code)`,
matching the target exactly; `make validate` (regenerate + validate manifests,
`make agent:check`, 3 plugins in sync, no drift) and `claude plugin validate --strict
--json .agents/skills` (via `make validate-skills`) both passed clean against that live
CLI. `validated_against` and `latest_known` both advance from 2.1.274 to **2.1.278**
together (no divergence).

- **2.1.275** added `/plugin install <plugin> --marketplace <source>` for explicit
  marketplace targeting — documented above in Useful flags. It also extended syncing of
  skills/plugins enabled on the claude.ai account from cloud-session-only to **terminal**
  sessions too, with `syncClaudeAiSkills`/`syncClaudeAiPlugins` opt-outs — documented
  above alongside the existing 2.1.239 `@synced` section. Two more 2.1.275 fixes were
  reviewed and found not applicable: a fix for plugin/marketplace messages leaking
  secrets or tokens embedded in URLs (this catalog's manifests use the credential-free
  `github`+`repo` shorthand, never a raw URL with embedded credentials — the same
  reasoning as the 2.1.268 git-source-URL redaction finding) and a fix for `claude plugin
  marketplace update` deleting the local copy of a marketplace on a failed fetch (no
  report of this affecting `tamirs-marketplace` specifically; the fix is a pure
  reliability improvement to a command this guide's Update section already documents).
- **2.1.276** shipped no itemized changelog entries beyond bug fixes and reliability
  improvements — reviewed, nothing to adopt, matching the
  2.1.264/2.1.266/2.1.270/2.1.272 fix-only precedent noted in earlier entries below.
- **2.1.277** added **AGENTS.md as a fallback for CLAUDE.md** — in a project with no
  CLAUDE.md, Claude Code now reads AGENTS.md instead. This repo ships both: `AGENTS.md`
  is canonical and `CLAUDE.md` imports it with `@AGENTS.md` (see AGENTS.md's own header),
  so nothing changes for contributors working in this repo — CLAUDE.md is present and
  still wins — but it's worth knowing that AGENTS.md is now read directly by Claude Code
  on any project that has no CLAUDE.md of its own, not only via an explicit import. 2.1.277
  also **removed the deprecated TaskOutput tool**, a breaking change for any skill, hook,
  or agent still referencing it. Searched this catalog's entire tree (`search_code` for
  `TaskOutput` across every file) and found zero references — the `run-plugins-catalog`
  skill and every doc here are unaffected. The remaining 2.1.277 entries are a batch of
  `claude plugin install`-related bug fixes (reinstalling a plugin version already in
  use, `/plugin` stripping terminal control characters, property-named plugins/skills
  crashing `/plugin`, an uninstalled plugin reappearing as a failed row, a plugin's
  commit not being recorded in `installed_plugins.json`, and a plugin reload preview
  leaving an unpacked copy behind) — all host-side install-flow fixes with no
  marketplace-manifest or skill-loading surface for this catalog to act on.
- **2.1.278** changed Auto mode's default classifier for API/Enterprise/Bedrock/Vertex/
  Foundry/gateway users to the server-side one (removing billing for classifier
  overhead), with `CLAUDE_CODE_AUTO_MODE_SERVER=0` as an opt-out on Bedrock/Vertex/
  Foundry/gateways, plus a new "Auto mode server" row in `/status`. A billing/runtime
  change with zero marketplace-manifest, plugin-source, or skill-loading surface for a
  manifest-only catalog like this one.

None of 2.1.275 through 2.1.278 requires a manifest schema or field change.
`claude plugin validate --strict --json .agents/skills` could not be re-run live this
cycle (no CLI on the runner) — CI's `skill-validate` job runs it for real on every push —
so this run instead re-ran the structural checks (`scripts/validate-marketplaces.py`:
JSON schema plus plugin-name parity across the three generated manifests) locally
against the updated files, and they passed. Nothing to adopt beyond the documented
`--marketplace` flag and the terminal-sync opt-out above.

## Claude Code 2.1.274

Reviewed for catalog impact, with a **live 2.1.274 CLI** available this run (`claude
--version` on the runner reports `2.1.274 (Claude Code)`) — matching the target exactly.
`validated_against` and `latest_known` both advance from 2.1.273 to **2.1.274** together
(no divergence). 2.1.274 shipped exactly four changelog entries; reviewed all of them
directly for catalog surface:

- **Git LFS files in plugin/marketplace clones now stay pointers instead of
  downloading.** This catalog carries no LFS-tracked assets — checked via `git lfs
  ls-files` (empty output) and confirmed there is no `.gitattributes` file in the repo —
  so this change has no effect here.
- **Fixed a plugin loaded from a `.zip` being served from a stale extraction after
  overlapping reloads.** Every plugin entry in `.claude-plugin/marketplace.json` uses
  `"source": "github"` — AGENTS.md's Off-limits section forbids changing that — so the
  `.zip`/archive install path this bug affected is never exercised by this catalog.
- **Fixed plugins with a top-level `$schema` key in `hooks/hooks.json` wrongly showing an
  'unknown key' notice.** Checked directly: this repo ships no `hooks.json` file
  anywhere (confirmed with a GitHub code search and a repo-wide `find`). The
  `run-plugins-catalog` skill's own frontmatter carries an empty `hooks: {}` map, a
  different and unrelated field, so this fix has nothing to touch here.
- **Added `CLAUDE_CODE_MCP_STARTUP_WAIT_MS`.** Tunes how long Claude Code waits for an
  MCP server to finish starting before giving up. This catalog defines no MCP servers of
  its own — the "MCP server stubs" mentioned in the plugin table above belong to the
  `tamirs-superpowers` plugin's own repository, not to this manifest-only catalog.

None of the four touch marketplace-manifest, plugin-source, or skill-loading behavior in
a way this catalog can act on. `claude plugin validate --strict --json .agents/skills`
(piped through `scripts/report-skill-validation.py`) and a full `make validate`
(regenerate + validate manifests, `make agent:check`, 3 plugins in sync, no drift) both
passed clean against the live 2.1.274 CLI. Nothing to adopt beyond the version bump.

## Claude Code 2.1.273

Reviewed for catalog impact, with a **live 2.1.273 CLI** available this run (`claude
--version` on the runner reports `2.1.273 (Claude Code)`) — matching the target exactly,
unlike the prior run (see the 2.1.272 entry below), which was one release behind the
runner's live CLI and had to fall back to a changelog-based review. `validated_against`
and `latest_known` both advance from 2.1.272 to **2.1.273** together (no divergence).

Every item in 2.1.273's New Features section restates or extends something already
reviewed in the 2.1.271 delta below — gateway hint request headers
(`x-claude-code-request-class` etc.), an MCP-server-disconnect notification, forking a
`--remote-control`/`/remote-control` session, Remote Control fast mode, `/config` panel
mouse support, `claude self-hosted-runner --drain-marker-file`, per-command
`allowed_domains` on Bash/PowerShell/Monitor in auto mode, `omitClaudeMd`,
`--accept-command <sha256>` (already adopted and documented above in Useful flags as of
2.1.271), the `modelPricing`/gateway `pricing` multiplier, and a Bedrock/Vertex/
Foundry/gateway spinner tip. None of these are new surface for this personal,
manifest-only catalog — checked again rather than assumed, the same reasoning from the
2.1.271 review below still applies (no managed MCP config, no custom/plugin subagents, no
Bash permission-rule examples in this repo's docs, no gateway/chargeback pricing).

None of 2.1.273's Bug Fixes, Improvements, or Changes entries touch marketplace-manifest,
plugin-source, or skill-loading behavior. Checked directly for the two closest
candidates:

- **Skills synced from claude.ai staying available after an organization turns Skills
  off (now moved to the recoverable trash).** This catalog's own skill
  (`.agents/skills/run-plugins-catalog`) is a plain repo skill, never synced from
  claude.ai — matching the existing 2.1.269 `anthropic-skills:<name>` finding above — so
  this fix changes nothing here.
- **Sign-in with a Claude account now also requests access to your claude.ai plugins.**
  An account-authorization-scope change with no marketplace-manifest or install-flow
  effect: it governs what a signed-in *session* can reach on claude.ai, not what this
  catalog publishes or how `claude plugin marketplace add` resolves it.

Everything else in 2.1.273 — the reverted 2.1.268 Read/Edit-deny-rule-on-unanalyzable-
Bash-lines change, the context-meter/auto-compact miscount fix, the doubled-ellipsis
spinner fix, `/tui` restart fix, scheduled-task worktree-copy fix, SDK/stream-json
subagent-backgrounding fix, `/login`/`/upgrade`/Bedrock-Vertex-Foundry credential-message
improvements, `OTEL_LOG_TOOL_DETAILS` real-name tagging, `/bug`/`/feedback` payload
trimming, the auto-mode local-classifier default on Bedrock/Vertex/Foundry, and the full
VSCode/Windows/Claude-Code-on-the-web/Claude-Tag/Code-Review platform-specific list — is
host/session/editor/chat-app-side with zero marketplace-manifest, plugin-source, or
skill-loading surface. `claude plugin validate --strict --json .agents/skills` (piped
through `scripts/report-skill-validation.py`) and a full `make validate` (regenerate +
validate manifests, `make agent:check`, 3 plugins in sync, no drift) both passed clean
against the live 2.1.273 CLI. Nothing to adopt beyond the version bump.

## Claude Code 2.1.272

Reviewed for catalog impact against the published changelog. `validated_against` and
`latest_known` both advance from 2.1.270 to **2.1.272** together (no divergence). This
run's runner has a live `claude` CLI, but it already reports `2.1.273 (Claude Code)` —
one release ahead of this target — so it was used only to re-run `claude plugin validate
--strict --json .agents/skills` and a full `make validate` as a regression check (both
passed clean), not as live evidence about 2.1.271/2.1.272 behavior specifically; that
review is changelog-based, following the same distinction the 2.1.258 entry below draws
between a changelog-reviewed `latest_known` bump and a live-CLI `validated_against` one.
2.1.272 itself shipped only "bug fixes and reliability improvements," with no itemized
changelog entries — reviewed, nothing to adopt, matching the
2.1.226/.../2.1.263/2.1.264/2.1.266 fix-only precedent.

## Claude Code 2.1.271

Reviewed for catalog impact against the published changelog (see the 2.1.272 entry above
for why this wasn't a live-CLI run at the exact target version). One item is directly
relevant and documented:

- **`--accept-command <sha256>` added to `claude plugin install` and `claude plugin
  update`.** Accepts exactly the command a previous `--json` run displayed, instead of
  the broader `-y`. Documented above in Useful flags, alongside the existing 2.1.268
  `--json` note this pairs with naturally — a contributor scripting a catalog install
  smoke test can review the exact command once and then pin acceptance to it.

Reviewed and found not applicable to this catalog, each checked directly rather than
assumed:

- **Enterprise `managed-mcp.json` parse-failure fix.** An unreadable or unparseable
  `managed-mcp.json` now keeps exclusive MCP control (user, project, and plugin servers
  don't load) and warns at startup, instead of being silently ignored. This personal
  catalog configures no `managed-mcp.json` and no managed MCP servers at all (checked via
  `grep` — the only existing mention of `managed-mcp.json` anywhere in this repo's docs
  is the unrelated 2.1.259 `allowedMcpServers` scoping note above), so neither the old
  silent-ignore bug nor the new warn-and-keep-control behavior was ever exercised here.
- **`omitClaudeMd` added to agent frontmatter and `--agents` JSON.** Lets a custom or
  plugin subagent run without loading user/project/local `CLAUDE.md` files. This catalog
  ships no custom or plugin subagents of its own — only the `run-plugins-catalog`
  contributor skill — so there is no agent frontmatter here for the new field to apply
  to.
- **Per-command `allowed_domains` on Bash, PowerShell, and Monitor in auto mode with
  sandboxing.** This catalog's own scripts (`scripts/*.sh`, `scripts/*.py`) run local
  checks only and declare no network-domain requirements of their own, and this guide
  documents no Bash permission-rule examples for a consuming user to update either.
- **`modelPricing`/gateway `pricing` multiplier above 1, up to 10.** No gateway or
  internal-chargeback configuration exists for this personal catalog.

Everything else in 2.1.271 — Remote/self-hosted-runner fast mode and
`--drain-marker-file`, `/config` panel mouse support, the org-policy-cache and
tool-list-refresh fixes, the `ANTHROPIC_UNIX_SOCKET` local-proxy fix, the cloud-session
subagent hand-back schema-validation fix, the `/fast` fixes, the long run of
Bash-permission-check/`git`/sandbox fixes (none touch this repo's own
permission-rule-free docs), the MCP OAuth/tool-search/reconnect fixes, cross-session
delivery notices, the background-command double-start fix, the
`/model`/`/reload-skills`/`/resume`/`/teleport`/`--resume` fixes, the artifact-watching
and Markdown-artifact-rendering improvements (this catalog publishes no artifacts of its
own), terminal/rendering/spinner/hook-feedback polish, dynamic-workflow pause/resume,
the Claude in Chrome messaging fix, and `claude mcp serve` progress pings — is
host/session/CI-side with zero marketplace-manifest, plugin-source, or skill-loading
surface.

## Claude Code 2.1.270

Reviewed for catalog impact, with a live 2.1.270 CLI available this run (`claude
--version` on the runner reports `2.1.270 (Claude Code)`), continuing the run of
live-CLI validation since 2.1.257. `validated_against` and `latest_known` both advance
from 2.1.268 to **2.1.270** together (no divergence), covering the 2.1.269 → 2.1.270
delta. 2.1.270 itself is a **compatibility-only** release: it ships exactly one fix — read-only
git commands in the Bash tool unexpectedly asking for permission again after a session
had been running for a while, a regression introduced in 2.1.269 — with no
marketplace-manifest, plugin-source, or skill-loading surface. Reviewed and confirmed:
nothing to adopt beyond the version bump. `claude plugin validate --strict --json
.agents/skills` (piped through `scripts/report-skill-validation.py`) and a full `make
validate` (regenerate + validate manifests, `make agent:check`, 3 plugins in sync, no
drift) both passed clean against the live 2.1.270 CLI.

## Claude Code 2.1.269

Reviewed for catalog impact, with a live 2.1.269 CLI available immediately before the
2.1.270 run above. Two items are directly relevant and documented:

- **`claude plugin eval`.** A new subcommand that runs a plugin's own eval suite against
  Claude Code and produces a scored, reproducible JSON+HTML report. Documented above in
  Useful flags — this is exactly the kind of check a plugin marketplace/catalog like this
  one benefits from pointing contributors at, even though none of the three plugins here
  ship an eval suite of their own yet.
- **SECURITY: plugin archives extracted for a session could be readable by other local
  users, keep world-writable bits, or leave stale files surviving re-extraction.** Fixed
  in 2.1.269. Documented in `docs/agent-guidelines/security.md` as a defense-in-depth
  entry alongside the existing git-source-URL redaction rule — this catalog's three
  manifests use only `github` sources (never `archive` sources) today, so no plugin
  installed from here was ever exposed either way, but the note stands for any future
  `archive`-source entry.

Reviewed and found not applicable, each checked directly rather than assumed: a deny/ask
permission rule starting with a bare `!` leaking beyond its settings source (now
ignored) — this catalog documents no `Read()`/`Edit()` permission-rule examples anywhere
(checked via `grep`), matching the precedent set for the 2.1.259/2.1.260 permission-rule
items; **organization plugins loaded via managed settings not loading in headless
sessions** — no managed-org marketplace or `enabledPlugins` configuration exists for this
personal catalog, matching the existing 2.1.261 `@synced`-plugin note; plugin
`headersHelper` consent prompts showing a misleading URL path — none of this catalog's
three manifests use `headersHelper` today (checked via `grep`), so the display fix
changes nothing here, though the `headersHelper` section above covers the mechanism
generally for a future private/token-gated entry; plugin errors showing `[redacted URL]`
for Windows paths starting with `@` — this catalog ships no Windows-specific paths or
scripts; the `Edit()`/write-path/`tee` permission-interaction fix — no plugin source
lives in this repo for that fix to touch; and the attribution-reminder overriding
CLAUDE.md/memory attribution rules — this repo's own `CLAUDE.md`/`AGENTS.md` attribution
guidance was never affected, since no managed-settings attribution override is configured
here. Also reviewed: **skills synced from claude.ai in cloud sessions are now named
`anthropic-skills:<name>`** (bare name still resolves if unambiguous) — this catalog's
own skill (`.agents/skills/run-plugins-catalog`) is a plain repo skill, not an
Anthropic-authored skill, and it is never cloud-synced, so the new naming convention
doesn't change anything here; neither `docs/agent-guidelines/style.md` nor this guide
claimed otherwise. Everything else in 2.1.269 — `/output-style [name]` over Remote
Control and cloud/headless sessions, the Bash tool file-change diff
(`bashEditDiffEnabled`), `OTEL_METRICS_INCLUDE_REPOSITORY`,
`CLAUDE_CODE_GATEWAY_MODEL_DISCOVERY_TIMEOUT_MS`, `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS`,
the `/focus` spinner tip, and `/ultrareview --post` posting a PR comment directly instead
of a second cloud session — is host/session/CI-side with zero marketplace-manifest,
plugin-source, or skill-loading surface. `claude plugin validate --strict --json
.agents/skills` and a full `make validate` both passed clean against the live 2.1.269
CLI.

## Claude Code 2.1.268

Reviewed for catalog impact, with a live 2.1.268 CLI available this run (`claude
--version` on the runner reports `2.1.268 (Claude Code)`), continuing the run of
live-CLI validation since 2.1.257. `validated_against` and `latest_known` both advance
from 2.1.267 to **2.1.268** together (no divergence), covering the single-release
2.1.267 → 2.1.268 delta. Three items are directly relevant and documented:

- **`--json` added to `claude plugin install`, `uninstall`, `update`, `enable`, and
  `disable`.** Every plugin lifecycle subcommand now has machine-readable output, not
  just `claude plugin validate` (2.1.259) and `claude plugin list` (already JSON-capable
  for longer). Documented above in Useful flags, since a contributor scripting a catalog
  install smoke test can now check a structured result instead of parsing text.
- **`errorDetails`/`noteDetails` added to each `claude plugin list --json` row.** Gives a
  specific, structured reason when a catalog plugin fails to load or carries a note,
  instead of only a pass/fail row. Documented above in Useful flags and added as a new
  Troubleshooting row.
- **`/plugin` install/enable/disable now take effect on menu close, with no
  `/reload-plugins` needed afterwards.** Before 2.1.268, only a fresh `/plugin install`
  activated instantly (since 2.1.221); enabling or disabling a plugin from the menu could
  still need a reload. Documented above alongside the existing instant-activation note.

Also reviewed and found not applicable, each checked directly rather than assumed:
`claude plugin validate` rejecting a plugin path whose directory name begins with two
dots — this catalog's entries are always `github` sources, never local directories, so no
plugin path here can begin with dots; a default monitors file or root `SKILL.md` silently
skipped when it couldn't be checked — re-ran `claude plugin validate --strict --json
.agents/skills` live against the 2.1.268 CLI and it reports `"success": true` with an
empty `contents` array, so this catalog's root `SKILL.md` was already checked cleanly
either way, before and after the fix; **SECURITY: plugin and marketplace errors no longer
show a token or password from a git source URL** — noted in
`docs/agent-guidelines/security.md` as a defense-in-depth confirmation, since this
catalog's three manifests already use the credential-free `github`+`repo` shorthand
rather than a raw clone URL, so no entry here was ever exposed either way; the Claude
apps gateway `pricing:` and `gatewayInternalNetworks` additions and `claude
self-hosted-runner --remove-session-state` — no gateway or self-hosted runner is
configured for this personal catalog; and `configDirectory` added to `claude auth status
--json` — no script here calls `claude auth status`. Everything else in 2.1.268 (Fable
long-context 429 messaging, workload identity federation, MCP OAuth port binding,
`/compact` summary and resume-ordering fixes, terminal/VSCode/Slack/Chrome/Remote-Control
UI polish) is host/session/UI-side with zero marketplace-manifest, plugin-source, or
skill-loading surface. `claude plugin validate --strict --json .agents/skills` (piped
through `scripts/report-skill-validation.py`) and a full `make validate` (regenerate +
validate manifests, `make agent:check`; 3 plugins in sync, no drift) both passed clean
against the live 2.1.268 CLI. No new manifest schema or field change was required.

## Claude Code 2.1.267

Reviewed for catalog impact, with a live 2.1.267 CLI available this run (`claude
--version` on the runner reports `2.1.267 (Claude Code)`), continuing the run of
live-CLI validation since 2.1.257 and closing the 2.1.264 → 2.1.267 gap since the
last review. Both `validated_against` and `latest_known` advance from 2.1.263 to
**2.1.267** together (no divergence). 2.1.264 and 2.1.266 shipped no itemized
changelog entries beyond "bug fixes and reliability improvements" — reviewed,
nothing to adopt, matching the 2.1.226/.../2.1.263 fix-only precedent. Items from
2.1.265 and 2.1.267 were checked directly against this repo rather than assumed:

- **`/plugin` Discover/Browse missing description for marketplace-only plugins,
  fixed (2.1.265).** Before 2.1.265, browsing a plugin that exists only as a
  marketplace entry (not yet installed) could show no description at all.
  Directly relevant here — re-confirmed all three of this catalog's entries
  (`tamirs-superpowers`, `jose-claudinho`, `headhunter`) carry a real one-line
  `description` in `.claude-plugin/marketplace.json`, so every catalog entry
  benefits from the fix rather than showing blank.
- **Marketplace entry description now takes priority over the plugin's own
  `plugin.json` description (2.1.265).** Plugin display metadata now prefers the
  marketplace entry's own `description` field. This makes the descriptions in
  `.claude-plugin/marketplace.json` — not whatever each plugin repo's own
  `plugin.json` declares — the text Claude Code actually shows when browsing this
  catalog. Noted in `docs/agent-guidelines/style.md`. Checked (via `grep`) that
  nothing in this repo's own docs claimed the opposite — nothing needed
  correcting.
- **SECURITY fixes: a plugin path containing a backslash bypassing the symlink
  containment check (2.1.265), and a marketplace entry path containing a
  backslash bypassing the containment check (2.1.267).** Checked directly: `grep`
  for a backslash across all three manifests (`.claude-plugin/marketplace.json`,
  `.agents/plugins/marketplace.json`, `.cursor-plugin/marketplace.json`) found
  zero hits, and `find . -type l` confirms this repository has no symlinks
  anywhere. Not applicable on both counts — this catalog was never in the
  affected path.
- **`--plugin-dir` for multi-plugin local hot-reload (2.1.265).** A new flag
  pointing at a folder of plugins for local dev/testing. Marginally relevant to
  how a contributor might test this catalog's entries locally, but this repo's
  own contributor workflow (`make install` / `make validate`) never drives Claude
  Code against a local plugin folder, so nothing here changes.

Also reviewed and found not applicable: plugin directories starting with `..`
wrongly refused as outside root (2.1.265) — this catalog's entries are always
`github` sources, never local directories; and a plugin's default component
folder that can't be checked due to a symlink loop being silently skipped
(2.1.265) — no symlinks anywhere in this repo (confirmed above). `claude plugin
validate --strict --json .agents/skills` and a full `make validate` (regenerate +
validate manifests, `make agent:check`, 3 plugins in sync, no drift) both passed
clean against the live 2.1.267 CLI.

## Claude Code 2.1.263

Reviewed for catalog impact, with a live 2.1.263 CLI available this run (`claude
--version` on the runner reports `2.1.263 (Claude Code)`). 2.1.263 shipped only "bug
fixes and reliability improvements," with no itemized changelog entries — reviewed,
nothing to adopt, matching the 2.1.226/2.1.240/.../2.1.258 fix-only precedent. Both
`validated_against` and `latest_known` advance to **2.1.263** together (no divergence).
`claude plugin validate --strict --json .agents/skills` and a full `make validate`
(regenerate + validate manifests, `make agent:check`, 3 plugins in sync, no drift) both
passed clean against the live 2.1.263 CLI.

## Claude Code 2.1.261

Reviewed for catalog impact, with a live CLI available this run. One item is directly
relevant to this catalog and is documented above rather than assumed:

- **`@synced`-plugin/managed-`enabledPlugins` marketplace-clone-fallback fix.** Before
  2.1.261, a cloud session could discard a plugin already synced from claude.ai when
  managed settings force-enabled that same plugin via `enabledPlugins`, then fall back
  to cloning it from a marketplace — a fallback that could itself fail. Documented above
  in "Plugins synced from claude.ai." No managed `enabledPlugins` configuration exists
  for this personal catalog today, so this was never exercised here.

Also reviewed and found not applicable, checked directly rather than assumed: **`/skill-
doctor`**, which lists which *loaded* skills a running session isn't using and what they
cost in context so they can be pruned — a runtime, per-session tool solving a different
problem than `make validate-skills`'s static `SKILL.md` frontmatter check documented
below, so it doesn't fold into that target or this repo's CI; **`bashOutputMaxChars`** /
**`taskOutputMaxChars`** and **`--append-subagent-system-prompt-file`** — this repo's
`check-*.sh` scripts and `scripts/report-skill-validation.py` all produce small, bounded
output well under any default inline limit, and no script here invokes `claude` with a
subagent system prompt at all, let alone one large enough to need a file. Everything else
in 2.1.261 — the "Organization policy" line in `/status`/`claude doctor`, typed-character
ordering, `/add-dir` on `/net` automounts, the Bedrock setup wizard, the inline-image-chip
deletion fix, resumed-session hook-output loss, the long run of Remote Control fixes,
`gcpAuthRefresh`, claude.ai connector retry, background-agent CPU usage, `/usage` weekly-
limit rows, `claude -p --resume` session-ID handling, the terminal progress indicator,
the model-picker/Vertex-AI/streaming/`rm`-safety/API-timeout improvements, and the full
VSCode list — is host/session/UI-side with zero marketplace-manifest, plugin-source, or
skill-loading surface. `claude plugin validate --strict --json .agents/skills` and `make
validate` both passed clean against the live 2.1.261 CLI. No new Troubleshooting rows
were needed for this delta.

## Claude Code 2.1.260

Reviewed for catalog impact, with a live CLI available this run. Three items are
directly relevant to this catalog:

- **Claude apps gateway `userPluginMarketplacesEnabled`/`userPluginUploadsEnabled`.**
  New `desktop` policy keys for admin control over whether end users can add their own
  plugin marketplaces or upload local plugins in Claude Desktop. Documented above under
  "Managed (enterprise) environments."
- **`/reload-plugins` in headless sessions.** Now available in the Claude Code Desktop
  app and SDK command lists, not just interactive terminals. Documented above in the
  Update section.
- **Reverted the 2.1.259 `Read()`-deny-rule-on-Bash-args change.** 2.1.259 had started
  applying `Read()` permission deny rules to Bash command arguments, which incorrectly
  denied things like `npm run build` under a `Read(./**/build/**)` rule in every mode.
  Reverted in 2.1.260. This repo documents no `Read(...)`/`Edit(...)` permission-rule
  examples anywhere (checked via `grep`), so neither the 2.1.259 regression nor this
  revert ever had anything to affect here.

Also reviewed and found not applicable, checked directly rather than assumed: the
**URL-typed-marketplace-stored-as-a-directory path-containment fix** ("marketplace entry
path does not stay inside the marketplace directory," hit when a host app like Claude
Desktop stores a **URL-typed** marketplace as a directory) — this catalog is always added
as the `Tamircohen28/tamirs-marketplace` `github` shorthand, never a raw URL-typed
marketplace source, so the affected code path is never exercised from here; **model
switching staying blocked for the rest of the session after a plugin hook load
failure**, and separately **after an organization-managed plugin's marketplace could not
be loaded** — no hooks and no managed-org marketplace configured for this personal
catalog; and the **managed `skillOverrides`-alias fix** and the **`Skill(name)`-deny-
rule-on-nested-`<dir>:name`-skill fix** — this catalog's own skill lives at the bare path
`.agents/skills/run-plugins-catalog`, not behind a plugin-bundled `<dir>:name` alias, so
neither bug ever applied here. Everything else in 2.1.260 — the `/diff` panel, `/cost`
cache-miss cause, `/advisor` text form, `oidc.scope_on_refresh`, the Bedrock-certificate/
zsh-permission/`blockReadsOutsideWorkingDirectories`/managed-settings fixes, the Fable
5.1 fixes, the worktree/background-session/agent-teams reliability fixes, and the full
VSCode list — is host/session/UI-side with zero marketplace-manifest, plugin-source, or
skill-loading surface. `claude plugin validate --strict --json .agents/skills` and `make
validate` both passed clean against the live 2.1.260 CLI. No new Troubleshooting rows
were needed for this delta.

## Claude Code 2.1.259

Reviewed for catalog impact with a **live 2.1.259 CLI** available this run (`claude
--version` on the runner reports `2.1.259 (Claude Code)`) — the first run since
2.1.257 with direct CLI access, closing the changelog-only gap left after 2.1.258.
Both `validated_against` and `latest_known` move to **2.1.259** together (no
divergence this time). Two items are directly relevant to this catalog and were
checked for real, not assumed:

- **`claude plugin validate --json` adopted.** The validator now accepts `--json` for
  a machine-readable report alongside (or instead of) its text output. `make
  validate-skills` was updated to run `claude plugin validate --strict --json
  .agents/skills` piped through a new `scripts/report-skill-validation.py`, which
  prints a short pass/fail summary and exits non-zero on failure — same soft-skip
  behavior as before when `claude` isn't installed locally. Verified directly: a clean
  run against `.agents/skills` reports `PASS`, and a deliberately broken `SKILL.md`
  (no frontmatter) in a scratch directory reports `FAIL` with the specific warning,
  exit code `1`. Documented above under "Skill frontmatter validation."
- **Marketplace repo URL trailing-slash/dangling-`?`/`#` fix.** A `github.com`
  marketplace URL pasted into `claude plugin marketplace add` with a trailing slash or
  a dangling `?`/`#` — exactly what a browser address bar produces — could derive an
  unusable `.git` clone URL. This catalog's own instructions always use the
  `Tamircohen28/tamirs-marketplace` shorthand (never affected), but the fix matters for
  anyone who instead copy-pastes this catalog's URL from a browser. Documented above in
  the plugin-sources section and as a new Troubleshooting row.

Everything else in 2.1.259 was checked and found host/session-side with no
marketplace-manifest, plugin-source, or skill-loading surface: the `managedMcpServers`
managed setting (an org-level admin control — this is a personal public catalog with no
managed settings of its own); `--permission-prompts none` for unattended headless hosts
(a CLI invocation flag, not a catalog artifact); `glab mr` subcommand recognition
(GitLab CLI integration, orthogonal to the GitLab marketplace/worktree notes already
documented above); the `~/.claude.json` concurrent-session-revert fix, the
thinking-rejection-loop fix, the Remote Control Stop-doesn't-stop-background-agents fix,
the workflow-resume duplicate-agent-runs fix, the blocking-Stop-hook cache-miss fix, the
worktree-isolated-session Bash-loop/xargs/launcher fix, and the `/workflows` JSON
pretty-print — all host/session/UI-side, and this catalog ships no plugin source, hooks,
or workflow scripts of its own for any of them to touch; and the `allowedMcpServers` /
`managed-mcp.json` scoping change (governs which MCP servers a *user* can add vs. which
a managed config loads regardless — this catalog's plugins are installed as marketplace
plugins, not configured as MCP servers in a settings file, so nothing here changes).
`claude plugin validate --strict --json .agents/skills` and a full `make validate`
(regenerate + validate manifests, `make agent:check`, 3 plugins in sync, no drift) both
passed clean against the live 2.1.259 CLI.

## Claude Code 2.1.258

Reviewed for catalog impact from the published changelog and npm's `latest` dist-tag
for `@anthropic-ai/claude-code` (2.1.258, with 2.1.259 already visible as `next`) — this
run's live CLI is still 2.1.257, so this is a changelog-reviewed bump to `latest_known`,
not a live-CLI `validated_against` bump (see
[platform-targets.md](../../engineering/build-and-release/platform-targets.md) for that
distinction). 2.1.258 shipped exactly two entries, both host/session-side bug fixes with
zero marketplace-manifest, plugin-source, or skill-loading surface:

- **macOS 12 (Monterey) launch-regression fix.** Claude Code was failing to launch on
  macOS 12 — a regression introduced in 2.1.255. Purely a startup fix on one host OS
  version; no plugin-loading or marketplace surface.
- **Remote/scheduled session permission-approval fix.** Remote and scheduled sessions
  could fail with "user messages must have non-empty content" after a re-sent
  permission approval couldn't be applied. A session-messaging fix; unrelated to
  catalog install.

No new Troubleshooting rows or other install-guide changes were needed for this delta.
`validated_against` stays at 2.1.257 until a future run has a live 2.1.258+ CLI to check
directly.

## Claude Code 2.1.257

Reviewed for catalog impact, with a live 2.1.257 CLI available this run (the fifth
consecutive run with direct CLI validation). 2.1.253–2.1.256 do not exist as public
releases, so this covers the full 2.1.252 → 2.1.257 delta. Two items have any
catalog-adjacent surface at all, and both were checked directly against this repo
rather than assumed:

- **Plugin symlink component-path rejection.** Claude Code now refuses, with an error,
  a plugin's declared command, agent, skill, hooks, or other component path that turns
  out to be a symlink escaping the plugin's own directory — broadening the 2.1.251
  commands-only path-traversal check to every declared component-path field. Checked
  directly against `.claude-plugin/marketplace.json` (and the generated
  `.agents/plugins/marketplace.json` / `.cursor-plugin/marketplace.json`): none of this
  catalog's three plugin entries (`tamirs-superpowers`, `jose-claudinho`, `headhunter`)
  declare a `commands`, `agents`, `skills`, or `hooks` field — each carries only
  `name`/`source`/`description`. Also re-confirmed with `find . -type l` that this
  repository itself has no symlinks anywhere, including under
  `.agents/skills/run-plugins-catalog`. Not applicable, on both counts.
- **MCP connection/OAuth log credential redaction.** Debug/error logs for MCP
  connections and OAuth now redact credentials carried in a server's URL or request
  headers. Noted above alongside the existing `headersHelper` coverage — this catalog's
  entries are all public `github` sources with no `headersHelper` in use today, so
  nothing here changes, but it hardens the exact mechanism this guide already points to
  for a future private/token-gated entry.

Everything else in 2.1.257 — Claude Fable 5.1 and the Fable-5.1-default-model change,
`timeFormat`/`timeZone` settings, the auto-mode Containment Escape rule,
`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`, `/effort s`, the stale-sandbox-mask `/doctor`
warning, the auto-mode outside-working-directory read prompt and
`permissions.blockReadsOutsideWorkingDirectories`, gateway `/model` picker descriptions,
and the long list of host/session/Remote-Control/Bedrock-Vertex-Foundry/VS-Code bug
fixes and improvements — is host/CLI/editor-side with no marketplace, plugin-source, or
skill-loading surface. `claude plugin validate --strict .agents/skills` and `make
validate` both passed clean against the live 2.1.257 CLI. No new Troubleshooting rows
were needed for this delta.

## Claude Code 2.1.252

Reviewed for catalog impact, with a live 2.1.252 CLI available this run (the fourth
consecutive run with direct CLI validation). 2.1.252 shipped four bug fixes and no
Added/Improved/Changed entries — all host/CLI-side with zero marketplace-manifest
surface:

- **Bash "task output swap refused (tasks dir moved or linked)" fix** — a macOS-specific
  Bash-tool internals fix; no plugin or marketplace surface.
- **"always allow" not saving in a project with no `.claude/settings.local.json` yet** —
  a host permission-settings persistence fix; this catalog ships no
  `.claude/settings.local.json` of its own and the fix changes nothing about how
  plugins or marketplaces are installed or cached.
- **Remote Control sessions hosted by Claude Desktop or VS Code stalling for minutes**
  — a Remote Control connection-handling fix; unrelated to catalog install.
- **Background task notifications with very large failure output exceeding the API
  request size limit** — a notification-payload fix; unrelated to catalog install.

Re-checked directly against `.claude-plugin/marketplace.json` rather than assumed: the
2.1.251 plugin-command path-traversal rejection is still not applicable — none of this
catalog's three plugin entries (`tamirs-superpowers`, `jose-claudinho`, `headhunter`)
declare a `commands` field. `claude plugin validate --strict .agents/skills` and `make
validate` both passed clean against the live 2.1.252 CLI. No install-guide or
Troubleshooting changes were needed for this delta.

## Claude Code 2.1.248 – 2.1.251

Reviewed for catalog impact, with a live 2.1.251 CLI available this run (the third
consecutive run with direct CLI validation). 2.1.249 and 2.1.250 published no
changelog specifics beyond "bug fixes and reliability improvements." Three items
from 2.1.251 are directly about marketplace/catalog/worktree behavior and were
checked for real against this repo:

- **Plugin-command path-traversal rejection.** A marketplace entry's declared
  command that points outside the plugin directory is now rejected at load with a
  clear error, instead of being followed. Checked directly against
  `.claude-plugin/marketplace.json`: none of this catalog's three plugin entries
  (`tamirs-superpowers`, `jose-claudinho`, `headhunter`) declare a `commands` field
  at all — this catalog never exercised the vulnerable path, and nothing here
  changes.
- **Marketplace-refresh-race plugin-skills fix.** Before 2.1.251, a background
  session could start with **zero plugin skills loaded — and stay that way** — if
  another Claude Code process happened to be refreshing the plugin marketplace at
  the same moment. This is directly relevant to anyone running several Claude Code
  sessions against plugins installed from this catalog at once. Fixed in 2.1.251 —
  documented below in Troubleshooting.
- **GitLab `--worktree --tmux` fetch fix.** A `gitlab.com`-origin worktree no
  longer tries a doomed GitHub-style fetch first before fetching the GitLab ref
  directly — a startup-latency fix noted above in the plugin-sources section
  alongside the existing GitLab marketplace/worktree guidance.

Also checked from 2.1.248: the MCP `headersHelper`-with-`Authorization`
OAuth-discovery-on-401 fix (the helper is now re-run and the call retried on a
401, matching what this guide always documented — noted above alongside the
existing `headersHelper` coverage), and the new `experimental.cacheTtl`
agent-frontmatter setting — not applicable, this catalog ships no agent
definitions of its own, only the `run-plugins-catalog` contributor skill.

Everything else in 2.1.248–2.1.251 is host/CLI/session-side with no
marketplace-manifest surface, reviewed and confirmed: `--restricted` mode; the
`PreModelSwitch`/`PostModelSwitch` hook events; live subagent tool-call streaming
to Remote Control; the `/usage` spend-limit bar and per-session prompt-cache line
on `/cost`; `claude --help`'s `attach`/`logs`/`stop`/`respawn`/`rm`; the symlink,
Grep/Glob deny-rule, Workflow `scriptPath`, and sandbox security fixes (none touch
plugin/marketplace loading); self-hosted-runner and `claude agents` UI/reliability
fixes; cross-session messaging on Bedrock/Vertex/Foundry; Remote Control and
cloud-session fixes; and the analytics/gateway/sandbox-settings changes. `claude
plugin validate --strict .agents/skills` and `make validate` both passed clean
against the live 2.1.251 CLI.

## Claude Code 2.1.247

Reviewed for catalog impact, with a live 2.1.247 CLI available this run (the second
consecutive run with direct CLI validation). Two items are directly about
marketplace/catalog behavior and got a real check against this repo, not
assumed:

- **Version-less marketplace plugin cache directory fix.** Before 2.1.247, installing
  a plugin with no `version` field into a second scope could delete the cache
  directory the first scope's install used. Checked directly against
  `.claude-plugin/marketplace.json`: none of this catalog's three plugin entries
  (`tamirs-superpowers`, `jose-claudinho`, `headhunter`) declare a `version` field, so
  every install from this catalog was exactly the version-less case this bug
  describes. Fixed in 2.1.247 — now documented above (Install section) and in
  Troubleshooting, below.
- **Plugin marketplace hardening: control/invisible character rejection, escape-safe
  text.** Checked directly with a Unicode category scan (`unicodedata.category`
  starting with `C`, covering control, format, surrogate, private-use, and unassigned
  code points) over every plugin `name` and `description` string in all three
  manifests (`.claude-plugin/marketplace.json`, `.agents/plugins/marketplace.json`,
  `.cursor-plugin/marketplace.json`) — **zero hits**. This catalog's entries were
  already clean plain ASCII, so the new host-side rejection changes nothing here.

Also checked and confirmed **not applicable**: the `/claude-api` skill's new Admin API
coverage (organization members, invites, workspaces, API keys, rate-limit reports,
workload identity federation, CMEK) and the new `/claude-api cost-optimize`
subcommand — this catalog ships no `claude-api` skill and no Python or Anthropic-SDK
code of its own, unlike a repo that ships its own plugin source.

Everything else in 2.1.247 is host/CLI/session-side with no marketplace-manifest
surface, reviewed and confirmed: the `SendFeedback` tool and `feedbackDrafts` setting;
`spinnerTipsOverride`'s `{id, text, cooldownSessions, priority}` entries, `tipsFile`,
and `label`; the Bash-permission-prompt "switch to auto mode" tip; fast arrow-key +
Enter fixes across history search, `/config`, `/mcp`, `/skills`, background tasks, and
`/model`; the sub-agent first-call-model-404 fallback-chain fix; the hook/background-
agent error-output overflow fix; non-Latin-keyboard Ctrl shortcuts and split
mouse-report-sequence fixes under kitty-protocol terminals; the Bash sandbox
dotfile-symlink deletion fix; `/terminal-setup`'s Zed `keymap.json` merge fix (instead
of overwrite); the `/rename` silent-confirm-on-failure fix; the `/compact`/"Summarize
from here" system-prompt fix; the background-session "opening…" and unbounded-
memory-growth fixes; the `/install-github-app` SSH messaging fix; the background-
session shell-logging fix; Remote Control working-tree diff reporting; self-hosted
runner session status timing; the first-run managed-gateway connectivity fix;
cloud-session permission-mode-display and container-restart fixes;
Bedrock/Vertex/Foundry MCP-connection-failure messaging; Sonnet 5's full-1M
auto-compact window; cross-session peer-message collapse-by-default; terminal
hyperlink/control-character rendering; the PR-badge GitHub-recheck skip; and the
analytics/gateway/organization-sign-in changes. `claude plugin validate
--strict .agents/skills` and `make validate` both passed clean against the live
2.1.247 CLI.

## Claude Code 2.1.246

Reviewed for catalog impact, with a live 2.1.246 CLI available this run (the first
direct CLI validation since 2.1.241). Catalog-relevant items: the `claude plugin update
<name>` bare-name fix and the `claude plugin install <name>` silent-exit-on-corrupted-
`known_marketplaces.json` fix, both now documented above (Update section and
Troubleshooting table); the plugin skill name-doubling fix and the `/reload-plugins`
`skills/*/SKILL.md` fix, both reviewed above under "Skill frontmatter validation" and
found not applicable to this catalog's own skill. The plugin.json UTF-8 BOM
install-breaking fix was also checked directly — none of this repo's three JSON
manifests (`.claude-plugin/marketplace.json`, `.cursor-plugin/marketplace.json`,
`.agents/plugins/marketplace.json`) carry a BOM, and this catalog ships no `plugin.json`
of its own (its plugins live in separate repos). Everything else in 2.1.246 (an Auto
mode tab in `/permissions`, a plugin-cache duplicate-SHA-directory fix, hook-error
`${CLAUDE_PLUGIN_ROOT}` resolution, an MCP `requiresUserInteraction` permission-prompt
fix, subagent partial-output-on-`maxTurns`, deferred managed-settings consent prompts,
and OTel `plugin_id_hash`/`enabled_via` changes for synced plugins) is host/CLI-side
with no marketplace-manifest surface. `claude plugin validate --strict .agents/skills`
and `make validate` both passed clean against the live 2.1.246 CLI.

## Claude Code 2.1.242 – 2.1.245

Reviewed for catalog impact. **2.1.245** ships only a Linux-glibc-2.44 startup crash
fix — a host binary issue with no catalog surface. **2.1.244** and **2.1.242** have no
separately documented changes. **2.1.243** is the delta with any marketplace-facing
content: the `managed` connector marker in `/mcp`/`/plugins` (documented above, under
"Plugins synced from claude.ai"); a fix for plugin dependencies declared with a
`marketplace` field never resolving when both plugins are loaded together via
`--plugin-dir` — this catalog's `allowCrossMarketplaceDependenciesOn` entry
(`superpowers-dev`) declares that kind of cross-marketplace dependency, but the bug
only manifested for dev-time `--plugin-dir` loading of two plugins together, not for a
normal `/plugin install` from this catalog, so no behavior here was ever affected; and a
`/reload-plugins` fix for a stale LSP tool after the last LSP plugin is disabled — no
plugin in this catalog ships an LSP integration. Everything else in
2.1.243 (the `/usage` Loops breakdown, `modelPicker`, `promptCacheTtl`/
`subagentPromptCacheTtl`, `modelPricing`, keyless Console sign-in, `/web-setup`, hook
`if`-condition fixes, `--agents` JSON validation) is host/editor-side with no
marketplace or plugin-manifest surface. `claude plugin validate --strict .agents/skills`
was re-run against the local 2.1.245 CLI and passed clean.

## Claude Code 2.1.239 – 2.1.241

Reviewed for catalog impact. **2.1.239** adds the `name@synced` naming and
never-override guarantee for plugins synced from claude.ai into a cloud session,
documented above under "Plugins synced from claude.ai", plus Windows cross-session
messaging (host-side, no catalog impact). **2.1.240** and **2.1.241** are both
"bug fixes and reliability improvements" with no changelog specifics — reviewed and
found to touch nothing this catalog's `.claude-plugin/marketplace.json` or manifests
rely on. `claude plugin validate --strict .agents/skills` was re-run directly against
the local 2.1.241 CLI and passed clean.

## Claude Code 2.1.236 – 2.1.238

Reviewed for catalog impact, closing the changelog gap noted after 2.1.235: **2.1.238**
adds a `keybindingFlavor` setting (a `readline`-style Ctrl+W). It also lists the
`known_marketplaces.json` concurrent-write startup race that could silently unregister a
marketplace — this catalog already documents that fix in the troubleshooting table below
under 2.1.232, where it first shipped, so no change was needed here. 2.1.238 also fixes
output styles drifting back to default voice mid-session, fixes stdio MCP servers receiving
`server/discover` before `initialize`, and changes
`claude mcp list`/`claude mcp get` to show disabled servers as `⊬ Disabled`. The one
catalog-facing item — marketplace/catalog `headersHelper`, plus the related MCP
`headersHelper` trust-dialog requirement — is documented above in the plugin-sources
section. **2.1.237** adds a built-in "Concise" output style and fixes prompt caching for
LLM-gateway/custom-base-URL sessions. **2.1.236** adds the `ANTHROPIC_DEFAULT_MODEL` env
var, `notify_when_idle` for cross-session `SendMessage`, and macOS sandbox wildcard
read-deny precedence fixes. All of these except the `headersHelper` pair are editor/host/
session-side and touch nothing this catalog's `.claude-plugin/marketplace.json` or
manifests rely on.

## Claude Code 2.1.235

Reviewed for catalog impact: the new opt-in `spellcheck` setting (underlines misspelled
words in the editor using `aspell`/`hunspell`/`ispell`), improved permission dialogs and
context-limit error messages, Vim mode preserving NORMAL mode and cursor position when
toggling the transcript, and `claude rc` applying enterprise-gateway availability checks
for Remote Control are all editor/host-side and touch nothing this catalog's
`.claude-plugin/marketplace.json` or manifests rely on — no marketplace or plugin-source
behavior changed. Nothing here is adopted as a catalog capability.

## Claude Code 2.1.234

Reviewed for catalog impact: `CLAUDE_CODE_PROJECT_DIR_NAME`, auto-continue on usage-limit
reset, account-email-only identification, Windows NT-namespace path-read hardening, Remote
Control cross-session/org-switch sync, `/permissions` and `/add-dir` usable mid-turn, `/goal`
improvements, and the removed "Default teammate model" setting are all host/session-side and
touch nothing this catalog's `.claude-plugin/marketplace.json` or manifests rely on. The one
catalog-adjacent item — the GitLab MR footer/statusline badge — is documented above.

## Skill frontmatter validation (2.1.233+)

Since Claude Code 2.1.233, `claude plugin validate` also checks **bare `.claude/skills`
directories**, reporting any `SKILL.md` whose frontmatter fails to parse. This catalog's
own contributor skill lives at `.agents/skills/run-plugins-catalog` — not a bare
`.claude/skills` directory, so the new check doesn't change how it's discovered — and CI
now runs `claude plugin validate --strict .agents/skills` on every push regardless, to
catch a frontmatter regression there before it reaches a session. If you fork this catalog and add a skill
under a bare `.claude/skills` directory of your own, the same 2.1.233 check applies to it
automatically — no extra setup needed.

Also fixed in 2.1.233: bundled skills like `/checkup` and `/review` no longer report
"Unknown command" in `-p` mode or with plugins/MCP loaded when a user or project skill of
the same name shadows them. None of this catalog's own plugins currently ship a skill
named `checkup` or `review`, so this fix is compatibility-relevant but not a functional
change here.

Two more skill/plugin-loading fixes landed in 2.1.246, both reviewed against this
catalog: a plugin skill whose frontmatter `name` field already includes the `<plugin>:`
prefix no longer shows it doubled in the slash menu (e.g. `/plugin:plugin:skill`) — this
catalog's own skill frontmatter (`name: run-plugins-catalog`) carries no plugin prefix,
so it was never affected; and `/reload-plugins` no longer reports 0 skills for a plugin
that defines skills under `skills/*/SKILL.md` — this catalog's skill lives in a bare
`.agents/skills` directory rather than inside a Claude Code plugin's own `skills/` tree,
so this bug never applied here either. Both are host-CLI fixes with no manifest change
required on this catalog's side.

Since Claude Code 2.1.259, `claude plugin validate` also accepts `--json`, printing the
same check as a machine-readable report instead of (or combined with, as `--strict
--json`) human-readable text. `make validate-skills` now runs
`claude plugin validate --strict --json .agents/skills` piped through
`scripts/report-skill-validation.py`, which turns the JSON report back into a short
pass/fail summary for a terminal and exits non-zero on failure — the same soft-skip
behavior as before when the `claude` CLI isn't installed locally. This is preparation
as much as it is a local-DX improvement: the JSON shape is exactly what the still-blocked
`skill-validate` CI job described in
[testing.md](../../agent-guidelines/testing.md) will eventually consume once this
catalog's automation token gets `workflows` scope.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `Marketplace file not found` | The source has no `.claude-plugin/marketplace.json`. Check you passed `Tamircohen28/tamirs-marketplace` and not a plugin repo on an old revision. |
| Plugin installs but skills don't appear | On 2.1.221+ installs activate immediately when safe; otherwise start a **new** session. Skills load at session start, not on install. |
| `plugin update` does nothing | The plugin release didn't bump its `version`. Check that plugin's releases page. |
| A plugin name isn't found | Since 2.1.232 `/plugin install <name>@tamirs-marketplace` refreshes the catalog **first**, so a just-published plugin installs with no manual step. 2.1.221–2.1.231 refresh a stale catalog and retry on failure; on older versions run `claude plugin marketplace update tamirs-marketplace` first. |
| The marketplace vanished from `/plugin` | Before 2.1.232, a startup race between concurrent writes to `known_marketplaces.json` could silently unregister a marketplace. Fixed in 2.1.232 — on older versions, re-add with `claude plugin marketplace add Tamircohen28/tamirs-marketplace`. |
| A skill's `SKILL.md` frontmatter silently does nothing | Since 2.1.233, `claude plugin validate --strict <path>` reports the parse error directly instead of the skill just not loading. This catalog runs it in CI on `.agents/skills`. |
| `/doctor` reports a stale plugin | `claude plugin marketplace update tamirs-marketplace`, then `claude plugin update <name>@tamirs-marketplace`. |
| `claude plugin install <name>` exits with no output | Before 2.1.246, a missing or corrupted `~/.claude/plugins/known_marketplaces.json` made install fail silently instead of reporting an error. Fixed in 2.1.246 — on older versions, re-add the catalog with `claude plugin marketplace add Tamircohen28/tamirs-marketplace` first if install seems to do nothing. |
| Installing a catalog plugin in a second scope deletes the other scope's cache | Before 2.1.247, a plugin with no `version` field (true of all three plugins in this catalog) installed into a second scope could delete the first scope's cache directory. Fixed in 2.1.247 — on older versions, avoid installing the same catalog plugin into two scopes at once, or upgrade first. |
| A background session starts with no plugin skills loaded, and stays that way | Before 2.1.251, this could happen when another Claude Code process was refreshing the plugin marketplace at the same moment the background session started. Fixed in 2.1.251 — on older versions, avoid starting a new background session while `claude plugin marketplace update tamirs-marketplace` is running elsewhere, or restart the affected session. |
| `claude plugin marketplace add <pasted URL>` fails with an unusable clone URL | Before 2.1.259, a `github.com` marketplace URL pasted with a trailing slash or a dangling `?`/`#` (as a browser address bar shows it) could produce a broken `.git` clone URL. Fixed in 2.1.259 — on older versions, use the `Tamircohen28/tamirs-marketplace` shorthand from this guide's Install section instead of a pasted URL, or strip the trailing slash/`?`/`#` by hand. |
| A catalog plugin shows as broken in `claude plugin list` but the reason isn't clear | Since 2.1.268, `claude plugin list --json` includes per-row `errorDetails`/`noteDetails` fields — inspect that row's JSON for the specific cause instead of guessing from `/doctor` output alone. |
| `claude plugin marketplace add Tamircohen28/tamirs-marketplace` seems to do nothing, or a stale copy stays around | Before 2.1.284, adding a marketplace already registered under the same name from a different source (e.g. a manual local clone added before the GitHub shorthand) could silently replace it with no explanation. Since 2.1.284, the add now says it's replacing an existing entry and how to undo it — re-run the add and read the notice. |
| `claude plugin marketplace add`/`claude plugin install` fails for this catalog or a listed plugin only over SSH | Before 2.1.285, marketplace and plugin installs/updates over SSH ignored the ssh program set in `GIT_SSH` or your git config's `core.sshCommand`. Fixed in 2.1.285 — on an older CLI, unset a custom `GIT_SSH`/`core.sshCommand` before adding this catalog, or upgrade. |
| Uninstalling a plugin here seems to have also wiped its saved options/secrets unexpectedly | Before 2.1.282, `claude plugin uninstall` could delete a plugin's saved config even when its settings file still enabled it or couldn't be read. Fixed in 2.1.282 — see the note under Uninstall above. |
| `claude plugin validate --strict` newly fails on a `marketplace.json` entry that worked before | Since 2.1.283, an entry naming a plugin or marketplace Claude Code can't actually install now fails validation instead of passing silently. This catalog's own manifest passes clean; if you fork this catalog and add an entry, re-run `claude plugin validate --strict .` after any name change. |
| `claude plugin validate --strict` run against one of the three listed plugin repos reported nothing, even though its `plugin.json` has real warnings | Before 2.1.289, validate silently skipped a plugin folder that also held a marketplace manifest — true of all three listed plugins, which ship both for their standalone install path. Fixed in 2.1.289 — re-run on 2.1.289+ to see real results (confirmed live: `headhunter` has 3 pre-existing unknown-field warnings; `tamirs-superpowers` and `jose-claudinho` are clean). |
| A fork's plugin or marketplace name silently stops showing up after adding more characters to it | Since 2.1.292, a plugin or skill `name` over 256 characters is ignored at load time instead of partially working. This catalog's own name and all three plugin names are 19 characters or fewer, so unaffected — a consideration only if you fork and rename. |
| `claude plugin test` on a plugin's mod directory used to pass even though a hook's `expect` failed | Before 2.1.292, a failing `expect` inside a mod's hook test could pass silently. Fixed in 2.1.292 — re-run `claude plugin test <dir>` on the current CLI. `tamirs-superpowers`' mod suite passes 21/21 live on 2.1.293. |
| A headless, background or scheduled run in accept edits mode stalls at an `mv` | Since 2.1.340, accept edits mode asks before every `mv`. Add an allow rule such as `Bash(mv *)` to that run's settings. |
| `claude plugin validate --strict` fails on files in a plugin's `bin/` folder | 2.1.336 – 2.1.345 only: `--strict` fails on a `bin/` folder, which claude.ai refuses. 2.1.346 reports it as a note instead. This catalog has no `bin/` folder. |
| Running `/run-plugins-catalog` from a scheduled task or `/loop` now stops to ask for confirmation | Since 2.1.325, scheduled tasks and `/loop` ask before running a skill that declares `allowed-tools` or hooks. This catalog's `run-plugins-catalog` skill declares `allowed-tools: [Bash]`, so this is expected — add `Skill(run-plugins-catalog)` to `permissions.allow` to run it unattended. |

More: [troubleshooting.md](../troubleshooting.md).

---

<p align="center"><a href="https://github.com/Tamircohen28">Have a Question?</a>&nbsp;·&nbsp;<a href="https://github.com/Tamircohen28/tamirs-marketplace/issues/new/choose">Open an Issue</a></p>
