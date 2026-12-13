<p align="center">
  <img src="assets/banner.svg" alt="tamirs-marketplace banner" width="800" />
</p>

<h1 align="center">tamirs-marketplace</h1>

<p align="center">
  <a href="https://github.com/Tamircohen28"><img src="https://img.shields.io/badge/author-Tamir%20Cohen-181717?logo=github" alt="Tamir Cohen" /></a>
  <a href="https://github.com/Tamircohen28/tamirs-marketplace/actions/workflows/ci.yml"><img src="https://github.com/Tamircohen28/tamirs-marketplace/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/version-2.0.0-blue" alt="Version 2.0.0" />
  <img src="https://img.shields.io/badge/Claude%20Code-2.1.332-blueviolet" alt="Claude Code 2.1.332" />
  <img src="https://img.shields.io/badge/Cursor-3.33.23-000000" alt="Cursor 3.33.23" />
  <img src="https://img.shields.io/badge/Codex-0.167.0-412991" alt="Codex 0.167.0" />
  <img src="https://img.shields.io/badge/OpenCode-1.19.5-fab283" alt="OpenCode 1.19.5" />
</p>

<p align="center">
  A unified multi-platform plugin catalog for <a href="https://github.com/Tamircohen28">@Tamircohen28</a> — one marketplace install for <a href="https://code.claude.com/docs/en/plugin-marketplaces">Claude Code</a>, <a href="https://cursor.com/docs/plugins">Cursor</a>, and <a href="https://developers.openai.com/codex/plugins">Codex</a>, plus native skill discovery on <a href="https://opencode.ai/docs/skills/">OpenCode</a>.
</p>

---

## Features

- **Single install point** — add one marketplace to get all plugins, no per-repo configuration
- **Catalog only** — this repo holds marketplace manifests only; plugin source lives in each plugin's own repo
- **Four targets** — Claude Code, Cursor, Codex, and OpenCode; the Cursor and Codex manifests are generated from one canonical source
- **Standalone too** — every plugin here also installs on all four targets *without* this catalog
- **Auto-updated** — each plugin entry pins a branch so you always get the latest compatible version
- **Schema-validated** — CI regenerates and validates all manifests on every push

## Supported targets

