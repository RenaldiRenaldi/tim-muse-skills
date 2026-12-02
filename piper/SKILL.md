# Piper — teks jadi suara (TTS lokal, ada suara Jepang)

Repo: https://github.com/OHF-Voice/piper1-gpl (6.498 stars, GPL-3.0, 2026-12-02)
Suara & demo: https://rhasspy.github.io/piper-samples — Daftar suara: https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/VOICES.md

## What this is
Mesin text-to-speech neural yang **cepat, lokal, dan offline** — memakai espeak-ng untuk fonemisasi, model suara VITS yang di-export ke ONNX Runtime. Tidak butuh API key, tidak butuh internet saat bicara, dan tidak butuh GPU. Cocok untuk narasi video yang dibuat penuh oleh agen.

## When to use
- Narasi video (Cerita Senja, explainer, Shorts) saat butuh suara TTS lokal/offline sebagai alternatif dari TTS bawaan (`/opt/hatch/bin/tts`).
- Butuh suara bahasa lain — termasuk **Jepang (ja_JP)** dan **Indonesia (id_ID)**; total 60+ bahasa (daftar lengkap di docs/VOICES.md).
- Eksperimen suara: dengarkan sampel dulu di https://rhasspy.github.io/piper-samples/ sebelum memilih voice.

## Install (verified from repo README + docs/CLI.md)
```bash
pip install piper-tts
```

## Download voices (verified from docs/CLI.md)
```bash
# Lihat daftar suara yang tersedia
python3 -m piper.download_voices

# Download satu suara (contoh: Inggris AS)
python3 -m piper.download_voices en_US-lessac-medium
# File masuk ke direktori saat ini; pakai --data-dir <DIR> untuk mengubah lokasi
```
Setiap suara butuh 2 file: model `.onnx` + config `.onnx.json` (di-download otomatis oleh perintah di atas; sumber: Hugging Face `rhasspy/piper-voices`).

## Use — CLI (verified from docs/CLI.md)
```bash
# Teks jadi file WAV
python3 -m piper -m en_US-lessac-medium -f test.wav -- 'This is a test.'

# Baca teks dari file
python3 -m piper -m en_US-lessac-medium -f out.wav --input-file naskah.txt

# Opsi berguna: --sentence-silence (jeda antar kalimat, detik), --volume, --cuda (GPU, butuh onnxruntime-gpu)
```
Binary rilis (tanpa pip) juga ada: `echo "hello world" | ./piper -m model/en_GB-alan-medium.onnx -f test.wav` — lihat docs/CLI.md bagian "Binary Releases".

## Catatan penting
- **CLI lambat untuk pemakaian berulang** (model di-load tiap kali jalan). Untuk render banyak file, jalankan web server-nya (lihat docs/API_HTTP.md) atau render satu file panjang sekaligus.
- **Lisensi suara — WAJIB dicek.** Dari docs/VOICES.md: "Piper is intended for personal use and text to speech research only... Some voices may have restrictive licenses, so please review them carefully!" Setiap suara punya file `MODEL_CARD` berisi lisensinya. **Jangan pakai suara Piper di video yang dimonetisasi sebelum membaca MODEL_CARD suara itu.**
- Suara Jepang: bahasa `ja_JP` tersedia — pilih voice spesifik dari daftar `download_voices` / halaman sampel, jangan karang nama voice-nya.
- Suara Indonesia: bahasa `id_ID` tersedia — bandingkan kualitasnya dengan TTS bawaan sebelum memilih untuk produksi.

## Tooling notes (this VM)
- Python 3.12 tersedia. Piper jalan di CPU — tidak butuh GPU.
- Docker TIDAK jalan di VM ini.
- Output Piper adalah WAV — konversi ke MP3/AAC dengan ffmpeg kalau perlu (lihat skill `ffmpeg`).

## Aturan Rey (berlaku untuk skill ini)
- Rey kerja dari HP saja (tanpa komputer) — semua build jalan di VM ini, bukan di HP Rey.
- Bahasa Indonesia. Akun X Rey suspended — skip semua langkah yang butuh X.
- Visa habis + PayPal diblokir — gratis dulu; Piper gratis (GPL), jangan bayar suara/API TTS apa pun tanpa izin Rey.
- Jangan publish/upload/submit apa pun tanpa izin Rey.
- ChillSenja nol pelanggaran monetisasi — musik bebas royalti/original saja; dan cek lisensi MODEL_CARD tiap suara sebelum dipakai di video monetisasi.
