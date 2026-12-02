# Auto-Editor — potong bagian senyap otomatis

Repo: https://github.com/WyattBlue/auto-editor (6.265 stars, Unlicense/public domain, 2026-12-02)
Site & docs: https://auto-editor.com — https://auto-editor.com/docs

## What this is
Aplikasi command-line yang **otomatis mengedit video dan audio** dengan menganalisisnya — terutama berdasarkan kenyaringan audio. Pekerjaan "first pass" yang paling membosankan (buang jeda diam/senyap di video panjang) dikerjakan otomatis. Punya agent skill sendiri: `npx skills add WyattBlue/auto-editor`.

## When to use
- Potong diam/jeda dari rekaman narasi atau video sebelum dirakit: narasi TTS, rekaman suara Rey, video cerita.
- Percepat pacing video (tambah `--margin` kecil supaya edit terasa natural).
- Export hasil edit ke Premiere/DaVinci/Final Cut/Shotcut/Kdenlive sebagai XML/EDL.

## Install — PERHATIAN: sudah TIDAK ada di pip
Dari halaman resmi https://auto-editor.com/installing (dicek 2026-12-02): **"The auto-editor cli is no longer being published on pip."** Jangan jalankan `pip install auto-editor` — paket itu sudah tidak diterbitkan.
Cara install yang benar:
- **Method 1 (direkomendasikan):** download binary resmi dari halaman GitHub Releases repo, rename jadi `auto-editor` (atau `auto-editor.exe` di Windows).
- **Method 2:** Homebrew — `brew install auto-editor` (macOS; ada juga Homebrew untuk Linux).
- **Method 3:** build dari source (lihat halaman installing).
- Verifikasi: `auto-editor --version`

## Usage (verified from the repo README)
```bash
# Paling sederhana: potong semua bagian senyap (default: edit by audio loudness)
auto-editor path/to/your/video.mp4
```
Hasil default: file baru (mis. `video_ALTERED.mp4`) di folder yang sama; file asli tidak diubah.

### Margin (pacing)
```bash
# Tambah padding 0,2 detik sebelum+sesudah bagian aktif (default 0.2s)
auto-editor example.mp4 --margin 0.2sec

# 0,3 dtk sebelum, 1,5 dtk sesudah
auto-editor example.mp4 --margin 0.3s,1.5sec
```

### Metode edit (--edit)
```bash
# Potong bagian dengan gerakan total < 2%
auto-editor example.mp4 --edit motion:threshold=0.02

# Default: audio, threshold 0.04, semua stream
auto-editor example.mp4 --edit audio:threshold=0.04,stream=all

# Pakai satuan dB (yang familier untuk editor video)
auto-editor example.mp4 --edit audio:-19dB

# Gabungkan metode
auto-editor example.mp4 --edit "(or audio:0.03 motion:0.06)"

# Label lanjutan: potong senyap, percepat bagian keras 1,5x
auto-editor example.mp4 --edit:2 audio:-12dB --when:2 speed:1.5
```

### Export ke editor lain
```bash
auto-editor example.mp4 --export premiere      # Adobe Premiere Pro (XML)
auto-editor example.mp4 --export resolve       # DaVinci Resolve
auto-editor example.mp4 --export final-cut-pro # Final Cut Pro
auto-editor example.mp4 --export shotcut       # ShotCut
auto-editor example.mp4 --export kdenlive      # Kdenlive
auto-editor example.mp4 --export edl           # CMX 3600 EDL
auto-editor example.mp4 --export clip-sequence # klip media individual
```

### Lihat yang dipotong (kebalikan default)
```bash
auto-editor example.mp4 --when-active cut --when-inactive nil
```

Opsi lengkap: `auto-editor --help` — referensi: https://auto-editor.com/ref/options

## Tooling notes (this VM)
- Binary rilis Linux tersedia di GitHub Releases — download dan pakai langsung; tidak butuh Docker (Docker TIDAK jalan di VM ini).
- ffmpeg 8.1.2 sudah terinstall di VM ini; auto-editor memakainya untuk decode/encode.
- Alur kerja dengan skill lain: auto-editor (buang senyap) → faster-whisper (subtitle akurat) → ffmpeg (rakit + burn subtitle).

## Aturan Rey (berlaku untuk skill ini)
- Rey kerja dari HP saja (tanpa komputer) — semua build jalan di VM ini, bukan di HP Rey.
- Bahasa Indonesia. Akun X Rey suspended — skip semua langkah yang butuh X.
- Visa habis + PayPal diblokir — gratis dulu; auto-editor public domain (Unlicense), jangan bayar apa pun tanpa izin Rey.
- Jangan publish/upload/submit apa pun tanpa izin Rey.
- ChillSenja nol pelanggaran monetisasi — musik bebas royalti/original saja.
