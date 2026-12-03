# Portal Ujian PSAS 1 – Kecamatan Deket (2026/2027)

Website statis (HTML + CSS + JS), tanpa build, tanpa backend. Semua data ada di `config.js`.

## Pasang di GitHub Pages
1. Buat repository baru, unggah seluruh isi folder ini.
2. Taruh logo di `assets/logo.png` (cadangan bila logo Google Drive gagal dimuat).
3. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
4. Buka `https://<username>.github.io/<nama-repo>/`.

## Mengubah data (hanya di `config.js`)
- **Isi link ujian**: ubah `url: ""` menjadi `url: "https://..."` (wajib HTTPS). Jika kosong, tombol nonaktif bertuliskan "Link Ujian Belum Tersedia".
- **Ganti nama mapel**: ubah `name: "Pendidikan Agama"` menjadi misalnya `name: "Bahasa Indonesia"`.
- **Tambah mapel**: tambahkan objek di array `subjects`, mis. `{ id: "mtk", name: "Matematika", url: "https://...", enabled: true }`.
- **Hapus / sembunyikan mapel**: hapus objeknya, atau set `enabled: false`.
- **Tambah sekolah**: salin satu blok sekolah di array `schools`, ubah `id`, `name`, dan `subjects`.
- **Ganti nama sekolah**: ubah `name`.

## Logo
`logoUrl` memakai tautan Google Drive; bila gagal, otomatis memakai `localLogoUrl` (`assets/logo.png`). Unduh logo dari Drive dan simpan dengan nama tersebut untuk hasil paling andal.

## Catatan performa
Halaman hanya 4 file statis kecil, tanpa library dan tanpa request tambahan; cocok untuk ±300 siswa. Kapasitas server ujian tujuan harus diuji terpisah. Pengujian yang disarankan setelah deploy: Lighthouse dan k6 (300 VU) terhadap URL GitHub Pages.
