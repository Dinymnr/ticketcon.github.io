# d,concertic.

Website statis untuk toko penjualan tiket konser.

## Fitur
- Slider produk terlaris (maks 5)
- Tambahkan ke keranjang & checkout (demo)
- Pencarian & sorting
- Testimoni + form tambah testimoni (localStorage)
- Form kritik & saran (localStorage)
- Alamat & sosial media
- Desain modern, animasi halus, warna: biru tua, biru muda, pink
- Gambar contoh berupa SVG agar ringan & bebas hak cipta

## Struktur Folder
```
dconcertic-site/
├── index.html
└── assets/
    ├── css/
    │   └── style.css
    ├── js/
    │   └── app.js
    └── img/
        ├── hero-poster.svg
        ├── taylor-swift.svg
        ├── nct-dream.svg
        ├── bts.svg
        ├── blackpink.svg
        ├── bruno-mars.svg
        ├── generic1.svg
        ├── generic2.svg
        └── generic3.svg
```

## Deploy ke GitHub Pages
1. Buat repository baru, misal `dconcertic-site`.
2. Upload semua isi folder ini (pastikan `index.html` di root).
3. Di GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
4. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
5. Tunggu hingga GitHub Pages aktif, situsmu akan tersedia di URL yang diberikan.

> Catatan: Tombol Checkout adalah demo (alert). Tambahkan gateway pembayaran sesuai kebutuhan (Midtrans, Xendit, dsb) bila diperlukan.
