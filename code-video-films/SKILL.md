# Code Video Films — make films entirely in code with an AI coding agent

## What this is
A viral technique (late 2026, tens of thousands of GitHub stars): **make a film/video entirely in code — no video-generation model needed.** An AI coding agent writes the animation as HTML/Canvas/SVG/Three.js/WebGL, renders it frame by frame, assembles with ffmpeg, adds voice/music, and outputs a finished video. The same agent can also **reverse-engineer any video** shot by shot and tell you how to remake it.

Relevant to Rey: YouTube ChillSenja music videos/visuals, NexFlow 3D video needs, make.fun video/animation content.

## The three sources (all checked 2026-12-02)

### 1. lemo-opuscar — 99 film styles (23.8k stars)
Repo: https://github.com/lemomo-ai/lemo-opuscar
Gallery: https://lemomo-ai.github.io/lemo-opuscar/
- 99 ready film styles in 15 categories (explainers, launches, news, music videos...), each a style prompt + a demo film made entirely in code by Claude Opus 5.5.
- Workflow: pick a style → one-sentence brief to the agent, e.g. "Make a 45-second film in the watercolor style about the coffee farm my family runs. Warm female narrator."
- The agent works like a small studio, reading three guides:
  - `DIRECTOR.md` — how to direct: story, sound, rhythm, camera, performance, self-checks
  - `TECHNIQUE.md` — how to build: frame-by-frame rendering, voice, music, mixing
  - `styles/<style>/STYLE.md` — what that style looks/sounds like
- Install as a Claude Code plugin (`claude plugin marketplace add lemomo-ai/lemo-opuscar`, `claude plugin install lemo-opuscar@lemolab`), or copy `plugin/skills/lemo-opuscar/` into any agent's skills folder, or clone the repo and work in `films/<name>/`.
- Built for Claude (Fable/Opus/Sonnet, effort high). Other models may not reproduce the styles as well — verify output visually.
- You can also make a style your own (change a style or start blank, keep it in `~/lemo-my-styles/`).

### 2. awesome-opus5-5-videos — 703 viral-video prompts (17k stars)
Repo: https://github.com/yihui-dev/awesome-opus5-5-videos
Gallery: https://skillry.dev/ai-videos/opus-5-5
- 703 prompts in `prompts/` + `data/videos.json`; 418 with a live remake on Skillry. Categories: motion graphics (58), explainers (16), 3D scenes (14), games & interactive (12), latest prompts (30).
- How to use: open a prompt file, copy the block under **Prompt**, paste into Claude Opus 5.5 (or any agent running Opus 5.5), ask it to render the result as a single HTML file, then record the page for video.
- Every entry links to the creator's original post. Some creators shared only part of their prompt — those files say so.

### 3. rea-video — reverse-engineer any video (15.5k stars)
Repo: https://github.com/JuneYaooo/rea-video
Site: https://www.reavideo.ai/
- Give it any video (filmed, AI-generated, or coded) and it breaks it down shot by shot: what it is, how it was made, and how to remake it.
- Two outputs: a human-readable **report** (`report.html`/PDF) and **VIDEO.md** (open format, layered so an AI reads only what a question needs, fewer tokens).
- Install as a plugin (`codex plugin marketplace add JuneYaooo/rea-video`, `codex plugin add rea-video@rea-video` — Codex works; Claude Code equivalent exists) or tell an agent: "Install https://github.com/JuneYaooo/rea-video, then break down this video: /path/to/video.mp4".
- Needs ffmpeg + Python 3.10+. Optional: hook up a video-capable model (Gemini or Doubao) via endpoint + key for more accurate live/AI/3D calls and a reverse-engineered prompt per shot; works without one if the agent can see images.
- Note: the author has NOT launched any crypto token; any token using this name is a scam.

### 4. EffectCraft — free open-source motion graphics studio (9.5k stars)
Repo: https://github.com/storytold/effectcraft
Site: https://getartcraft.com/apps/effectcraft
- A free, open-source compositor (think After Effects alternative) written from scratch in pure Rust: compositions, layers, keyframes, 308 effects, layer styles, expressions, 3D cameras and lights, render queue. Native on macOS/Windows/Linux and in the browser.
- **Built for agents**: everything is scriptable — menu actions, timeline edits, property changes exposed as commands via CLI, JSON control channel, and MCP.
- Projects are versioned JSON (`.ecproj`) — diff cleanly in version control.
- Lottie import/export built in. No FFmpeg dependency — pure Rust codecs (VP9, AV1, HEVC, Opus).
- Use case for Rey: motion graphics / animated titles / compositing for ChillSenja videos, driven by an agent via MCP/CLI instead of hand-editing in an app. Young and moving fast — verify a build works before relying on it.