| Target | Minimum | Validated against | Catalog install | Install guide |
|--------|---------|-------------------|-----------------|---------------|
| [Claude Code](https://code.claude.com/docs/en/plugin-marketplaces) | 2.0.0 | **2.1.332** | ✅ marketplace | [claude-code.md](docs/user/install/claude-code.md) |
| [Cursor](https://cursor.com/docs/plugins) | 3.18.9 | **3.33.23** | ✅ team marketplace | [cursor.md](docs/user/install/cursor.md) |
| [Codex](https://developers.openai.com/codex/plugins) | 0.40.0 | **0.167.0** | ✅ marketplace | [codex.md](docs/user/install/codex.md) |
| [OpenCode](https://opencode.ai/docs/skills/) | 1.16.2 | **1.19.5** | ❌ no marketplace — install per plugin | [opencode.md](docs/user/install/opencode.md) |

Cursor 3.33.23 was checked against the official download API and a local `cursor --version`;
OpenCode 1.19.5 and Codex 0.167.0 were validated live on 2026-11-06 (see below). Claude Code 2.1.332 was
reviewed on 2026-11-25 against the published code.claude.com/docs/en/changelog (no live
CLI on this pass), advancing from the prior 2.1.327 confirmation — 2.1.331 adds
`optionalDependencies` to `plugin.json` (an adoption opportunity for this catalog's three
plugins, not this repo's own manifest) and announces that managed `extraKnownMarketplaces`
marketplaces start auto-updating by default on or after November 30, 2026 (opt out per
entry with `"autoUpdate": false`), noted in the install guide's Managed section; nothing
in 2.1.328 – 2.1.332 touches the marketplace manifest schema.
Codex 0.167.0 was validated live on 2026-11-06: `codex plugin marketplace add` plus
`codex plugin list` resolved this catalog's native `.agents/plugins/marketplace.json` with all
three plugins. Floors, verification methods, and OpenCode's documented capability gaps:
[platform-targets.md](docs/engineering/build-and-release/platform-targets.md).

## Catalog

| Plugin | Repo | Description |
|--------|------|-------------|
| `tamirs-superpowers` | [Tamircohen28/tamirs-superpowers](https://github.com/Tamircohen28/tamirs-superpowers) | A portable agent toolkit — 30 skills, 10 specialist agents, worktree hooks and MCP stubs — shipped from one canonical source to six agent surfaces across five platforms: Claude Code, Claude Desktop, Codex, Cursor, Gemini CLI and OpenCode. |
| `jose-claudinho` | [Tamircohen28/jose-claudinho](https://github.com/Tamircohen28/jose-claudinho) | AI assistant manager for Sport5 Fantasy World Cup 2026 — Plugin + MCP |
| `headhunter` | [Tamircohen28/headhunter](https://github.com/Tamircohen28/headhunter) | AI job-search co-pilot: CRM pipeline, interview prep, CV tailoring, job discovery, salary negotiation, and analytics — all from your terminal. |

Descriptions come from each plugin repo's GitHub description (`make sync-descriptions`).

Each of those repos is independently installable on all four targets — see its own
`docs/user/install/` directory.

## Prerequisites

- A supported host from the table above.
- **Contributors only:** Python 3 (used by `make generate` / `make validate` to regenerate and check manifests). No runtime dependencies are required to *install* plugins.

## Quick Start

**Contributors:** `make install` once, then `make validate` before every PR.

### Claude Code

Inside Claude Code or from the `claude` CLI:

```bash
# 1. Add this marketplace
claude plugin marketplace add Tamircohen28/tamirs-marketplace

# 2. Install the plugins you want
claude plugin install tamirs-superpowers@tamirs-marketplace
claude plugin install jose-claudinho@tamirs-marketplace
claude plugin install headhunter@tamirs-marketplace

# 3. Confirm they're installed
claude plugin list
```

Slash-command equivalent inside Claude Code:

```text
/plugin marketplace add Tamircohen28/tamirs-marketplace
/plugin install tamirs-superpowers@tamirs-marketplace
/doctor
```

### Codex

```bash
# 1. Add this marketplace (sparse checkout keeps the clone small)
codex plugin marketplace add Tamircohen28/tamirs-marketplace --ref main --sparse .agents/plugins

# 2. See what's available
codex plugin list --marketplace tamirs-marketplace

# 3. Install plugins
codex plugin add tamirs-superpowers@tamirs-marketplace
codex plugin add jose-claudinho@tamirs-marketplace
codex plugin add headhunter@tamirs-marketplace
```

The subcommand is `codex plugin add` — there is no `codex plugin install` and no `--source`
flag. Codex reads `.agents/plugins/marketplace.json`, **not** `.codex-plugin/marketplace.json`.

In the Codex app: **Settings → Plugins → + Add More…** and paste `https://github.com/Tamircohen28/tamirs-marketplace`.

### Cursor — team marketplace (Teams / Enterprise)

Org admins import this repo as a private team marketplace:

1. **Dashboard → Plugins & MCPs → Team Marketplaces → Add Marketplace → Import from Repo**
2. Repository: `https://github.com/Tamircohen28/tamirs-marketplace`
3. Save and assign distribution groups

Developers install optional plugins from the in-editor marketplace panel.

### Cursor — local development (any user)

Test a plugin locally before it is published or indexed remotely:

```bash
git clone https://github.com/Tamircohen28/tamirs-superpowers
ln -s "$(pwd)/tamirs-superpowers" ~/.cursor/plugins/local/tamirs-superpowers
```

Restart Cursor or run **Developer: Reload Window**.

### OpenCode

OpenCode has **no marketplace**, so this catalog cannot be added as an install source. Clone
the plugin you want — OpenCode discovers its skills natively from the `opencode.json` each
plugin repo ships:

```bash
git clone https://github.com/Tamircohen28/tamirs-superpowers
cd tamirs-superpowers
opencode
opencode debug skill    # verify what loaded
```

Details, config gotchas, and the full list of OpenCode capability gaps:
[docs/user/install/opencode.md](docs/user/install/opencode.md).

> Listed plugin repos must ship `.cursor-plugin/plugin.json` and `.codex-plugin/plugin.json` for Cursor and Codex installs to succeed. See [Troubleshooting](docs/user/troubleshooting.md).

## Documentation

Per-target install guides: [docs/user/install/](docs/user/install/README.md).
Full user guide, concepts, and troubleshooting are in [`docs/`](docs/README.md).

## Contributing

See [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md) — edit the Claude manifest, run `make generate`, and open a PR.

## License

---

MIT © [Tamir Cohen](https://github.com/Tamircohen28)

<p align="center"><a href="https://github.com/Tamircohen28">Have a Question?</a>&nbsp;·&nbsp;<a href="https://github.com/Tamircohen28/tamirs-marketplace/issues/new/choose">Open an Issue</a></p>
