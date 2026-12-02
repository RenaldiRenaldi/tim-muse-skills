# Remotion Skills — skill resmi Remotion buat AI bikin video

Repo: https://github.com/remotion-dev/skills (8.604 stars, 2026-12-02)
Docs: https://www.remotion.dev/docs/agents/skills

## What this is
Paket skill resmi Remotion (format agentskills.io) yang mengajarkan AI cara kerja di proyek Remotion: bikin video secara programatik dengan React — komponen, animasi, transisi, caption, suara, font. Remotion sendiri (https://github.com/remotion-dev/remotion, 77k stars) adalah cara paling mapan untuk membuat video dari kode. Skill ini adalah "otak" yang membuat agen tahu best practice-nya.

## When to use
- Bikin video ChillSenja dari kode: template video musik lofi (background animasi + judul lagu + waveform), kinetic captions, lower third, transisi.
- Batch rendering: satu template dipakai ulang untuk banyak lagu/cerita.
- Saat builder (Codex) diminta bikin video Remotion — suruh baca skill yang relevan dulu, jangan cuma sebut nama style.

## The 14 skills (from the repo README)
| Skill | Use it for |
|---|---|
| `/remotion-best-practices` | Mencakup semua skill lain — pakai ini kalau ragu mau pakai yang mana |
| `/remotion-create` | Buat proyek/komposisi Remotion baru |
| `/remotion-markup` | Menulis markup React: komposisi, animasi, layout, tipografi, media, efek, audio, font, timing |
| `/remotion-studio` | Buka Studio untuk preview video |
| `/remotion-render` | Render video/still, export timeline OpenTimelineIO |
| `/remotion-maps` | Animasi peta: rute, marker, GeoJSON, flyover 3D CesiumJS |
| `/remotion-elements` | Cari/install/pakai komponen video reusable (Elements) |
| `/remotion-captions` | Caption/subtitle |
| `/remotion-saas` | Arsitektur aplikasi/SaaS berbasis Remotion |
| `/remotion-interactivity` | Membuat kode Remotion bisa diedit di Studio |
| `/remotion-docs` | Cari docs Remotion, ambil halaman apa pun sebagai Markdown |
| `/remotion-license` | Info lisensi, FAQ, syarat, tempat beli lisensi |
| `/remotion-upgrade` | Upgrade Remotion, paket terkait, dan skill yang terinstall |
| `/remotion-multimedia` | Multimedia berbasis browser dengan Mediabunny (metadata video/audio) |

## Install / use (verified from the repo README)
Di dalam proyek Remotion:
```bash
npx remotion skills add
```
Kalau Remotion belum terinstall di proyek, pakai `skills` CLI:
```bash
npx skills add remotion-dev/skills
```
Atau dengan GitHub CLI:
```bash
gh skill install remotion-dev/skills
```
Proyek baru dengan semua skill langsung:
```bash
npx create-video@latest --skills
```
Untuk builder Codex (yang tidak punya plugin skill): copy isi skill yang relevan (mis. `remotion-best-practices` + `remotion-markup` + `remotion-render`) ke dalam task file — jangan cuma sebut nama skillnya, builder tidak bisa fetch sendiri.

## Tooling notes (this VM)
- Node v24.22.1 tersedia — memenuhi syarat Node untuk Remotion.
- Render video butuh headless Chrome — **Chrome TIDAK terinstall di VM ini** (dicek 2026-12-02). Sebelum render besar, pastikan dulu cara rendernya jalan (atau render di tempat lain). Jangan mengarang bahwa render sudah dites kalau belum.
- Remotion core gratis; ada hal lisensi untuk penggunaan komersial tertentu — baca `/remotion-license` sebelum memakai untuk hal yang butuh lisensi. Jangan bayar apa pun tanpa izin Rey.
- Sudah disebut singkat di skill `code-video-films` (poin 6–7) — skill ini adalah versi lengkapnya yang didedikasikan.

## Aturan Rey (berlaku untuk skill ini)
- Rey kerja dari HP saja (tanpa komputer) — semua build jalan di VM ini, bukan di HP Rey.
- Bahasa Indonesia. Akun X Rey suspended — skip semua langkah yang butuh X.
- Visa habis + PayPal diblokir — gratis dulu; jangan bayar/lisensi apa pun tanpa izin Rey.
- Jangan publish/upload/submit apa pun tanpa izin Rey.
- ChillSenja nol pelanggaran monetisasi — musik bebas royalti/original saja.
