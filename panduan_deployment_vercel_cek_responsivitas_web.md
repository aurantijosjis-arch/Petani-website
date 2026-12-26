# Panduan Deployment Vercel & Cek Responsivitas Web
**Proyek:** Petani Muda Sleman — Portal Berita & Inovasi

Dokumen ini berisi langkah praktis untuk mengekspor proyek dari Stitch, mengunggahnya ke **Vercel** hingga online, serta ringkasan hasil pengecekan responsivitas di **HP** dan **Laptop**.

---

## 1. Ekspor Proyek dari Stitch

1. Klik tombol **Export** (`Cmd/Ctrl + Shift + E`) di toolbar atas Stitch.
2. Pilih format **ZIP**.
3. Ekstrak file ZIP ke satu folder di komputer Anda (misalnya `petani-muda-sleman/`).

Pastikan folder hasil ekstrak berisi aset utama berikut:
- `screens/lumbung-muda-beranda/LumbungMudaBeranda.html` (Halaman Beranda)
- `screens/detail-berita-petani/DetailBeritaPetani.html` (Halaman Detail Liputan)
- `images/` (Seluruh foto dokumentasi asli & tekstur latar)
- `tailwind.config.js` (Konfigurasi warna & tipografi)

---

## 2. Atur Halaman Utama di Root Domain (`/`)

Karena halaman beranda berada di dalam folder `screens/lumbung-muda-beranda/`, buat satu file `vercel.json` di folder paling luar (sejajar dengan `tailwind.config.js`) agar saat pengunjung membuka alamat website Anda, halaman beranda langsung tampil:

```json
{
  "rewrites": [
    {
      "source": "/",
      "destination": "/screens/lumbung-muda-beranda/LumbungMudaBeranda.html"
    }
  ]
}
```

> **Catatan:** Path relatif ke `images/` dan `tailwind.config.js` di dalam file HTML sudah menggunakan `../../`, sehingga tetap terbaca normal ketika diakses lewat rewrite tersebut.

---

## 3. Cara Upload ke Vercel

### Opsi A — Via GitHub (Disarankan untuk Update Otomatis)
1. Buat repository baru di **GitHub** (misalnya `petani-muda-sleman`).
2. Unggah seluruh isi folder hasil ekstrak (termasuk `vercel.json`) ke repository tersebut.
3. Buka **vercel.com**, login, lalu klik **Add New → Project**.
4. Pilih repository `petani-muda-sleman`.
5. Biarkan **Framework Preset** di *Other* dan **Output Directory** kosong/default, lalu klik **Deploy**.
6. Tunggu beberapa detik hingga tautan publik `https://...vercel.app` aktif.

### Opsi B — Langsung dari Komputer (Vercel CLI)
1. Pastikan **Node.js** terpasang di komputer Anda.
2. Buka terminal di dalam folder proyek, lalu pasang Vercel CLI (sekali saja):
   ```bash
   npm i -g vercel
   ```
3. Jalankan perintah deploy di folder proyek:
   ```bash
   vercel --prod
   ```
4. Ikuti petunjuk login dan konfirmasi nama proyek hingga link online selesai dibuat.

---

## 4. Ringkasan Cek Responsivitas & Keamanan Web

Seluruh layar portal telah diuji pada viewport **HP (390px)** dan **Laptop (1280px)** dengan hasil **CLEAN (0 error tata letak maupun kontras)**:

- **Navigasi & Header:** Sticky header rapi di laptop, otomatis berubah menjadi tombol menu hamburger di HP tanpa menumpuk.
- **Tipografi & Kontras:** Skala judul (`Playfair`) dan teks isi (`Poppins`) terbaca jelas di latar terang maupun blok emerald gelap (`>= 4.5:1`).
- **Foto Dokumentasi Asli:** Seluruh foto kegiatan Petani Milenial Sleman, Faperta UGM, DP3 Sleman, dan Kopi Merapi menggunakan `object-cover` dan `object-top` pada foto tokoh/kelompok agar wajah tidak terpotong di HP maupun laptop.
- **Komponen Interaktif:** Filter kecamatan, tab teknologi, peta sebaran 8 titik (termasuk Tridadi), modal baca artikel, dan switcher profil penggerak berfungsi normal di layar sentuh maupun desktop.
- **Keamanan Tautan & Aset:** Seluruh tautan eksternal (`petanimilenialsleman.ukm.id` dan Instagram `@petanimilenialsleman`) menggunakan `HTTPS` dengan `rel="noopener noreferrer"`, serta tidak ada skrip atau link tidak aman.
