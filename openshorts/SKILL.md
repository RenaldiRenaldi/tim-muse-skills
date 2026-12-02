# OpenShorts — open-source OpusClip alternative (long video → viral Shorts)

## What this is
An open-source AI clip generator that turns long videos into viral 9:16 Shorts, TikToks and Reels: **AI moment detection, face tracking, subtitles and dubbing**. Self-host free (MIT), no watermark ever; or use the hosted cloud from $12/mo. It has 3 tools in one: **Clip Generator**, **AI Shorts** (UGC videos with AI actors), and **YouTube Studio** (thumbnails, titles, descriptions). It exposes an **MCP server and API for AI agents**.

Relevant to Rey: the cheapest way to multiply ChillSenja content — 1 long video → many Shorts, automatically, with subtitles and smart 9:16 reframing. Two people on camera? OpenShorts stacks them instead of shrinking the wide shot, puts captions on the seam, and switches to a face-tracked crop for solo shots — the AI picks the layout per video, nothing to configure.

Repo: https://github.com/mutonby/openshorts
Stars: **10,170** (verified 2026-12-02 via GitHub API) · License: **MIT** · Hosted: https://www.openshorts.app/

## The three tools
1. **Clip Generator** — upload a long-form video → ranked viral shorts with smart 9:16 reframing, face tracking, auto subtitles, hook text overlays.
2. **AI Shorts** — UGC marketing videos with AI actors, no camera/studio/actors. Pipeline: analyze (scrape a website URL + web research, or generate from a manual description) → script (AI writes viral hook-problem-solution-CTA scripts) → actor (generate AI actors with Flux 2 Pro or pick from a shared gallery) → voice (ElevenLabs TTS) → video (talking head via Hailuo 2.3 Fast img2video + VEED lipsync, or Kling Avatar v2 in Premium) → B-roll (AI-generated visuals with Ken Burns effect) → composite (FFmpeg final assembly with subtitles and hook overlays).
3. **YouTube Studio** — generate thumbnails, titles, and descriptions for YouTube.

## How to use (self-host)
1. **Clone:** `git clone https://github.com/mutonby/openshorts.git && cd openshorts`
2. **Configure (optional):** `cp .env.example .env`
3. **Start:** `docker compose up --build`
4. **Open the dashboard** at `http://localhost:5175`. Go to **Settings** and enter API keys (Gemini, fal.ai, ElevenLabs, Upload-Post). Then: Clip Generator (upload a long video → shorts), AI Shorts (describe a product or paste a URL → UGC video), YouTube Studio (thumbnails/titles/descriptions), UGC Gallery (browse generated videos and avatars).
5. **Agents:** the MCP server is on the same `/mcp` endpoint while your machine is on; the hosted cloud has an always-on endpoint at `mcp.openshorts.app`.

## Requirements
- **Docker & Docker Compose**, **8GB+ RAM**. Self-hosted speed: 5–8 min per 8-min video on CPU (hosted cloud: ~50s on NVIDIA GPU).
- **Google Gemini API key** (free — get it at Google AI Studio) — required for all AI features (viral moment detection, script generation, web research). A local LLM (Ollama, LM Studio, vLLM) can replace Gemini via `LLM_BASE_URL` — free, your hardware.
- **fal.ai API key** (pay-per-use, ~$0.50–1.50 per AI Short) — required for AI Shorts (actor generation, video, lip-sync).
- **ElevenLabs API key** (free tier available) — voiceover / dubbing.
- **Upload-Post API key** (10 free uploads/month, no credit card) — direct social posting. Optional **AWS S3** (~$0.023/GB) for cloud backup.

Free-tier summary from the README: Gemini free trial with generous limits (< $0.01 per 10-min video paid); local LLM free; fal.ai pay-per-use; ElevenLabs free tier; Upload-Post 10 free uploads/month.

## Caveats for Rey
- **Docker is NOT runnable on this VM** (proven for make.fun grade-local) — self-hosting needs another machine with Docker, or use the hosted cloud (from $12/mo, needs payment — Rey's Visa limit is exhausted and PayPal is blocked, so do not subscribe without Rey's explicit decision). Until then, use this skill as the design reference (what to clip, how to frame, subtitles, hooks) and produce Shorts with the other video skills (OpenMontage Clip Factory, HyperFrames, Remotion).
- **Gemini key is required for all AI features** — get the free key from Google AI Studio (Rey's Google account); never put keys in chat or files outside the secret store.
- **AI Shorts cost fal.ai credits** (~$0.50–1.50 each) — a paid step; get Rey's permission before generating AI-actor videos.
- **Auto-posting covers TikTok, Instagram, YouTube, Facebook, LinkedIn, Threads, Bluesky — and X. Skip X** (Rey's X accounts are suspended) and skip TikTok auto-posting (TikTok stopped per Rey's 23 Nov order; only YouTube ChillSenja for now unless Rey decides otherwise).
- **Never auto-post without Rey's approval.** Verify every clip with your own eyes (framing, captions, hook) before it goes out.
- Monetization rule: royalty-free / original / permission-granted music only.
