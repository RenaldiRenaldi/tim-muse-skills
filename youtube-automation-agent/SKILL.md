# YouTube Automation Agent — run a YouTube channel end-to-end with AI

## What this is
An open-source, self-hosted AI agent that runs a YouTube channel end to end: **researches topics, writes scripts, generates narration, visuals and video, optimizes SEO, and publishes after your approval, then learns from analytics**. Works with Gemini, OpenAI, OpenRouter, DeepSeek, and local Ollama. It has an interactive dashboard (Review Studio, Outlier Radar, YouTube Feed Simulator, Run Receipts, Multi-Platform Export Packs, Localization & Dubbing Studio) and a built-in MCP server so a coding agent can drive the channel pipeline directly from chat.

Relevant to Rey: the closest thing to a semi-automatic ChillSenja — research → script → video → SEO → publish (with approval) → learn from analytics, all in one system.

Repo: https://github.com/darkzOGx/youtube-automation-agent
Stars: **5,472** (verified 2026-12-02 via GitHub API) · License: **MIT** · Default branch: `master`

## How it works (the six stages)
| Stage | What the agent does | What you control |
|---|---|---|
| Research | Finds topics and builds a content strategy | Niche, audience, blocked topics |
| Script | Writes the hook, narrative, CTA, and metadata | Voice, format, length, brand direction |
| Production | Generates narration and visuals, then assembles a real MP4 | Provider choice and media fallbacks |
| Review | Runs quality checks and opens the video for review | Facts, media rights, edits, approval |
| Publish | Schedules and uploads approved content | Privacy, timing, final decision |
| Learn | Captures 24-hour and 7-day evidence, measures your chosen outcome, then proposes the next move | Choose the KPI and approve or reject each lesson |

## How to use
1. **Option A — explore the dashboard in 5 seconds (zero API keys):** clone the repo, `npm install`, `npm run demo`. Opens `http://localhost:3456` on an isolated temporary sandbox database. Publishing is disabled in demo mode.
2. **Option B — generate real MP4s locally (no Google Cloud Console required):** you only need **Node.js 18.17+** and **any one text provider** — including 100% free local Ollama or free-tier Google Gemini (`GEMINI_API_KEY`). Then: `npm install`, `npx playwright install chromium` (renders local motion videos; on Linux add `--with-deps`), `npm run walkthrough` (pick Gemini, Ollama, OpenAI, etc. — skip YouTube for now), `npm start`. Videos save locally to `data/videos/`, Shorts to `data/shorts/`, multi-platform export packs to `data/exports/`. FFmpeg is installed automatically with `npm install` via `ffmpeg-static`.
3. **CLI one-liner:** `npx youtube-automation-agent create "Why the Concorde failed" --short --recipe faceless-history`, or `--from-url <GitHub repo / blog URL>`. Docker alternative: `docker compose up -d` (Node + Chromium + FFmpeg pre-baked; add `--profile local` to bundle Ollama).
4. **Step 2 (optional) — connect YouTube for auto-scheduling & analytics:** create a project in Google Cloud Console, enable **YouTube Data API v3** and **YouTube Analytics API**, create an OAuth 2.0 client of type **Desktop app** (not Web application) and save the JSON as `config/credentials.json`. Under **Google Auth Platform → Audience**, add the Google account that owns the channel as a **test user** — otherwise sign-in fails with `Error 403: access_denied`. While the app is in Testing mode, Google expires the sign-in after 7 days. Run `npm run walkthrough` to finish OAuth, then open **Production readiness → Run verified check** before activating scheduled publishing.
5. **MCP server (Claude Code, Cursor, Windsurf, Antigravity):** add the built-in MCP server (`mcp/server.js`; skill in `skills/youtube-automation-agent/SKILL.md`) to the agent config, then ask in chat, e.g. "Ingest this GitHub release URL, build a video draft + 3 kinetic Shorts, and export a TikTok/Reels/X distribution pack."

## Requirements
- Node.js 18.17+.
- One text provider: free-tier Google Gemini, free local Ollama, or OpenAI / OpenRouter / DeepSeek.
- Playwright Chromium (for local motion video rendering).
- FFmpeg — auto-installed via `ffmpeg-static` on `npm install`.
- YouTube connection is optional and needs a Google Cloud project + OAuth Desktop-app credentials.

## Caveats for Rey
- **Publish only after Rey's approval** — this is built into the agent's Review stage; keep it that way. Never activate scheduled auto-publishing without Rey's explicit permission.
- **YouTube OAuth is fiddly:** the channel's Google account must be added as a test user, and Testing-mode sign-in expires after 7 days — expect to re-login regularly. Rey's Google account is renaldi25oktober@gmail.com.
- **Cheapest path is Gemini free tier or local Ollama** — prefer those; paid providers (OpenAI etc.) need a payment method, and Rey's Visa limit is exhausted / PayPal is blocked.
- **Monetization rule still applies:** royalty-free / original / permission-granted music only for ChillSenja; verify every video with your own eyes before it goes out.
- **The export packs include an X distribution pack — skip X.** Both of Rey's X accounts are suspended; do not rely on X for distribution.
- **Docker is not runnable on this VM** (proven for make.fun grade-local) — use the local Node path (Option B) or the demo, not `docker compose`.
- Rey uses an Android phone only (no laptop) and speaks Indonesian only — the agent runs everything on the VM; Rey only reviews and approves in chat.
