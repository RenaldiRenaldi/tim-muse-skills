# Marketing Skills for AI Agents — CRO, copywriting, SEO, analytics, growth

## What this is
A collection of AI agent skills focused on marketing tasks — **conversion optimization, copywriting, SEO, analytics, and growth engineering** — built for technical marketers and founders who want AI coding agents to help with marketing. Free and MIT-licensed. Each skill is a playbook the agent loads when the user asks for that kind of marketing work.

Relevant to Rey: growing ChillSenja + monetization — titles/descriptions that get clicked, YouTube SEO, content strategy, competitor research, and honest analysis of what is working. This is the marketing brain to pair with the video production skills (OpenMontage, youtube-automation-agent, code-video-films).

Repo: https://github.com/coreyhaines31/marketingskills
Stars: **63,855** (verified 2026-12-02 via GitHub API) · License: **MIT** · Site: https://marketing-skills.com

## The skills (~50 — the most relevant for Rey first)
- **For ChillSenja / content growth:** `seo-audit` (audit/diagnose SEO, why traffic dropped, why a page won't rank), `ai-seo` (get cited/recommended in AI answers — ChatGPT, Perplexity, AI Overviews), `programmatic-seo` (SEO pages at scale from templates + data), `content-strategy` (plan content, which topic/piece to prioritize), `copywriting` (write/rewrite page copy — homepage, landing, pricing, feature; which headline), `copy-editing` (edit, tighten, proofread, refresh copy), `social` (organic social content for LinkedIn, X, Instagram, TikTok, Facebook), `video` (create video with AI tools or code; which approach), `analytics` (set up/audit analytics; is a metric calculated right), `attribution` (which marketing drives revenue; is a channel really working), `competitors` (comparison/alternative pages — "X vs Y", "best X"), `competitor-profiling` (research competitors into dated profiles), `reverse-engineer-marketing` (how another company grew and what to copy), `marketing-plan` (full marketing / go-to-market plan), `marketing-ideas` (growth tactics, what to try for attention), `marketing-loops` (recurring marketing jobs an agent runs on a cadence/trigger), `launch` (plan a product/feature launch), `offers` (design/improve the offer; why it isn't selling), `pricing` (set pricing/packaging), `referrals` (referral/affiliate programs, word of mouth), `free-tools` (plan/build a free tool as marketing), `image` (create/generate/edit/optimize marketing images).
- **Also in the library:** `ab-testing`, `ad-creative`, `ads` (paid ads on Google, Meta, LinkedIn), `aso`, `churn-prevention`, `co-marketing`, `cold-email`, `community-marketing`, `conversion-tracking` (GA4, Google Ads, Meta, LinkedIn, TikTok), `customer-research`, `directory-submissions`, `emails`, `events`, `influencer-marketing`, `lead-magnets`, `link-building`, `marketing-council` (several expert takes on one decision), `marketing-psychology`, `onboarding`, `paywalls`, `popups`, `product-marketing`, `prospecting`, `public-relations`, `revops`, `sales-enablement`, `schema` (JSON-LD), `signup`, `site-architecture`, `sms` (SMS/MMS/WhatsApp marketing).

## How to use
- **Option 1 — CLI install (recommended):** `npx skills add coreyhaines31/marketingskills` (all skills), or `npx skills add coreyhaines31/marketingskills --skill cro copywriting` (specific ones), or `npx skills add coreyhaines31/marketingskills --list` (see what's available). The CLI detects installed agents and asks where to install — for Claude Code it installs into `.claude/skills/`; universal agents share `.agents/skills/`. Tip: if running the command from *inside* an agent session, the CLI runs non-interactively and may only install to `.agents/skills/` (which Claude Code does not read) — pass the agent explicitly: `npx skills add coreyhaines31/marketingskills -a claude-code`.
- **Option 2 — Claude Code plugin:** `/plugin marketplace add coreyhaines31/marketingskills`, then `/plugin install marketing-skills`. Note: `/plugin` only works in an interactive Claude Code CLI session — not on web, GitHub Actions, or other non-interactive environments; use Option 1 there, or `claude plugin marketplace add coreyhaines31/marketingskills` + `claude plugin install marketing-skills@marketingskills`.
- **Option 3 — OpenAI Codex plugin:** see the README's Codex section (same marketplace pattern for Codex).
- **Use it:** ask the agent for the marketing job in plain words ("audit our YouTube SEO", "write 5 titles for this ChillSenja video", "research what the top lofi channels do differently") — the agent loads the matching skill. For a Codex build, copy the relevant skill's `SKILL.md` into the task file; do not just name it.

## Requirements
- An AI coding agent (Claude Code, Codex, Cursor, Windsurf).
- The `npx skills` CLI (vercel-labs/skills) for Option 1.
- No API keys needed for the skills themselves (they are instruction playbooks). Any tool they recommend (analytics, ad platforms) needs its own account.

## Caveats for Rey
- **Skills advise; Rey decides.** Marketing advice is opinion until verified against real data — never invent metrics, views, or revenue. Check every claim against the real channel analytics.
- **Paid-ads skills (`ads`, `ad-creative`) assume ad spend — DO NOT spend.** Rey's Visa limit is exhausted and PayPal is blocked. Use the organic skills (SEO, content, social, copywriting) unless Rey explicitly approves a budget.
- **The `social` skill covers X — skip X.** Both of Rey's X accounts are suspended. Focus on YouTube (ChillSenja) and whatever Rey decides next.
- **Monetization rule still applies:** NOL pelanggaran — no clickbait that misleads, no copyrighted music, no reused content that risks a strike. Titles/descriptions must be honest.
- **Verified Partners fund the library** (vetted, disclosed tool integrations listed alongside neutral options, never influencing what the core skills recommend — rules in `tools/PARTNERS.md`). Treat any partner tool recommendation as a suggestion, not a default.
- Rey speaks Indonesian only and uses an Android phone only — the agent does the marketing work on the VM; Rey approves titles, copy, and plans in chat.
