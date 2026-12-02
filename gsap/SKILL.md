# GSAP — animasi gerakan dan teks pakai timeline

Repo: https://github.com/greensock/GSAP (31.675 stars, 2026-12-02)
Site & docs: https://gsap.com — https://gsap.com/docs

## What this is
GreenSock Animation Platform — library animasi JavaScript yang **100% GRATIS termasuk semua plugin** (berkat Webflow), tanpa dependensi, dipakai di 12 juta+ situs. Animasikan CSS, SVG, canvas, React, Vue, WebGL, warna, string, motion path — apa pun yang bisa disentuh JavaScript. Inti kekuatannya: sequencing (timeline) yang presisi, easing, dan keandalan lintas browser.

## When to use
- Lapisan gerak untuk video yang dibuat dari kode (bareng Remotion/HyperFrames/HTML canvas): teks terbang masuk (kinetic typography), transisi adegan, elemen memantul, animasi sepanjang path.
- Animasi web/game (make.fun): UI, judul, efek masuk/keluar.
- Scroll-driven animation untuk halaman (ScrollTrigger).

## Install (verified from the repo README)
CDN:
```html
<script src="https://cdn.jsdelivr.net/npm/gsap@3.15/dist/gsap.min.js"></script>
```
NPM:
```bash
npm install gsap
```
```javascript
import gsap from "gsap";

// Plugin lain:
import ScrollTrigger from "gsap/ScrollTrigger";
import Flip from "gsap/Flip";
import Draggable from "gsap/Draggable";

// atau semuanya dari file "all":
import { gsap, ScrollTrigger, Draggable, MotionPathPlugin } from "gsap/all";

// jangan lupa register plugin
gsap.registerPlugin(ScrollTrigger, Draggable, Flip, MotionPathPlugin);
```
File NPM adalah ES module; folder `/dist/` berisi file UMD untuk kompatibilitas.

## Core patterns
```javascript
// Tween sederhana
gsap.to(".judul", { x: 100, opacity: 1, duration: 1, ease: "power3.out" });

// Timeline — urutan animasi yang presisi (ini yang dipakai untuk video)
const tl = gsap.timeline();
tl.from(".baris1", { y: 40, opacity: 0, duration: 0.6 })
  .from(".baris2", { y: 40, opacity: 0, duration: 0.6 }, "-=0.3")
  .to(".logo", { scale: 1.1, duration: 0.4 });

// Animasi sepanjang path
gsap.to(".objek", { motionPath: { path: "#jalur", align: "#jalur" }, duration: 3 });
```

## Plugins (semua gratis)
| Plugin | Untuk |
|---|---|
| ScrollTrigger (+ ScrollSmoother) | Animasi berbasis scroll — standar industri |
| SplitText | Pecah teks per huruf/kata/baris (kinetic captions) |
| MorphSVG | Morph satu bentuk SVG ke bentuk lain |
| MotionPath | Animasikan objek mengikuti path |
| FLIP | Animasi perubahan layout yang mulus |
| Draggable | Seret objek (interaktif) |
| Observer | Normalisasi event (scroll, sentuh, mouse) di semua device |
| + semua ease | Ease Visualizer: https://gsap.com/docs/v3/Eases |

React: ada paket `@gsap/react` dengan hook `useGSAP()` (pengganti `useEffect`/`useLayoutEffect` + cleanup otomatis) — lihat https://gsap.com/react.

## Lisensi
Lisensi standar "no charge" GreenSock: https://gsap.com/standard-license — gratis termasuk penggunaan komersial.

## Tooling notes (this VM)
- Node v24.22.1 tersedia; `npm install gsap` jalan lokal, tanpa Docker.
- Untuk video: GSAP adalah lapisan gerak di dalam halaman HTML/Canvas yang lalu di-render frame-by-frame dan dirakit ffmpeg (lihat skill `code-video-films` + `ffmpeg`).
- Sudah disebut singkat di skill `code-video-films` (poin 10) — skill ini adalah versi lengkapnya yang didedikasikan.
- Cheat sheet: https://gsap.com/cheatsheet — Demo: https://demos.gsap.com

## Aturan Rey (berlaku untuk skill ini)
- Rey kerja dari HP saja (tanpa komputer) — semua build jalan di VM ini, bukan di HP Rey.
- Bahasa Indonesia. Akun X Rey suspended — skip semua langkah yang butuh X.
- Visa habis + PayPal diblokir — gratis dulu; GSAP 100% gratis, jangan bayar apa pun tanpa izin Rey.
- Jangan publish/upload/submit apa pun tanpa izin Rey.
- ChillSenja nol pelanggaran monetisasi — musik bebas royalti/original saja.
