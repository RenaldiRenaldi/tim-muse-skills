# OpenMontage — agentic video production studio

## What this is
The world's first open-source, agentic video production system: **12 production pipelines, 100+ tools, 700+ agent skill and production-knowledge files**. It turns an AI coding assistant (Claude Code, Cursor, Copilot, Windsurf, or Codex) into a full video production studio. Instead of generating a single clip from a prompt, it runs an end-to-end production pipeline — the same structured process a real production team follows — automated by the agent. It can also build finished video from **real footage** pulled from free/open sources (Pexels, Archive.org, NASA, Wikimedia, Unsplash), ranked semantically and edited into a proper timeline.

Relevant to Rey: the studio layer for ChillSenja + all future content — explainers, cinematic teasers, podcast repurposing, clip factory (long video → many Shorts), localization/dubbing.

Repo: https://github.com/OpenMontageInc/OpenMontage
Stars: **84,952** (verified 2026-12-02 via GitHub API) · License: **AGPLv3** · Site: https://openmontage.ai (YouTube: @OpenMontage)

## The pipelines (each a complete workflow, idea → finished video)
| Pipeline | What it produces | Best for |
|---|---|---|
| Animated Explainer | AI-generated explainer with research, narration, visuals, music | Educational content, tutorials, topic breakdowns |
| Animation | Motion graphics, kinetic typography, animated sequences | Social media, product demos |
| Avatar Spokesperson | Avatar-driven presenter videos | Corporate comms, training |
| Cinematic | Trailer, teaser, mood-driven edits | Brand films, teasers, promos |
| Clip Factory | Batch of ranked short-form clips from one long source | Repurposing long content for social media |
| Documentary Montage | Thematic montage from a CLIP-indexed corpus of free stock footage / open archives | Video essays, mood pieces, real-footage videos without paid generation APIs |
| Hybrid | Source footage + AI-generated support visuals | Enhancing existing footage |
| Localization & Dub | Subtitle, dub, translate existing video | Multi-language distribution |
| Podcast Repurpose | Podcast highlights to video | Podcast marketing, audiograms |
| Screen Demo | Polished software screen recordings / walkthroughs | Product demos, tutorials |
| Talking Head | Footage-led speaker videos | Presentations, vlogs, interviews |

Every pipeline follows the same flow: `research -> proposal -> script -> scene_plan -> assets -> edit -> compose`. Each stage has a dedicated **director skill** (a markdown instruction file) that teaches the agent exactly how to execute that stage. The agent reads the pipeline manifest (YAML), uses the tools, self-reviews, checkpoints state, and asks for **human approval at creative decision points**. Web research is a first-class stage — before writing any script, the agent searches YouTube, Reddit, Hacker News, news and academic sources, then cites everything in a research brief.

**Backlot board:** a local board that fills itself in as the pipeline runs — stages light up, the script lands as a screenplay page, scene cards shimmer while assets generate, and every provider decision and dollar spent is on the wall. The storyboard is a real approval gate: asset generation pauses on a scene-by-scene contact sheet (takes, prompts, per-asset cost, quality scores) so visuals are approved *before* the render.

Sample costs from the README (generation cost only, via fal.ai etc.): 60-second Pixar-style animated short **$1.33**; 50-second vertical transformation film **~$4**; music-only showcase of seven generated worlds **~$5**.

## How to use
1. **Prerequisites:** Python 3.10+, FFmpeg, Node.js — a patched release on the 22.x (22.23.4+), 24.x (24.22.1+) or 26.x (26.12.1+) line — and an AI coding assistant.
2. **Install & run** (from the README): clone the repo, `cd OpenMontage`, run `make setup`. Without `make` (macOS/Linux): create a venv, install `requirements.txt`, `cd remotion-composer && npm install`, install `piper-tts`, copy `.env.example` to `.env`.
3. **Agent first read:** the agent reads `AGENT_GUIDE.md`, then `PROJECT_CONTEXT.md`. Do not improvise the production workflow — real work goes through `pipeline_defs/` (YAML manifests), stage director skills in `skills/pipelines/`, and tool discovery via the registry.
4. **Brief it in one sentence**, e.g. "Here's a YouTube Short I love. Make me something like this, but about quantum computing." The agent picks the right pipeline first, then reads the manifest, then the stage skill, then uses tools.
5. **Approve at the gates:** you get 2–3 differentiated concepts, an honest tool path, cost estimates, and a sample before full production. Every creative decision gets human approval.
6. **Self-review before delivery:** ffprobe validation, frame sampling, audio level analysis, delivery promise verification, subtitle checks. Every provider selection is scored across 7 dimensions with an auditable decision log.
7. Render runtime is picked at proposal time: **Remotion** (default for data-driven explainers and the existing React scene stack) or **HyperFrames** (default for motion-graphics-heavy briefs as HTML + GSAP). See `skills/core/hyperframes.md` for the decision matrix.

## Requirements
- Python 3.10+, FFmpeg (already on this VM: 8.1.2), Node.js 22.23.4+ / 24.x / 26.x (patched release — check the VM's Node version first; older Node will not work), an AI coding assistant.
- Provider API keys per pipeline — see `docs/PROVIDERS.md` (image/video models via fal.ai, narration, music, etc.). Costs are small per video (~$1–5 in the README examples) but real.
- Local LLM support via Ollama / LM Studio is listed as "coming soon" — cloud LLM for now.

## Caveats for Rey
- **Costs real money per video** (small, ~$1–5 each, but needs provider API keys + a payment method). Rey's Visa limit is exhausted and PayPal is blocked — check which providers have a usable free tier before starting a production, and never start a paid generation without Rey's explicit permission.
- **License is AGPLv3** (copyleft). Using it to make videos is fine; if we ever modify and distribute the software itself, the share-alike terms apply.
- **Node version is strict** (patched 22.23.4+). Verify the VM's Node version before setup; an older Node will fail.
- **Our builder is Codex (gpt-6.1-sol via XingchiAPI), not Claude.** OpenMontage supports Codex, but most of its examples were built with Claude-family agents — test one small production first and judge the output visually before committing to a big one.
- **Never publish/upload anything without Rey's approval** — the pipeline's own approval gates match this rule; keep them on.
- **Monetization rule still applies:** royalty-free / original / permission-granted music only for ChillSenja; verify every rendered video with your own eyes before calling it done (same discipline as a screenshot check).
- Rey uses an Android phone only (no laptop) and speaks Indonesian only — the agent does all the work on the VM; Rey only approves in chat.
