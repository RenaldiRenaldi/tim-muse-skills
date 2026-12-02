# Faster-Whisper — subtitle otomatis dari narasi (word-level timestamps)

Repo: https://github.com/SYSTRAN/faster-whisper (27.180 stars, MIT, 2026-12-02)
Model: reimplementasi OpenAI Whisper memakai CTranslate2 — sampai 4x lebih cepat dari openai/whisper dengan akurasi sama dan memori lebih kecil.

## What this is
Transkripsi audio → teks, lengkap dengan timestamp per segmen DAN per kata. Ini adalah **solusi untuk masalah timing subtitle kita**: di video contoh "Lentera Senja" (2026-12-02), subtitle dibuat dari perkiraan panjang karakter sehingga meleset dari suara asli. Dengan faster-whisper, subtitle mengikuti ucapan yang sebenarnya, kata per kata.

## When to use
- Bikin subtitle (SRT/ASS) dari file narasi apa pun — TTS, rekaman suara Rey, atau audio lain — dengan timing yang benar.
- Transkripsi audio panjang (cerita, podcast) sebelum diedit.
- Deteksi bahasa otomatis + VAD (buang bagian tanpa suara).

## Install (verified from the repo README)
```bash
pip install faster-whisper
```
Syarat: Python 3.9+. **System ffmpeg TIDAK perlu** — audio di-decode oleh PyAV yang sudah membundel library FFmpeg. Model di-download otomatis dari Hugging Face Hub (Systran) saat pertama dipakai.

## Usage (verified from the repo README)
```python
from faster_whisper import WhisperModel

# CPU (yang ada di VM ini): int8, model kecil
model = WhisperModel("small", device="cpu", compute_type="int8")

segments, info = model.transcribe("narasi.mp3", beam_size=5)
print("Detected language '%s' with probability %f" % (info.language, info.language_probability))

for segment in segments:
    print("[%.2fs -> %.2fs] %s" % (segment.start, segment.end, segment.text))
```
**Peringatan dari README:** `segments` adalah *generator* — transkripsi baru jalan saat di-iterasi. Pakai `list(segments)` untuk menjalankan sampai selesai.

### Word-level timestamps (ini yang dipakai untuk subtitle akurat)
```python
segments, _ = model.transcribe("narasi.mp3", word_timestamps=True)

for segment in segments:
    for word in segment.words:
        print("[%.2fs -> %.2fs] %s" % (word.start, word.end, word.word))
```

### VAD filter (buang jeda tanpa suara)
```python
segments, _ = model.transcribe("narasi.mp3", vad_filter=True)
# Atur sensitivitas:
segments, _ = model.transcribe(
    "narasi.mp3",
    vad_filter=True,
    vad_parameters=dict(min_silence_duration_ms=500),
)
```

### Batched transcription (lebih cepat untuk file panjang)
```python
from faster_whisper import WhisperModel, BatchedInferencePipeline

model = WhisperModel("turbo", device="cpu", compute_type="int8")
batched_model = BatchedInferencePipeline(model=model)
segments, info = batched_model.transcribe("narasi.mp3", batch_size=16)
```

### Cara bikin SRT dari hasilnya
1. Transkripsi dengan `word_timestamps=True`.
2. Kelompokkan kata menjadi baris subtitle (maks ~42 karakter/baris, maks 2 baris per cue).
3. Waktu cue = `start` kata pertama sampai `end` kata terakhir di baris itu.
4. Tulis SRT — atau langsung ASS dengan header `PlayResX: 1920 / PlayResY: 1080` (pelajaran dari Lentera Senja: SRT tanpa PlayRes dirender libass dengan asumsi canvas 384p sehingga font jadi ~2,8x lebih besar dari yang diminta).
5. Burn ke video dengan ffmpeg (lihat skill `ffmpeg`).

## Model sizes — pilih sesuai VM
| Model | Cocok untuk |
|---|---|
| `tiny`, `base` | Paling cepat, akurasi cukup untuk subtitle narasi yang jelas |
| `small` | Rekomendasi untuk VM ini (CPU, akurasi bagus, masih ringan) |
| `medium`, `large-v3`, `turbo` | Akurasi tertinggi — `large-v3` download ~3 GB, terlalu berat untuk VM ini; hindari kecuali benar-benar perlu |
| `distil-large-v3` | Alternatif large-v3 yang lebih ringan (lihat README repo) |

## Tooling notes (this VM)
- CPU saja, tanpa GPU. GPU butuh cuBLAS + cuDNN CUDA 12 — TIDAK ada di VM ini, jangan pakai `device="cuda"`.
- Python 3.12 tersedia. Model pertama kali download dari Hugging Face — butuh internet, dan model besar makan waktu + disk; mulai dari `base`/`small`.
- Docker TIDAK jalan di VM ini.
- Integrasi terkait: WhisperX (diarisasi + word timestamps via wav2vec2), whisper-ctranslate2 (CLI), aTrain (GUI) — lihat README repo bagian "Community integrations".

## Aturan Rey (berlaku untuk skill ini)
- Rey kerja dari HP saja (tanpa komputer) — semua build jalan di VM ini, bukan di HP Rey.
- Bahasa Indonesia. Akun X Rey suspended — skip semua langkah yang butuh X.
- Visa habis + PayPal diblokir — gratis dulu; model Whisper gratis (MIT), jangan bayar API transkripsi apa pun tanpa izin Rey.
- Jangan publish/upload/submit apa pun tanpa izin Rey.
- ChillSenja nol pelanggaran monetisasi — musik bebas royalti/original saja.
