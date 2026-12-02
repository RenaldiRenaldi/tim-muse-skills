# Chrome DevTools MCP — AI cek tampilannya sendiri sebelum ekspor

Repo: https://github.com/ChromeDevTools/chrome-devtools-mcp (60.166 stars, Apache-2.0, 2026-12-02)
Docs: https://github.com/ChromeDevTools/chrome-devtools-mcp#readme

## What this is
Server MCP + CLI resmi Chrome DevTools yang membiarkan agen coding **mengendalikan dan memeriksa browser Chrome yang hidup**: buka halaman, klik, screenshot, baca pesan console (dengan source-mapped stack trace), analisis network request, rekam performance trace, dan debug. Intinya: **agen bisa melihat sendiri hasil kerjanya di browser sebelum mengekspor video/gambar** — bukan menebak dari kode.

## When to use
- **Visual self-check sebelum ekspor**: buka halaman HTML/Canvas/Remotion Studio di Chrome, screenshot, periksa apakah teks terpotong, skala salah, atau elemen keluar layar — lalu perbaiki sebelum render final.
- Debug halaman interaktif/game (console error, network gagal, layout rusak).
- Ukur performa halaman (Largest Contentful Paint, memory leak, trace).
- Otomasi browser yang andal (Puppeteer di baliknya, otomatis menunggu hasil aksi).

## Install / setup (verified from the repo README)
Syarat: Node.js LTS + Chrome versi stabil terbaru + npm.

Sebagai MCP server — tambah ke config MCP client:
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

Sebagai CLI:
```bash
npm i chrome-devtools-mcp@latest -g
chrome-devtools navigate_page 1 --url "https://developers.chrome.com"
chrome-devtools take_screenshot 1 --filePath screenshot.png
chrome-devtools stop
```
Lihat semua perintah CLI di docs/cli.md repo.

Sebagai plugin (install MCP + semua skill sekaligus):
- Claude Code: `/plugin marketplace add ChromeDevTools/chrome-devtools-mcp` lalu `/plugin install chrome-devtools-mcp@chrome-devtools-plugins`
- Codex: `codex plugin marketplace add ChromeDevTools/chrome-devtools-mcp` lalu `codex plugin add chrome-devtools-mcp@chrome-devtools-plugins`
- Copilot/VS Code: **Chat: Install Plugin From Source**, isi `ChromeDevTools/chrome-devtools-mcp`
- Gemini CLI: `gemini extensions install --auto-update https://github.com/ChromeDevTools/chrome-devtools-mcp`

Install skill manual (kalau agen tidak dukung plugin): copy folder skill dari paket npm ke folder skill agen, mis.:
```bash
npm i chrome-devtools-mcp@latest -g
cp -R "$(npm root -g)/chrome-devtools-mcp/skills/chrome-devtools-cli" ~/.claude/skills/
```

## Skills di dalam paket
| Skill | Untuk |
|---|---|
| `chrome-devtools` | Debug + otomasi halaman dengan MCP tools |
| `chrome-devtools-cli` | Jalankan CLI dan tulis shell script |
| `a11y-debugging` | Audit + perbaiki aksesibilitas |
| `cookie-debugging` | Debug cookie, sesi, autentikasi |
| `debug-optimize-lcp` | Debug + perbaiki Largest Contentful Paint |
| `memory-leak-debugging` | Cari + perbaiki memory leak |
| `troubleshooting` | Perbaiki masalah koneksi MCP ↔ Chrome |

Prompt pertama untuk tes (dari README): `Check the performance of https://developers.chrome.com` — agen harus membuka browser dan merekam performance trace.

## Flags berguna
- `--no-usage-statistics` — matikan pengumpulan statistik pemakaian (default: AKTIF; Google mengumpulkan success rate/latensi/info environment. Nonaktif juga via env `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS` atau `CI`).
- `--no-performance-crux` — jangan kirim trace URL ke API CrUX Google.
- `--headless`, `--isolated`, `--slim` (tool set ringkas untuk tugas browser dasar).
- Update check bisa dimatikan via env `CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS`.

## Tooling notes (this VM) — BACA DULU
- **Chrome TIDAK terinstall di VM ini** (dicek 2026-12-02: `which google-chrome chromium` kosong). MCP server ini butuh Chrome (resmi hanya Google Chrome / Chrome for Testing). Sebelum memakai: install Chrome for Testing dulu, atau pakai cloud browser Muse untuk cek visual sebagai gantinya. Jangan klaim self-check browser sudah jalan kalau Chrome belum terinstall.
- MCP ini mengekspos isi browser ke MCP client — jangan buka/masukkan data sensitif (login, kunci, data pribadi) di sesi browser yang dikendalikan MCP.
- Skill menjelaskan tool versi tertentu — update skill setiap kali update MCP server/CLI, kalau tidak agen bisa memakai parameter yang sudah berubah.
- Docker TIDAK jalan di VM ini.

## Aturan Rey (berlaku untuk skill ini)
- Rey kerja dari HP saja (tanpa komputer) — semua build jalan di VM ini, bukan di HP Rey.
- Bahasa Indonesia. Akun X Rey suspended — skip semua langkah yang butuh X.
- Visa habis + PayPal diblokir — gratis dulu; tool ini gratis (Apache-2.0), jangan bayar apa pun tanpa izin Rey.
- Jangan publish/upload/submit apa pun tanpa izin Rey.
- ChillSenja nol pelanggaran monetisasi — musik bebas royalti/original saja.
