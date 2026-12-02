# taste-skill — give your coding agent taste (art direction + browser check)

## What this is
Agent skills that give coding agents **taste: art direction, reference images, and a browser check instead of generic AI pages**. The repo holds one skill, **`design-taste-frontend`** (v2.5). You ask the agent to build or redesign a company/product site; the agent loads the skill, copies `assets/` into the project, starts from `assets/starter.html`, and runs a checker in a real browser before handing the page over. Every build starts by classifying the client's business (`software`, `gaming`, `tech`, `product`, `service` or `place`) and planning the page screen by screen before writing markup.

Relevant to Rey: this directly answers Rey's repeated complaint about make.fun builds — **"shot jelek", "gak bener"**. A builder with taste + a browser self-check produces visibly better pages. The skill is built for company/product websites, not games — but its method (art direction, reference images, one design system, real photos/UI, browser check before handover) is exactly what our game builds have been missing. Also relevant: the related desktop app **TasteCode** (free, open source, tastecode.dev) and the moved skills in `taste-skill-classics` / `imagegen-skills`.

Repo: https://github.com/Leonxlnx/taste-skill
Stars: **124,267** (verified 2026-12-02 via GitHub API) · License: **MIT** · Site: https://tasteskill.dev

## How it works (v2.5)
1. **Deal tokens and layout.** `scripts/start.mjs` deals a palette made for the trade and a Google Fonts pairing for the page kind (`library/palettes.json`, `library/type.json`); `assets/layout/deal.mjs` deals a hero layout (`split`, `centred`, `product`, `photo`, `place`, `collage`, `editorial`, `word`, `film`, `statement` or `triptych`).
2. **Start from one system.** `assets/starter.html`, `assets/system.css` and `assets/layout/layout.css` enforce one section per screen at desktop (1440×900), equal left and right content edges, a fixed navigation bar and a single-screen closing footer.
3. **Show real product UI and real photographs.** Software/tech pages populate lit feature cards with rewritten HTML UI fragments and node-and-line diagrams, with real brand and interface SVGs resolved locally by `scripts/icons.mjs`. Place/shop/hospitality pages lead with curated photographs (`scripts/photos.mjs`, `assets/photos/`), typography and flat colour, crediting sources in one expandable footer line — never passing library photos off as the client's own.
4. **Check in a real browser before handover.** The checker audits the served/built page (layout, long-headline stress tests, etc.) — the agent fixes what the check finds.
5. Everything is a plain Node 22+ script in the skill folder; none installs anything.

Tool scripts: `scripts/start.mjs` (palette + fonts), `assets/layout/deal.mjs` (hero layout) + `check.mjs`, `scripts/photos.mjs` (vetted photos + one footer credit line), `scripts/icons.mjs` (real brand/interface icons as local SVG), `scripts/effects.mjs` + `scripts/moments.mjs` (shader grounds and moments per page kind).

Moved skills (same install names, new repos): `high-end-visual-design`, `minimalist-ui`, `industrial-brutalist-ui`, `gpt-taste`, `stitch-design-taste`, `design-taste-frontend-v1`, `design-taste-frontend-v2-experimental` → `Leonxlnx/taste-skill-classics`; `imagegen-frontend-web`, `imagegen-frontend-mobile`, `brandkit`, `image-to-code` → `Leonxlnx/imagegen-skills`; `redesign-existing-projects` is now part of `design-taste-frontend` (it audits an existing page in a real browser before changing anything).

## How to use
- **Install via the skills CLI:** `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"`
- **Claude Code plugin:** `/plugin marketplace add Leonxlnx/taste-skill` then `/plugin install taste-skill@taste-skill` (namespaced `taste-skill:`, no collision with other skills). `/plugin update` upgrades later.
- **Codex plugin:** same marketplace pattern for Codex (see the README's Codex section).
- **`./install.sh`** symlinks the skill into Claude Code (`--codex` for Codex, `--all-agents` for both), so a `git pull` updates it in place. Already have it? Run the install command again.
- **Use it:** ask the agent to build or redesign a site. Works with an empty folder (static page from `assets/starter.html`) or an existing React, Vue, Svelte, Astro or Tailwind project (built in its own stack, kit served from its public folder); a Next.js brief is built as a static export. Shaders/scroll effects only where the page kind earns them.
- **For make.fun game builds (our adaptation):** copy the skill's method into the builder's task file — classify the game's genre first, deal one palette + one font pairing, pick one hero/layout system, use real reference images (Google Images first, standing rule), and run a browser check of the game + screenshots before handing over. Do NOT just name the skill — the builder cannot fetch it itself; paste the relevant rules into the task.

## Requirements
- **Node 22+** and an installed **Chrome, Edge or Chromium** (set `CHROME_PATH` if it is in a non-standard place).
- **ffmpeg optional** (WebP output and the phone crop of a hero photograph in `photos.mjs`). On this VM: ffmpeg 8.1.2 is installed.
- **It installs nothing and needs no API keys.** Bundled Wikimedia Commons photographs work offline; fetching additional photographs or icons uses network access (Google Fonts, brand icons).

## Caveats for Rey
- **This skill is for websites, not games.** Its palettes/layouts/photos system is built for company and product pages. For make.fun games, use the *method* (taste + reference images + browser check), not the website templates literally. Game UI still needs our own build pipeline and the standing screenshot discipline.
- **The browser check needs Chromium** — verify Chromium is available on the builder VM before relying on the check step (donto's gardening build failed exactly on Chromium not starting). If the check cannot run, say so openly instead of claiming the page was checked.
- **Screenshot standard still applies:** check shots with your own eyes at 1280px AND 512px, in detail, with logic (scale, positions, numbers must make sense). A skill does not replace the human-eye check.
- **Free, no API keys, no payment** — safe to use anytime. No X/Twitter involved.
- Rey uses an Android phone only (no laptop) and speaks Indonesian only — the agent applies the skill on the VM; Rey judges the visual result.
