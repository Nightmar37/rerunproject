# Ortuseight RE:RUN ONE — GitHub Pages

Website ini dibuat sebagai HTML statis dari desain Figma Make. Tidak memerlukan React, Node.js, npm, atau proses build.

## Preview di komputer

1. Ekstrak folder `RE-RUN-ONE`.
2. Buka `index.html` di browser.
3. Pastikan folder `assets` tetap berada di samping `index.html`.

## Publish melalui GitHub Pages

1. Buat repository baru di GitHub.
2. Upload **isi folder** ini (`index.html`, folder `assets`, dan file lainnya) ke root repository.
3. Buka **Settings → Pages**.
4. Pada bagian **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses deployment GitHub Pages selesai. Alamat website akan terlihat di bagian Pages.

> Penting: `index.html` harus berada langsung di root repository. Jangan hanya mengunggah file ZIP-nya.

## Struktur folder

```text
RE-RUN-ONE/
├── index.html
├── README.md
├── .nojekyll
└── assets/
    ├── hero-shoe.png
    ├── shoe-components.png
    ├── check.svg
    └── repair-qr.svg
```

Seluruh gambar dan ikon utama tersimpan secara lokal di folder `assets`, dengan path relatif agar tetap berjalan pada URL GitHub Pages yang menggunakan nama repository.

Catatan: teks harga, persentase material, estimasi biaya, lokasi pilot, serta komitmen dalam halaman mengikuti konten konsep yang terdapat di file proyek. Verifikasi angka dan mitra sebelum digunakan sebagai informasi komersial.
