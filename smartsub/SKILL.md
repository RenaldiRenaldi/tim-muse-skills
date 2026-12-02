# SmartSub — free offline subtitles, translation, AI dubbing & voice cloning

## What this is
A free, open-source **desktop app (Windows / macOS / Linux)** that puts the whole subtitle pipeline in one place: **video → speech-to-text → subtitle translation → proofreading/polish → TTS dubbing → burn subtitles into the video**. Transcription runs on **local models (Whisper via whisper.cpp / faster-whisper, FunASR, Qwen3-ASR, FireRedASR, NVIDIA Parakeet)** — fully offline, files never leave the machine. Also: batch processing, online video download (paste a Bilibili / YouTube link to fetch material), GPU acceleration (NVIDIA CUDA, AMD/Intel Vulkan, Apple Core ML/Metal), an AI assistant / copilot, and **MCP + CLI automation** so an AI agent can drive it.

Relevant to Rey: subtitles and dubbing for ChillSenja videos (e.g. lyric subtitles, translated subtitles, dubbed versions) — free, offline, no per-minute API bill.

Repo: https://github.com/buxuku/SmartSub
Stars: **6,234** (verified 2026-12-02 via GitHub API) · License: **MIT** · Site: https://smartsub.linxiaodong.com · Releases: https://github.com/buxuku/SmartSub/releases

Note: the README is **Chinese-first** (`README.md`); English is `README_EN.md`, Japanese is `README_JA.md`. Most docs linked from the README are in Chinese — use the English README + the app's own UI for guidance, and translate specific docs when needed.

## Features (from the README)
- **8 transcription engines, switchable per task:** built-in `whisper.cpp`, `faster-whisper`, `FunASR`, `Qwen3-ASR`, `FireRedASR`, `NVIDIA Parakeet`, local `Whisper CLI`, plus no-GPU cloud transcription (9 providers). Local engines are fully offline; for Chinese use FunASR/FireRedASR, for English/European languages/Japanese use the matching Parakeet model. Whisper models: bigger = more accurate, slower, more VRAM. faster-whisper downloads a self-contained runtime inside the app; FunASR/Qwen3-ASR/FireRedASR/Parakeet run via the built-in sherpa-onnx native library, no extra environment needed.
- **OpenAI-compatible transcription** (`audio/transcriptions` protocol — `whisper-1`, `gpt-4o-transcribe`, etc.). OpenAI / Groq / SiliconFlow presets in the sidebar; other compatible endpoints via "Add custom", multiple allowed.
- **Translation, polish, TTS dubbing, voice cloning, subtitle burn-in** — the full pipeline in one app.
- **Privacy:** SmartSub collects and uploads no usage data, no analytics SDK. On launch it only checks for updates (GitHub Releases — can be turned off in settings) and a daily faster-whisper runtime check. Model downloads, video downloads, and cloud translation/transcription/dubbing only happen when you use those features, and content only goes to the service you chose. Crash diagnostics and logs stay on the machine, never auto-uploaded.

## How to use
1. **Download & install:** pick the installer for your OS/chip from GitHub Releases (macOS: `brew install --cask smartsub`, upgrade with `brew upgrade --cask smartsub`). GPU acceleration packs do not need to be chosen at download — install the app, then download the acceleration pack inside the app as needed (it auto-detects the GPU and recommends a plan; falls back to CPU automatically if no GPU).
2. **First run:** follow the new-user wizard to download one speech model (no GPU or don't want to download a model → configure cloud transcription instead). Whisper models can also be downloaded manually and imported (sources: Hugging Face `ggerganov/whisper.cpp` or the hf-mirror).
3. **Three steps:** import a video (or paste a YouTube/Bilibili link to download it) → transcribe → translate / polish / dub / burn subtitles → export.
4. **Automation (AI assistant / MCP / CLI):** the app ships a built-in CLI and MCP server — `smartsub setup cli --install`, then `smartsub setup mcp --client claude --install` (other MCP clients: copy the generic JSON config and merge the `smartsub` entry into the client's `mcpServers`). No extra Node.js install needed. Full guides: `docs/docs/features/ai-assistant.md` and `docs/docs/guides/automation.md` in the repo.
5. **From source (dev):** `yarn install`, then `yarn dev`.

## Requirements
- A desktop OS: Windows, macOS, or Linux (per-OS/chip installers on the Releases page; macOS Intel = CPU only, no GPU acceleration).
- One speech model downloaded once (or a cloud transcription service configured).
- GPU optional — CPU fallback is automatic; acceleration mode supports Auto / GPU-only / CPU-only with automatic downgrade + a diagnosis panel.
- No API keys needed for the local/offline path.

## Caveats for Rey
- **Desktop app — Rey cannot run it directly on his Android phone.** The agent runs the Linux build on the VM to process ChillSenja videos (subtitles/dubbing), or drives it via the MCP/CLI automation. Do not ask Rey to install it on his phone.
- **README and most docs are in Chinese** — use `README_EN.md` and translate before relying on a specific doc page.
- **Cloud options upload audio to third parties** (cloud transcription/translation/dubbing) — prefer the local offline models for privacy; only use a cloud service if Rey agrees.
- **Voice cloning: only clone Rey's own voice or a voice we have permission to use.** Never clone someone else's voice (artist, singer, public figure) without permission — that risks a strike / legal trouble and breaks the NOL-pelanggaran monetization rule.
- **Verify subtitles visually** before publishing — auto-transcription can mishear lyrics/names; check timing and spelling at full size.
- Free and open source, no payment needed for the local path. No X/Twitter involved.
