# FFmpeg — encode dan ekspor ke MP4

Repo: https://github.com/FFmpeg/FFmpeg (68.708 stars, mayoritas LGPL, 2026-12-02)
Site & docs: https://ffmpeg.org — Wiki: https://trac.ffmpeg.org

## What this is
Kumpulan library + tool multimedia untuk memproses audio, video, subtitle, dan metadata. **Setiap workflow video di skill lain berakhir di sini**: rakit frame jadi video, tambah audio/narasi/musik, burn subtitle, potong, scale, export MP4.

## Status di VM ini — SUDAH TERINSTALL
```bash
ffmpeg version 8.1.2   # terverifikasi 2026-12-02
```
`ffprobe` (inspeksi file) juga tersedia. Tidak perlu install apa pun.

## Libraries (dari README repo)
- `libavcodec` — codec (encode/decode)
- `libavformat` — container/format + I/O
- `libavutil` — util (hash, dsb.)
- `libavfilter` — filter graph (ubah audio/video yang sudah di-decode)
- `libavdevice` — akses capture device
- `libswresample` — mixing/resampling audio
- `libswscale` — konversi warna/scale

## Tools
- `ffmpeg` — convert/manipulasi/stream multimedia
- `ffplay` — player minimalis
- `ffprobe` — inspeksi file multimedia

## Pola perintah yang terbukti dipakai di VM ini
```bash
# Cek file (durasi, codec, ukuran)
ffprobe -v error -show_entries format=duration,size -show_entries stream=codec_type,codec_name,width,height -of default=noprint_wrappers=1 video.mp4

# Gambar diam -> video 1080p dengan zoom pelan (Ken Burns)
ffmpeg -y -loop 1 -i gambar.jpg -vf "scale=3840:2160,zoompan=z='min(zoom+0.00012,1.15)':d=3625:x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':s=1920x1080:fps=25" -t 145 -c:v libx264 -pix_fmt yuv420p -r 25 -an out.mp4

# Gabung video + audio (narasi/musik), potong mengikuti yang terpendek
ffmpeg -y -i video.mp4 -i narasi.mp3 -c:v copy -c:a aac -b:a 128k -shortest out.mp4

# Burn subtitle ke video (ASS lebih terkontrol daripada SRT)
ffmpeg -y -i video.mp4 -vf "ass=narasi.ass" -c:a copy out_sub.mp4

# Ekstrak frame untuk dicek mata sendiri
ffmpeg -y -ss 20 -i video.mp4 -frames:v 1 -vf scale=960:-1 frame.jpg

# Deteksi bagian senyap di audio (untuk timing subtitle manual)
ffmpeg -v info -i narasi.mp3 -af silencedetect=noise=-40dB:d=0.25 -f null -
```

## Pelajaran subtitle (dari video "Lentera Senja", 2026-12-02)
- **Jangan bikin SRT dari perkiraan panjang karakter** — timing meleset dari suara asli. Pakai faster-whisper (word timestamps) untuk timing yang benar (lihat skill `faster-whisper`).
- **SRT tanpa header PlayRes dirender libass dengan asumsi canvas 384p** sehingga font jadi ~2,8x lebih besar dan posisi meleset dari bawah. Solusi: tulis file `.ass` dengan header `PlayResX: 1920` / `PlayResY: 1080` / `ScaledBorderAndShadow: yes`, lalu burn dengan filter `ass=`.
- Selalu cek frame hasil render dengan mata sendiri (tengah + akhir video) sebelum menyebut subtitle "beres".

## Tooling notes (this VM)
- ffmpeg 8.1.2 terinstall; `ffprobe` tersedia. Python 3.12 + Node v24 tersedia untuk scripting di sekitarnya.
- Docker TIDAK jalan di VM ini — tidak relevan untuk ffmpeg (binary langsung).
- Sudah disebut singkat di skill `code-video-films` (poin 12) — skill ini adalah versi lengkapnya yang didedikasikan.

## Aturan Rey (berlaku untuk skill ini)
- Rey kerja dari HP saja (tanpa komputer) — semua build jalan di VM ini, bukan di HP Rey.
- Bahasa Indonesia. Akun X Rey suspended — skip semua langkah yang butuh X.
- Visa habis + PayPal diblokir — gratis dulu; FFmpeg gratis (LGPL), jangan bayar apa pun tanpa izin Rey.
- Jangan publish/upload/submit apa pun tanpa izin Rey.
- ChillSenja nol pelanggaran monetisasi — musik bebas royalti/original saja.
