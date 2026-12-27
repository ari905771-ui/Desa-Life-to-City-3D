# Desa Life to City-3D

A browser-based 3D exploration game prototype built with Babylon.js and Vite.

## Features
- Third-person style follow camera
- Walk, run, and jump controls
- A connected world prototype: rice fields, village, bus terminal, highway, and city skyline
- Keyboard and mobile-friendly on-screen controls
- Procedurally generated scenery; no external model files required

## Run locally
```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Controls
- WASD / arrow keys: move
- Shift: run
- Space: jump
- Drag the screen: rotate camera (mouse/touch)

This is an initial playable prototype. Character animation, vehicle traffic, missions, detailed collisions, and imported GLB assets are planned for later updates.


## Import karakter dan map GLB

Halaman utama sekarang memakai Three.js dan otomatis mencoba memuat dua file dari root repository:

- `carter.glb` — model karakter.
- `map.glb` — model map.

Unggah kedua file tersebut ke folder utama repository (sejajar dengan `index.html`). Nama file harus persis seperti di atas. Jika file belum tersedia, game memakai model cadangan dan tetap bisa dibuka. Tombol upload di menu juga bisa dipakai untuk memilih file GLB dari perangkat.

Jalankan dengan:

```bash
npm install
npm run dev
```

Catatan: file model GLB tidak disertakan oleh perubahan kode ini; unggah file modelnya secara terpisah.
