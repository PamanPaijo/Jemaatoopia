# Jemaatoopia

Permainan pixel-art manajemen gereja dan pemuridan, berjalan langsung di browser.
Satu halaman HTML, tanpa build dan tanpa paket tambahan.

## Isi folder
- `index.html` : seluruh permainan
- `lanskap.jpg`, `potret.jpg` : gambar yang dipanggil `index.html` (jangan ganti nama atau pindah folder)
- `vercel.json` : pengaturan cache untuk Vercel (boleh dihapus)
- `.gitignore` : berkas yang tidak ikut diunggah ke GitHub

## Pasang di Vercel
1. Unggah seluruh isi folder ini ke akar repositori GitHub (index.html harus berada di akar, bukan di dalam subfolder).
2. Di Vercel: Add New, Project, impor repositori.
3. Framework Preset: **Other**. Build Command dan Output Directory dikosongkan. Deploy.

## Menjalankan di komputer sendiri
Buka folder ini di terminal, lalu jalankan `python3 -m http.server 8000` dan buka `http://localhost:8000`.

## Catatan
Kemajuan permainan disimpan di browser pemain (localStorage). Beda perangkat, beda browser, atau beda alamat berarti simpanan terpisah.
