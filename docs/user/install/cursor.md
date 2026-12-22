# Install — Cursor

| | |
|---|---|
| **Validated against** | Cursor **3.34.14** |
| **Minimum supported** | **3.18.9** |
| **Changelog covered through** | feature **3.11** + date-only entries to **2026-12-07**; desktop **3.34.14** (see [`.cursor-version`](../../../.cursor-version)) |
| **Marketplace manifest** | `.cursor-plugin/marketplace.json` (generated) |
| **Official docs** | [Cursor plugins](https://cursor.com/docs/plugins) · [Customize](https://cursor.com/docs/customize-cursor) |

Check your version — **Cursor → About Cursor**, or:

```bash
cursor --version
```

## About the version floor

Cursor's documentation states **no minimum version** for plugins. The 3.18.9 floor here is
simply the oldest version this catalog was actually validated on, not a limit Cursor imposes. The
previous floor in this repo was `0.45.0`, which predates Cursor's plugin system entirely —
it could never have worked.

The public changelog's latest *feature* number can lag the desktop CLI patch line. This
catalog pins the CLI observation in `validated_against` and records the newest covered
changelog feature/date in `.cursor-version`.

## Method A — team marketplace (Teams / Enterprise)

An org admin imports this repo once; everyone in the assigned distribution groups then sees
the plugins in their in-editor marketplace panel.

1. **Dashboard → Plugins & MCPs → Team Marketplaces → Add Marketplace**
2. Choose **Import from Repo**
3. Repository: `https://github.com/Tamircohen28/tamirs-marketplace` (Import from Repo also accepts GitLab, Bitbucket and Azure DevOps URLs; this catalog lives on GitHub)
4. Under **Marketplace Settings**:
   - Enable **Auto Refresh** so pushes to `main` re-index the catalog
   - Optionally restrict **Marketplace Access** to [Organization Groups](https://cursor.com/docs/enterprise/organization-groups) (Cursor **3.10**) — members outside those groups will not see the catalog
5. Save, then assign distribution groups / installation modes (Default Off / Default On). **Desktop 3.23 removed applying team marketplace Required plugins** — do not rely on Required as an enforceable install mode; use Default On + Organization Groups instead

Developers: open **Customize** in the Cursor sidebar and install the plugins you want from
the team marketplace (and the team leaderboard of popular plugins/skills/MCPs, Cursor **3.9**).

> **Auto Refresh re-reads the whole manifest on push.** Unlike Claude Code, Cursor does not
> key updates off a `version` field, so a catalog change reaches your team without a version
> bump. There is no public Cursor version endpoint, which is why
> `make platform-targets-sync` cannot refresh Cursor's `latest_known` — that one is bumped
> by hand.

### Team MCPs alongside plugins (3.10)

Admins can link **Team MCP** servers (already available to Cloud Agents) into the Default
team marketplace from **Dashboard → Integrations & MCP → Add to Team Marketplace**. That
lets teammates install the same approved MCP servers from Customize without hand-editing
JSON. Marketplace access can use Organization Groups the same way as for plugins.

## Method B — local development (any plan)

Test a plugin before it's published or indexed remotely. This installs the plugin repo
directly and does not involve the catalog:

```bash
git clone https://github.com/Tamircohen28/tamirs-superpowers
ln -s "$(pwd)/tamirs-superpowers" ~/.cursor/plugins/local/tamirs-superpowers
```

Then restart Cursor, or run **Developer: Reload Window** from the command palette.

## What you get

| Plugin | What it adds |
|--------|--------------|
| `tamirs-superpowers` | 27 skills, MCP server stubs |
| `jose-claudinho` | Fantasy World Cup 2026 manager |
| `headhunter` | Job-search CRM |

Each plugin also ships `.cursor/rules/*.mdc` (Cursor-native rules pointing at its
`AGENTS.md`) and `.cursor/mcp.json` / `.mcp.json` for MCP servers.

## Optional — Google Workspace plugins (2026-08-03)

Cursor Marketplace plugins for Google Drive / Gmail / Calendar are unrelated to this
catalog. Install them from Customize / Marketplace if you want inbox or Drive context in
the agent. Never commit Workspace credentials into this repo or any catalogued plugin.


## Projects (2026-09-10)

Cursor **Projects** (left nav) suit multi-week catalog / multi-plugin work. A **coordinator** plans and delegates (does not write code); **shared context** syncs across cloud and local agents; **subscriptions** can watch Slack, schedules, or all PRs. Prefer a Project when validating marketplace + plugin repos together across days; keep one-shot `make validate` / docs edits as ordinary Agent chats. Complements Self-Hosted Machines (2026-09-02) and Cloud Agents ([changelog](https://cursor.com/changelog)).

## Working tips (3.11 → 2026-12-07; desktop 3.34.14)

- **Multiplayer Agents (2026-12-07):** shared-surface Cloud Agents use **team service accounts** and skip personal skills/secrets. Keep distributing plugins via this **team marketplace** for multiplayer; personal `~/.cursor/skills` sync will not appear on those agents. Enable **Team Followups** ([changelog](https://cursor.com/changelog)).
- **Desktop 3.34.14:** stable download API **2026-12-13** (was 3.33.23); feature write-up remains **3.11**; newest date-only **2026-12-07**.
- **CLI / Grok Build through 2026-12-05:** host/CLI only; this catalog stays manifest-only ([CLI changelog](https://cursor.com/docs/cli/changelog)).

- **Marketplace install UX (IDE 3.30 / Agents Window 3.31):** Customize and the Agents Window show **Adding…** while a marketplace plugin installs, and surface an admin-refusal warning (plugin marked Disabled) instead of briefly listing a blocked plugin as added. **3.31** also shows per-surface MCP admin limits on Customize — host UX only; catalog manifests unchanged ([IDE notes](https://cursor.com/docs/release-notes/ide)).
- **CLI changelog through 2026-12-05 (and prior 2026-11-19):** unified Grok Build 2.x notes plus Linux keyring login, update SHA-256 checks, MCP tool-description search / dashboard prompt hooks / `privateTmp` / `CURSOR_LOGIN_SHELL=0` / `--mint-scm-token` — host/CLI only; this catalog stays manifest-only ([CLI changelog](https://cursor.com/docs/cli/changelog)).
- **Voice Chat with Agents (2026-11-06):** host UX (realtime voice); no catalog/manifest impact. Distinct from dictation ([changelog](https://cursor.com/changelog)).
- **Build Live Apps (2026-11-05):** Cloud Agent publish path; not a plugin marketplace feature ([changelog](https://cursor.com/changelog)).
- **Desktop pin 3.34.14:** stable download API **2026-12-13** (was 3.33.23); feature write-up remains **3.11**; newest date-only changelog **2026-12-07**.
- **Agent SDK (2026-10-20):** Cursor Agent SDK (`@grok/agent-sdk`) ships versioned bots with evals ([docs](https://cursor.com/docs/agent-sdk)). This catalog stays manifest-only — Agent SDK projects belong in plugin repos, not marketplace manifests.
- **Desktop 3.25.9 (2026-10-10/11):** IDE notes add hook **`tool_use_id`** correlation, **auto-review** approval for risky deletes, cloud-agent **OOM recognition**, and MCP OAuth **hosted callback** (helps Team MCP sign-in when local redirects fail). Retains **3.23** team/org **MCP allowlists** (Origin MCP at `api.origin.cursor.com/mcp`), **service tokens**, xAI account linking. **Compat:** applying team marketplace **Required** plugins remains removed — catalog install guidance above uses Default On / groups only. Prefer allowlists so Team MCP servers linked beside this catalog stay permitted.
- **Security Review + Rollouts (2026-09-23):** Teams/Enterprise [Automations](https://cursor.com/automations) bots ([docs](https://cursor.com/docs/security-agents)). Useful when reviewing PRs that change this catalog's manifests; Rollouts is optional (catalog has no deploy). `/review-security` before push.
- **Start from scratch / no SCM (2026-08-27)** — Cloud Agents can begin without a connected GitHub repo: pick **Start from scratch**, prompt, then **Create repo** into Origin. Use **browser port-forward preview**; optional **Vercel publish**. GitHub remains canonical for marketplace installs and CI.

- **Desktop CLI patch line** — pin is **3.34.14** ([CLI changelog](https://cursor.com/docs/cli/changelog) through **2026-12-05**). Newest feature write-up remains **3.11**; newest date-only entry **2026-12-07**.
- **CLI persistent sessions (2026-08-26+)** — `agent persist` / `/detach` / `agent persist attach` keep long `make validate` / marketplace checks alive across disconnects ([CLI changelog](https://cursor.com/docs/cli/changelog)).
- **Custom Modes (2026-08-19)** — from `/`, pick a skill and press ⌥⏎ / Alt+Enter → **Use as Mode** to keep a catalogued plugin skill pinned for the chat (always-on playbook). Prefer for long install/verify sessions.
- **`/goal` + non-interruptive steering (2026-08-19)** — long-lived objectives with `/goal`; Cloud Agents also expose native **CreateGoal** / **UpdateGoal** tools. Follow-ups wait for the next tool call (Send now, or ⏎ twice). CLI Aug 11 steer/`/goal` still apply for `agent` runs.
- **Subscriptions (Cloud Agents, 2026-08-19)** — wake on PR / Slack / schedule; agents auto-subscribe to PRs they create. Use for unattended catalog CI triage Automations.
- **Subagents on isolated VMs (2026-08-19)** — cloud subagents get their own project copy; prefer for parallel plugin install checks without collisions.
- **Origin (2026-08-17, early beta)** — Cursor's git forge ([docs](https://cursor.com/docs/origin)) can host or **mirror this catalog's GitHub repo** for browse/PR review in Cursor. Use the [Origin CLI](https://cursor.com/docs/origin/cli) for clone/push/pull; agents can [create Origin repos](https://cursor.com/docs/origin/create-repository); connect [Automations / Cloud Agents](https://cursor.com/docs/origin/integrations) and apps (Vercel / Depot / Buildkite) from repo settings. **GitHub remains canonical** for marketplace installs (`Tamircohen28/tamirs-marketplace` / `Tamircohen28/plugins` redirect) and CI. Do not switch catalog consumers to Origin-only remotes.
- **Cloud Agent Builds (2026-08-13; default as of 2026-08-17)** — warm environment snapshots for Cloud Agents (install pre-run; recurring refresh; failed builds stay inactive). **Builds is now the default** for all environments. Confirm each Cloud environment has Builds enabled (or inherited the default), a recent successful Build, `Update stale builds` on with a sensible Staleness threshold (default 24h), and install credentials as team/environment secrets. Private-registry credentials for Builds must be **team/environment secrets** (user secrets are session-only). Recurring Builds **Skip** when nothing changed since the last completed Build (no new default-branch commits / config / secret changes) — a Skipped stream is healthy. Enable **Update stale builds** and set the **Staleness threshold** (default **24 hours**; `0` = always pull latest default-branch at agent start). Phase split: durable work in `install` (Build-time), fresh services in `start`, shared app processes in `terminals` (both at agent start). See [announcement](https://cursor.com/blog/builds) · [Builds docs](https://cursor.com/docs/cloud-agent/builds).
- **CLI sticky skills (Aug 11)** — Option+Enter keeps a mode-backed skill sticky across turns in Cursor CLI — useful when validating a catalogued plugin's install skill without re-invoking it each message.
- **CLI plugin hooks (Aug 11)** — Cursor CLI now runs hooks from installed plugins (and `--plugin-dir`). Catalogued plugins still need a Cursor-native hooks bundle (not Claude-shaped `hooks/hooks.json`) before that path helps; see each plugin's Cursor install guide.
- **Agent Plugins standard** — Cursor loads [Agent Plugins](https://agent-plugins.org) (portable skills/MCP) alongside Cursor Plugins. Catalogued plugins ship `.cursor-plugin/plugin.json`.
- **`workspaceOpen` hook** — desktop/CLI app-lifecycle hook can return `pluginPaths` for workspace-specific plugin dirs (not Cloud Agents). Optional when developing catalogued plugins in a multi-root workspace.
- **Side chats (3.11)** — `/side` / `/btw` to research a catalogued plugin's install path without interrupting the main thread.
- **Cursor Router / Auto (2026-07-22)** — prefer Balance for routine catalog edits; Intelligence when auditing platform-target parity.
- **Grok 4.6 (2026-08-14)** — frontier model for long-running agents and stronger interactive/visual first passes ([announcement](https://cursor.com/blog/grok-4-6)). Prefer for multi-plugin catalog audits and visual marketplace demos; Router **Balance** for routine manifest edits. Host-side only — no catalog change.
- **Cursor Automations (3.8)** — can **delete memory files** from the UI (or when prompted). `/automate` with **Workflow run completed** to triage catalog CI (`make validate` / `make agent:check`) and open a fix PR; **PR review comment** for auto-addressing review threads. Computer use is available for demo artifacts.
- **Inbox + multi-PR sessions (2026-07-29)** — track cloud-agent / automation PRs from phone or desktop. When one chat opens catalog + plugin PRs together, open **every** PR from the session — not only the last.
- **Third-party hooks** — Claude settings-based hooks can load in Cursor when third-party skills/hooks are enabled; catalogued plugins still need their own Cursor install path (see each plugin's Cursor guide).

## Verify

Cursor has no `plugin list` CLI. Confirm in the editor:

- **Customize** lists the installed plugins and MCP toggles
- The marketplace panel shows `tamirs-marketplace` as a source
- Ask the agent to run one of the plugin's skills

## Update

Team marketplace installs refresh automatically on push (Auto Refresh). For a
Method B symlink:

```bash
cd tamirs-superpowers && git pull
```

Then **Developer: Reload Window**.

## Uninstall

- **Team marketplace:** uninstall from **Customize** / **Settings → Plugins**; the admin removes the
  marketplace from the Dashboard.
- **Local symlink:** `rm ~/.cursor/plugins/local/tamirs-superpowers`, then reload the window.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| "Add Marketplace" isn't in the Dashboard | Team marketplaces are a Teams/Enterprise feature. Use Method B on an individual plan. |
| Import succeeds but no plugins appear | Assign distribution groups / Marketplace Access — an imported marketplace with no audience reaches nobody. |
| A plugin fails to install from the catalog | That plugin repo must ship `.cursor-plugin/plugin.json`. All three in this catalog do. |
| Symlinked plugin isn't picked up | The symlink must be in `~/.cursor/plugins/local/` and point at the repo **root**, not a subdirectory. Reload the window. |
| Rules aren't applying | Rules load from the *workspace* `.cursor/rules/` — open the plugin repo as a workspace, or copy the `.mdc` files into yours. |
| Expected Claude worktree hooks didn't fire | Those hooks are Claude-shaped; Cursor uses a different hooks schema. See the plugin's Cursor install guide. |

More: [troubleshooting.md](../troubleshooting.md).

## Self-Hosted Machines (2026-09-02)

Cursor can run Cloud Agent tool execution on **My Machines**, **Team Pools**, or partner sandboxes, with **computer use** on Linux/Mac ([docs](https://cursor.com/docs/cloud-agent/self-hosted)). This catalog remains installable from GitHub-hosted `ubuntu-latest` CI — Cursor Self-Hosted Machines are **not** GitHub Actions self-hosted runners and do not change this repo's runner policy.



## Cursor currency (2026-12-07 / desktop 3.34.14)

- Stable download API reports desktop **3.34.14** (re-checked 2026-12-13). Newest date-only changelog entry is **2026-12-07** (Multiplayer Agents — team service accounts; no personal secrets/skills on shared surfaces; prior Voice Chat **2026-11-06**, Live Apps **2026-11-05**). Catalog install flow unchanged; prefer **team marketplace** installs for multiplayer Cloud Agents. IDE + Agents Window notes through **3.31**.
- The Dashboard section that manages team marketplaces is now labelled **Plugins & MCPs** (per [cursor.com/docs/plugins](https://cursor.com/docs/plugins)); the install steps above use the new label.

## Cursor currency (2026-10-16 / desktop 3.27.12)

- Feature pin remains **3.11**; desktop pin **3.27.12**.
- **Origin App Marketplace** (2026-10-13) is Cursor Origin's third-party app store — **not** this catalog. This repo remains the Claude/Cursor/Codex/OpenCode **plugin** marketplace pointing at plugin source repos.
- Cloud Agent **canvases**, **Environments API** (beta), and **300-repo** environments (2026-10-16) do not change catalog install flows.
- **Remote Control** (2026-10-06) is an operator convenience for local agents; catalog install still uses Cursor's plugin UI / marketplace JSON.

## Host currency (desktop 3.27.12)

Stable download pin **3.27.12** (2026-10-23). Feature changelog still **3.11** / **2026-10-16**. IDE **3.26**/**3.27**: Resume after extension-host crash; sticky Always Run with `~/.cursor/permissions.json`; `parent_agent_id` on subagent hooks. This catalog is manifest-only — no Cursor runtime change.

---

<p align="center"><a href="https://github.com/Tamircohen28">Have a Question?</a>&nbsp;·&nbsp;<a href="https://github.com/Tamircohen28/tamirs-marketplace/issues/new/choose">Open an Issue</a></p>
