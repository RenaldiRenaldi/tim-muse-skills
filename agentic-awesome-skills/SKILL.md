# Agentic Awesome Skills — catalog of 3,000+ reusable agent skills

## What this is
A library of **3,192+ installable `SKILL.md` playbooks** for Claude Code, Codex, Cursor, Gemini CLI and other AI coding agents. **AAS Core** helps Codex or Claude search the complete local catalog, record the skills the agent chooses, and preview a plan you can inspect before changing a target. Core does not rank or recommend skills. Also offers a CLI, MCP server, and plugins. Current release **v21.7.0**.

Relevant to Rey: **the skill search engine.** Whenever a specific skill is needed — for a Forge task, a content job, a game build, anything — search this catalog first instead of researching from zero. Bundles group skills by role (e.g. `Web Wizard`, `Security Engineer`, `OSS Maintainer`); workflows give ordered playbooks for planning, shipping, testing, and auditing.

Repo: https://github.com/sickn33/agentic-awesome-skills
Stars: **50,693** (verified 2026-12-02 via GitHub API) · License: **MIT** (original code; original written content CC BY 4.0; imported skills retain their own license and attribution requirements) · Site: https://aaskills.tech/ · Previously named **Antigravity Awesome Skills**. Independent community project, not affiliated with or endorsed by Google.

## How to use
1. **Browse the catalog** at https://aaskills.tech/ or in [`CATALOG.md`](https://github.com/sickn33/agentic-awesome-skills/blob/main/CATALOG.md). The canonical playbooks live in `skills/`; `skills_index.json` provides machine-readable discovery. Start with [Getting Started](https://github.com/sickn33/agentic-awesome-skills/blob/main/docs/users/getting-started.md) and [Usage](https://github.com/sickn33/agentic-awesome-skills/blob/main/docs/users/usage.md).
2. **Install selected skills directly from GitHub** (with GitHub CLI and `gh skill` available). Example — Codex, user scope, pinned to v21.7.0:
   - Preview: `gh skill preview sickn33/agentic-awesome-skills skills/brainstorming/SKILL.md@v21.7.0`
   - Install: `gh skill install sickn33/agentic-awesome-skills skills/brainstorming/SKILL.md --agent codex --scope user --pin v21.7.0`
   - To update a pinned skill, preview it at the newer release tag and repeat the install with that tag. For other agents, switching from an npm install, downloading a ZIP, or updating a Git clone, see the [installation and update guide](https://github.com/sickn33/agentic-awesome-skills/blob/main/docs/users/getting-started.md#install-and-update-without-npm).
   - `--agent` values include `claude-code`, `cursor`, `gemini-cli` (see the README's "Choose Your Tool" table). For a custom skill directory, use `--dir <directory>` instead of `--agent`/`--scope`. For Claude Code and Codex plugin installation, see the [plugin guide](https://github.com/sickn33/agentic-awesome-skills/blob/main/docs/users/plugins.md).
3. **AAS Core (agent-first preview):** Codex or Claude inspects the project and chooses exact skills. The read-only `compose_stack` tool validates the chosen IDs and structure in memory; a client or the `aas` CLI can persist `aas-stack.json` and optional selection evidence. `aas stack validate` checks the manifest; `aas stack plan` writes an immutable preview for review. Manifests have a technical maximum of 128 skills. The [Workbench](https://aaskills.tech/workbench) reviews stack and plan artifacts in browser memory without accessing the filesystem.
4. **Bundles & workflows:** bundles suggest related skills; workflows describe the order to use them. They are guidance for selecting and running skills, not additional packages to install. Recommended specialized plugins (Claude Code and Codex) include AAS Web App Builder (10 skills), AAS Product Design Studio (10), AAS Security Engineer (10), AAS Secure App Builder (9), AAS Documents & Presentations (9) — see the plugin guide.

## Requirements
- GitHub CLI (`gh`) with `gh skill` for the direct install path, or a Git clone / ZIP download.
- An agent host: Codex, Claude Code, Cursor, Gemini CLI, etc.
- **npm publishing is paused** (the maintainer account is locked) — use GitHub for current skills and updates, not npm.

## Caveats for Rey
- **This is a CATALOG, not one skill.** Do not install 3,192 skills at once — that overloads the agent. Pick exact skills for the job at hand (preview first, install pinned by version). If too many installed skills overload the host, follow the [selective activation guide](https://github.com/sickn33/agentic-awesome-skills/blob/main/docs/users/agent-overload-recovery.md) or use the installer's `--risk`, `--category`, and `--tags` filters.
- **AAS Core "apply" and recovery are experimental** — use the supported preview path only (validate + plan preview). Structural/identity validity does not certify semantic fit, compatibility, setup correctness, operational safety, or safety to apply. Read the [AAS Core preview guide](https://github.com/sickn33/agentic-awesome-skills/blob/v21.7.0/docs/users/aas-core.md) for setup and exact trust boundaries.
- **Imported skills retain their own licenses** — check a skill's license/attribution before using it in a paid or published task.
- **Verify any skill's quality before relying on it** for a make.fun build, a Forge task, or a published video. A catalog entry is not a guarantee.
- **Nothing here costs money** (the library itself is free) — but a skill may recommend a paid tool; that still needs Rey's explicit permission (Visa limit exhausted, PayPal blocked).
- Rey speaks Indonesian only and uses an Android phone only — the agent searches the catalog and installs skills on the VM; Rey only sees the result.
