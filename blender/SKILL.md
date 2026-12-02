# Blender — model, rig, dan render 3D realistis (pakai via bpy API)

Repo: https://github.com/blender/blender (22.929 stars, GPL v3, 2026-12-02)
Site: https://www.blender.org — Manual: https://docs.blender.org/manual/en/latest/

## What this is
Blender adalah suite kreasi 3D gratis dan open source yang mencakup SELURUH pipeline 3D: modeling, rigging, animasi, simulasi, rendering, compositing, motion tracking, dan video editing. Skill ini fokus ke **cara MEMAKAI Blender lewat agen** (Python API `bpy`), bukan ke cara meng-compile source-nya.

## When to use
- Butuh adegan 3D beneran untuk video (ChillSenja, kebutuhan video 3D NexFlow) saat Three.js (3D di browser) sudah tidak cukup: pencahayaan realistis, material, simulasi, render Cycles/Eevee.
- Bangun scene, atur kamera/lampu, animasikan objek, render frame — semuanya dari script, tanpa klik manual.
- Jangan pakai skill ini untuk hal yang cukup dikerjakan Three.js/canvas — Blender lebih berat dan lebih lambat.

## Install — JANGAN clone repo source-nya
Repo `blender/blender` adalah source code raksasa untuk developer Blender. **Untuk memakai Blender, download build rilisnya, jangan clone repo ini.**
- Download: https://www.blender.org/download/ (pilih Linux tarball) lalu ekstrak dan jalankan `./blender`.
- Cek install: `blender --version`
- **Blender BELUM terinstall di VM ini** (dicek 2026-12-02: `which blender` kosong). Install dulu sebelum memakai skill ini untuk build apa pun.

## Use via bpy (headless, tanpa GUI)
Jalankan script Python langsung di Blender tanpa membuka jendela:
```bash
blender --background --python script_scene.py
```
Pola dasar di dalam `script_scene.py`:
```python
import bpy

# Bersihkan scene default
bpy.ops.wm.read_factory_settings(use_empty=True)

# Tambah objek, mis. kubus + lampu + kamera
bpy.ops.mesh.primitive_cube_add(location=(0, 0, 1))
bpy.ops.object.light_add(type='SUN', location=(5, -5, 10))
bpy.ops.object.camera_add(location=(7, -7, 5))
bpy.context.scene.camera = bpy.context.object

# Atur output render
scene = bpy.context.scene
scene.render.engine = 'BLENDER_EEVEE'  # atau 'CYCLES' (lebih realistis, lebih lambat)
scene.render.filepath = '/tmp/render/frame_'
scene.render.resolution_x = 1920
scene.render.resolution_y = 1080

# Render satu frame (atau animasi: scene.frame_start / frame_end lalu bpy.ops.render.render(animation=True))
bpy.ops.render.render(write_still=True)
```
Alur video: render frame demi frame (PNG) → gabungkan jadi MP4 dengan ffmpeg (lihat skill `ffmpeg`).

## Tips agen
- Selalu render SATU frame test dulu dan lihat hasilnya dengan mata sendiri sebelum render animasi penuh — scene 3D gampang salah skala/posisi/lampu.
- Eevee = cepat, cukup untuk kebanyakan video; Cycles = realistis tapi jauh lebih lambat (di VM tanpa GPU, hindari Cycles untuk animasi panjang).
- Dokumen resmi yang dipakai agen: manual di https://docs.blender.org/manual/en/latest/ dan API `bpy` di https://docs.blender.org/api/current/.

## Tooling notes (this VM)
- Blender belum terinstall (lihat di atas). Tanpa GPU — render CPU saja.
- Docker TIDAK jalan di VM ini — jangan sarankan install via Docker.
- Sudah disebut singkat di skill `code-video-films` (poin 12) — skill ini adalah versi lengkapnya yang didedikasikan.

## Aturan Rey (berlaku untuk skill ini)
- Rey kerja dari HP saja (tanpa komputer) — semua build jalan di VM ini, bukan di HP Rey.
- Bahasa Indonesia. Akun X Rey suspended — skip semua langkah yang butuh X.
- Visa habis + PayPal diblokir — gratis dulu; Blender gratis (GPL), jangan bayar add-on/lisensi apa pun tanpa izin Rey.
- Jangan publish/upload/submit apa pun tanpa izin Rey.
- ChillSenja nol pelanggaran monetisasi — musik bebas royalti/original saja.