### 5. pixelfx — 244 pixel art effects as code (10.4k stars)
Repo: https://github.com/patch-gg/pixelfx
Gallery: https://patch-gg.github.io/pixelfx/
- 244 pixel art effects, every one a small piece of code: fire, explosions, magic, weather, UI, pickups, critters, moves, lightning, ice, sci-fi, melee, impacts, projectiles, spawn & death, arcane, holy, shadow, status, nature, transitions. Every character effect is "acted out" (wind-up, release, freeze on contact, recover).
- **Use in a browser game** (canvas, Phaser, PixiJS, Kaplay, three.js): import the code, no dependencies. `npm i github:patch-gg/pixelfx` or copy `src/core` + the effects you want.
- **Use in any engine** (Godot, Unity, GameMaker, Defold, LÖVE, Bevy): export sprite sheets — `node tools/render.mjs ice/frost-nova --sheet` writes a transparent PNG grid + Aseprite-style JSON. `node tools/sheets.mjs` exports the whole library.
- Every effect takes a `palette` (dark-to-bright hex ramp) — recolor without touching code.
- Includes a Claude Code skill to make NEW effects the way a picky pixel artist would: draft, render, look, refine. Method from Hugo Duprez ("code is clay, trust your eyes, feed your references").
- **Directly relevant to make.fun game builds** (arcade, survival, pirate...): drop these effects into a game for fire, explosions, magic, pickups, UI feedback — instead of drawing effects from scratch. Check the rendered effect visually before submitting.

