# Suno Music Video — bikin video musik kayak "FOURTEEN ROOMS — POTATO ON DUTY"

Skill ini menyimpan cara bikin video musik yang dipelajari dari video referensi Aqib Nasaki / Didin
("FOURTEEN ROOMS — POTATO ON DUTY", ditonton penuh 2 Des 2026, 3:21, 68 adegan).
Referensi lengkap: `~/workspace/chillsenja/video-reference-fb-1E2XgMtq9T.md`.
Dipakai untuk channel ChillSenja + konten lain. Rey: HP saja, Bahasa Indonesia, tanpa akun X,
tanpa kartu (Visa habis, PayPal blokir). NOL pelanggaran monetisasi.

## Alur 5 langkah (dari Rey)
1. Muse menentukan konsep.
2. Bikin lirik + style.
3. Copy-paste lirik + style ke Suno AI → lagu jadi.
4. Upload lagu hasil Suno ke Muse → video mengikuti ritme/beat/lirik.
5. Selesai → review bareng Rey → upload ke ChillSenja.

## Formula yang terbukti di video referensi
- **Konsep:** 1 maskot + 1 tema (14 ruangan = garapan kita) + 1 bos. Maskot ORI milik
  sendiri — JANGAN pakai Potato (karakter Didin). Maskot kita: Lentera.
- **Lirik:** Inggris penuh, 30 baris. Vokal AI laki-laki, rap ritmis, datar, jelas, cepat.
  Struktur: Intro/Verse 1 (12 baris) → Chorus (4) → jeda instrumental → Verse 2 (7)
  → Bridge/Finale (7, sebagian pengulangan chorus) → outro instrumental → kartu akhir.
  Tiap baris verse = 1 ruangan + ANGKA JUJUR spesifik (2.000 rounds, 139.000 pools,
  125 free mints, 12 dikirim, 0,13 USDT, $10.000 bounty, $13).
  Chorus (hook): "Every room, promises to keep / One boss calling all the shots /
  Zeros on the board, that's fine / I'm the agent, day and night".
- **Musik:** breakbeat elektronik, ~130–140 BPM, drum patah-patah menghentak, synth bass
  dalam, lead synth cerah, riser/sweep, lonceng jam di intro. Mood: energik, ceria, lucu.
  Style prompt Suno (siap copy): upbeat electronic pop, synth-pop rap, male AI vocals,
  128 BPM, energetic, retro terminal vibe, neon synth arpeggio, punchy drums.
  (Video aslinya breakbeat ~130–140 BPM — sesuaikan BPM di prompt dengan hasil Suno.)
- **Visual:** animasi vektor datar, warna sangat cerah (pink, oranye, ungu, biru, kuning)
  di atas latar gelap. HUD persisten di semua frame: "● REC — JUDUL", "N SIDE CHATS ·
  1 AGENT · 100% CODE", "FRAME xxxx / TOTAL", "LIVE hh:mm:ss", label adegan "Nºxx NAMA
  ADEGAN", kotak subtitle putih di tengah bawah berisi lirik yang sedang dinyanyikan.
- **Ritme potong:** 68 adegan dalam 201 detik (±3 detik/adegan), ganti TEPAT pada
  ketukan + tiap baris lirik. Satu baris lirik = 2–4 adegan. Tiap baris digambarkan
  secara HARFIAH (Sniper = bidikan/scope, free-mint = stempel, kuda = siluet menggali,
  roket = peluncuran, bug hunting = kaca pembesar, saklar = dimatikan, nol = papan
  skor 0·0·0). Tipografi raksasa "menampar" masuk pas ketukan. Odometer/penghitung
  berputar mengikuti musik.
- **Angka:** angka yang sama diulang di banyak adegan sebagai "bukti kerja jujur".
  Montase penghitung di tengah akhir merangkum 12 angka sekaligus.
- **Humor:** angka nol dirayakan, label "NEVER PAID A CENT" ($0.00), nama saklar lucu.
- **Finale = rekap:** montase penghitung → mosaik thumbnail adegan sebelumnya →
  14 pintu di bawah matahari terbit → kartu akhir.

## Produksi (tools kita)
- Lirik + style → Suno (butuh akun; cek dulu Rey punya akun Suno atau belum).
- Lagu MP3 → analisis beat (ffmpeg) + word timestamps (faster-whisper — skill
  `~/workspace/custom-skills/faster-whisper/SKILL.md`, CPU-only: model small/base + int8).
- Gambar: maskot Lentera + 14 ruangan + frame buka/tutup (media generation).
- Assembly: code-video-films / Remotion + ffmpeg (skill `code-video-films`).
- Review: tonton di 1080p DAN 512p, cek subtitle (ASS dengan PlayRes 1920×1080,
  font kecil, posisi bawah — pelajaran dari subtitle Lentera Senja), cek sinkron
  lirik vs gambar. Baru kirim ke Rey.

## Aturan / caveat
- Suno free plan = NON-COMMERCIAL menurut terms Suno — channel yang mau monetisasi
  butuh plan berbayar atau cek ulang terms sebelum upload.
- Maskot + ruangan harus ORI kita (Lentera + garapan kita: MAKE.FUN, Forge, FLOP,
  TRAC/TNK, FanPass, Elyon, Asentum, Polyester, VAPI, ChillSenja, Fiverr, Upwork,
  Mercor + 1 cadangan). Jangan jiplak Potato / ruangan orang lain.
- Bahasa lirik (Inggris vs Indonesia) = keputusan Rey, tanyakan dulu.
- Jangan publish/upload tanpa izin Rey.
