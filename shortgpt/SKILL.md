# ShortGPT — experimental AI framework for YouTube Shorts / TikTok automation

## What this is
An **experimental** AI framework for automating Shorts/TikTok channel content. It simplifies video creation, footage sourcing, voiceover synthesis, and editing: an LLM-oriented video editing language, ready-to-use scripts and prompts, voiceover in 30+ languages, automated caption generation, asset sourcing from the web (Pexels API, Bing Images), and long-term memory/persistency of editing variables with TinyDB. The most popular use cases are YouTube automation and TikTok Creativity Program automation.

Relevant to Rey: a backup/alternative to `youtube-automation-agent` specifically for **short-form** content (Shorts/TikTok) — script → voice → footage → captions → rendered short, driven by an LLM.

Repo: https://github.com/RayVentura/ShortGPT
Stars: **8,233** (verified 2026-12-02 via GitHub API) · License: **MIT** · Default branch: `stable` · Docs: https://docs.shortgpt.ai/ · PyPI: `shortgpt` · Discord: https://discord.gg/uERx39ru3R

## The four engines
- **`ContentShortEngine`** — creating shorts: script generation through final rendering, including YouTube metadata.
- **`ContentVideoEngine`** — longer videos: audio generation, automatic background-video sourcing, caption timing, background assets.
- **`ContentTranslationEngine`** — dub and translate entire videos: takes a video file or YouTube link, transcribes the audio, translates it, voices it in a target language, adds captions, returns a new video in a totally different language.
- **`EditingEngine`** — automated editing using an Editing Markup Language and JSON: breaks the editing process into manageable, customizable blocks that LLMs can understand.

Technologies used (from the README): **MoviePy** (video editing/rendering), **OpenAI** (scripts and prompts), **ElevenLabs** (voice synthesis), **EdgeTTS** (Microsoft's FREE TTS — many more languages than ElevenLabs), **Pexels** (background footage), **Bing Image** (image sourcing).

## How to use
1. **Easiest — free Google Colab (recommended by the README, no install):** open the Colab notebook (link in the README's Quick Start), run the cells in order from top to bottom. Free, no installation setup.
2. **Local — Docker:** needs Docker; follow `installation-notes.md` in the repo. Build and run: `docker build -t short_gpt_docker:latest .` then `docker run -p 31415:31415 --env-file .env short_gpt_docker:latest`. A Gradio web interface opens at `http://localhost:31415`.
3. **Configure:** put API keys in `.env` (OpenAI for scripts, ElevenLabs for voice, Pexels for footage). EdgeTTS is free and can replace ElevenLabs for voiceover.
4. **Voiceover languages (30+ with EdgeTTS):** English, Spanish, Arabic, French, Polish, German, Italian, Portuguese, Russian, Mandarin Chinese, Japanese, Hindi, Korean, and more.

## Requirements
- Google Colab (free, recommended) **or** Docker for local runs.
- API keys in `.env`: OpenAI, ElevenLabs, Pexels (EdgeTTS is free and covers voiceover without a key).
- The framework is Python-based (MoviePy, TinyDB).

## Caveats for Rey
- **EXPERIMENTAL and less maintained than the other skills here.** The README itself says "More documentation incoming, please be patient", and the docs site is thin. Treat it as a backup/complement to `youtube-automation-agent`, not the first choice for ChillSenja automation.
- **Docker is NOT runnable on this VM** (proven for make.fun grade-local) — use the **free Google Colab path**, not the local Docker install.
- **OpenAI + ElevenLabs keys cost money.** Prefer EdgeTTS (free) for voiceover and free-tier Gemini where the framework allows it; do not buy API credits without Rey's explicit permission (Visa limit exhausted, PayPal blocked).
- **Never auto-publish.** Every short/video is reviewed by Rey first — same rule as all content work. The framework can render; publishing is a human decision.
- **TikTok auto-posting is out of scope for now** (TikTok stopped per Rey's 23 Nov order) and **X is suspended** — use this for YouTube Shorts only unless Rey decides otherwise.
- **Verify every rendered short with your own eyes** (captions, timing, footage relevance) before calling it done.
- Rey speaks Indonesian only and uses an Android phone only — the agent runs ShortGPT (Colab/VM) and brings finished drafts to Rey in chat.