### 6. Remotion — make videos programmatically with React (77k stars)
Repo: https://github.com/remotion-dev/remotion
Site: https://remotion.dev
- The most established tool in this set (77k stars, since 2020): write a video as React code — components, animations, transitions, captions, sound effects, fonts, color correction, shapes.
- Three ways to work: **agentically** (turn an idea into a video using your agent — has official [Agent Skills](https://www.remotion.dev/docs/agents/skills)), **interactively** (edit like a regular video editor), or **programmatically** (own your video as code).
- Video automation: design systems (library of animated assets), batch rendering (millions of videos on your own infra), publish video tools/apps.
- Get started: `npx create-video@latest`. Docs: 1,200+ pages + templates.
- Rendering: Node.js APIs, Lambda, Vercel, client-side rendering.
- Use case for Rey: the most production-ready option for ChillSenja videos — e.g. a template for lofi music videos (animated background + track title + waveform), rendered in batch for many tracks. Pair with the code-video approach: agent writes the Remotion composition, renders the video.

### 7. Remotion Agent Skills (8.6k stars) — the skill pack for Remotion
Repo: https://github.com/remotion-dev/skills
- 14 agent skills (agentskills.io format) for Claude Code, Codex, Cursor, Kimi Code, OpenCode:
  - `/remotion-best-practices` — encompasses all others (use when unsure)
  - `/remotion-create` — create a new Remotion project/composition
  - `/remotion-markup` — writing Remotion React markup: compositions, animations, layout, typography, media, effects, audio, fonts, timing
  - `/remotion-studio` — launch Studio to preview the video
  - `/remotion-render` — render video/still, export OpenTimelineIO timeline
  - `/remotion-maps` — map animations: routes, markers, GeoJSON, CesiumJS flyovers
  - `/remotion-elements` — find/install/use reusable video components
  - `/remotion-captions` — captions/subtitles
  - `/remotion-saas` — architecture for Remotion-powered apps
  - `/remotion-interactivity` — make Remotion code editable in Studio
  - `/remotion-docs` — search Remotion docs, fetch any page as Markdown
  - `/remotion-license`, `/remotion-upgrade`, `/remotion-multimedia` (Mediabunny)
- Install: `npx remotion skills add` (inside a Remotion project), or `npx skills add remotion-dev/skills`, or `gh skill install remotion-dev/skills`, or `npx create-video@latest --skills` for a new project with all skills.
- When starting a Remotion video task, copy the relevant skill(s) from this repo into the builder's task context (e.g. `remotion-best-practices` + `remotion-markup` + `remotion-render` for a standard video).

### 8. HyperFrames — open-source AI video editor by HeyGen (94k stars)
Repo: https://github.com/heygen-com/hyperframes
Site: https://hyperframes.studio
- The biggest one in this set (94k stars): edit your own footage, or create/remake any video with Claude Code, Codex, or the free Studio app. **Write HTML, render MP4.** No React required. Apache 2.0.
- Three ways: **Studio app** (no code, free plan; Pro $25/mo adds top video/image/voice/music models + 25,000 credits/mo), **your coding agent** (`npx skills add heygen-com/hyperframes`), or **chat** (Claude/ChatGPT/Grok beta via MCP).
- What you can make: branded UGC for TikTok/IG, video podcasts (multi-cam, auto-cut to speaker), product demos/launches from a website, faceless YouTube explainers, remake any video, social videos with kinetic captions, data viz/chart races/map animations, docs-to-video, motion graphics with code, decks, motion from Figma, Remotion projects ported.
- Skills: `/hyperframes`, `/reverse-any-video`, `/style-sampling` (5 proven series styles), `/slideshow`, `/figma`, `/remotion-to-hyperframes`, plus community skills (`prod-by-claude` = live-coded music videos — directly relevant to ChillSenja).
- Needs Node >= 22.19. Deterministic MP4 output (HTML/CSS/JS + media + seekable animations).
- Use case for Rey: the most complete all-in-one option — if one tool must be picked for ChillSenja + general video work, start here; use Remotion only if React-based templates are preferred.

### 9–12. The four foundations (from the same X post)
The original post lists 12 repos; the last four are the underlying tools everything above is built on:
- **Three.js** (https://github.com/mrdoob/three.js) — JavaScript 3D library, **120k stars**, MIT, since 2010. Easy-to-use, lightweight, cross-browser, general-purpose 3D: scenes, cameras, lighting, geometry, materials, meshes, animation loops. WebGL + WebGPU renderers (SVG/CSS3D as addons). Docs + examples at https://threejs.org/. Used by lemo-opuscar styles, awesome-opus5-5 prompts, and game builds. Runs in the browser; render frames and assemble with ffmpeg. For video: build the 3D scene in Three.js, animate it, capture frames, encode with ffmpeg.
- **GSAP** (https://github.com/greensock/GSAP) — GreenSock Animation Platform, **31,6k stars**, 100% FREE including every plugin (thanks to Webflow). Framework-agnostic JavaScript animation library, zero dependencies, used on 12M+ sites. Animate CSS, SVG, canvas, React, Vue, WebGL, colors, strings, motion paths — anything JavaScript can touch. Plugins: ScrollTrigger (scroll-based animation), SplitText, MorphSVG, MotionPath, FLIP, Observer, easings. Install: `npm install gsap` or CDN. For video: the motion/rhythm layer — text fly-ins, element bounces, scene transitions, sequencing with precise timing control.
- **Blender** (https://github.com/blender/blender) — the free and open source 3D creation suite, **22,9k stars**, GPL v3. Supports the ENTIRE 3D pipeline: modeling, rigging, animation, simulation, rendering, compositing, motion tracking, video editing. An agent (Muse) can drive it directly with Python scripts (bpy API): build scenes, set cameras/lighting, animate, render — no manual clicking. Use for real 3D scenes when code-only 3D (Three.js) is not enough. (NexFlow was kept for future 3D video needs — Blender-via-agent is the free alternative.)
- **FFmpeg** (https://github.com/FFmpeg/FFmpeg) — the multimedia Swiss-army knife, **68,7k stars**, mainly LGPL. Libraries (libavcodec, libavformat, libavfilter, libswscale, libswresample) + tools: `ffmpeg` (convert/manipulate/stream), `ffplay` (player), `ffprobe` (inspect). **Already installed on this VM: version 8.1.2.** Every video workflow above ends here: assemble frames → add audio/voice/music → encode MP4 (H.264/H.265/VP9/AV1). Common patterns: frames-to-video, add audio track, concat clips, scale/crop, extract audio, make GIF/preview.

## Source of this skill
X post by @okapi_fukugyo (2026-12-02, ~1M followers): "Museで動画を作るなら、この12個のリポジトリで制作スタジオ一式がそろう" — a free 12-repo video production studio for Muse. All 12 repos verified and saved here 2026-12-02. The post also links a follow-up about "Muse" skills (early-release, time-limited) — link was truncated in the mirror, not recovered.

## Core workflow (use for any film/video task)
1. **Pick the approach**: a lemo-opuscar style, an awesome-opus5-5 prompt, or reverse-engineer a reference video with rea-video first.
2. **Brief the builder in one sentence**: style + topic + length + narrator/voice + own photos/music if any.
3. **Builder writes code** (HTML/Canvas/Three.js), renders frame by frame, assembles with ffmpeg, adds voice + music + mixing.
4. **Verify with your own eyes**: watch the rendered video / check frames at full size before calling it done. Code-generated video can have visual glitches (wrong scale, clipping, unreadable text) — check like a screenshot check.
5. **Keep it original**: prompts/styles are starting points; the story, topic, and look must be Rey's own. For YouTube monetization: royalty-free/original/permission-granted music only (standing rule).

## Tooling notes (this VM)
- ffmpeg 8.1.2 is available. Python 3.10+ available. Node available.
- Our Codex builder runs gpt-6.1-sol via XingchiAPI — NOT Claude Opus 5.5. The styles/prompts were made for Opus 5.5; our builder may reproduce them less faithfully. Test one small film first and judge the output visually before committing to a big one.
- For a Codex build, copy the relevant `STYLE.md` / prompt text into the task file (with the repo path) — do not just name the style; the builder cannot fetch it itself.
- Research first (standing rule): if the look of something is unknown, search Google Images before building.
