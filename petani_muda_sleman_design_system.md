---
name: "Petani Muda Sleman"
description: "Sistem desain editorial agritech untuk portal berita dan showcase inovasi petani muda Sleman 2026."
---

## Overview

**Petani Muda Sleman** adalah sistem desain editorial-modern untuk portal berita, direktori komoditas, dan showcase teknologi pertanian presisi petani muda Sleman di tahun 2026. Estetikanya memadukan otoritas majalah jurnalisme agraria kontemporer dengan kejelasan antarmuka teknologi sensor dan otomasi lahan.

Kepribadian merek terasa **bumi namun visioner, hangat, jujur, dan berenergi**. Target utamanya adalah generasi muda, sesama petani milenial/Gen-Z di Sleman, serta komunitas agritech yang membutuhkan informasi cepat, visual fotogenik, dan data lapangan yang kredibel.

## Colors

Palet warna terinspirasi langsung dari lanskap pertanian lereng Merapi hingga dataran Sleman: hijau hutan lebat (**Deep Forest**) sebagai jangkar otoritas dan kesuburan, permukaan **Warm Alabaster** yang bersih dan organik, serta aksen **Terracotta Harvest** untuk menyorot berita utama, panen unggulan, dan status inovasi.

- **Primary:** Hijau hutan dalam untuk elemen aksi utama, navigasi aktif, dan penanda otoritas editorial.
- **Secondary:** Hijau sage yang tenang untuk kontainer informasi, chip kategori, dan elemen pendukung.
- **Tertiary / Accent:** Terakota hangat untuk sorotan berita breaking, indikator teknologi aktif, dan metrik panen.

```yaml
colors:
  terracotta-harvest: "#C05630"
  sprout-bright: "#57806B"
  harvest-amber: "#D99B26"
  light:
    primary: "#012D1D"
    on-primary: "#FFFFFF"
    primary-container: "#1B4332"
    on-primary-container: "#86AF99"
    secondary: "#526259"
    on-secondary: "#FFFFFF"
    secondary-container: "#D5E7DB"
    on-secondary-container: "#58685F"
    tertiary: "#4B1300"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#702000"
    on-tertiary-container: "#FF8358"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F9FAF6"
    on-background: "#1A1C1A"
    surface: "#F9FAF6"
    surface-dim: "#DADAD7"
    surface-bright: "#F9FAF6"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F3F4F1"
    surface-container: "#EEEEEB"
    surface-container-high: "#E8E8E5"
    surface-container-highest: "#E2E3E0"
    on-surface: "#1A1C1A"
    surface-variant: "#DDE4DE"
    on-surface-variant: "#414844"
    outline: "#717973"
    outline-variant: "#C1C8C2"
    inverse-surface: "#2F312F"
    inverse-on-surface: "#F0F1EE"
    inverse-primary: "#A5D0B9"
  dark:
    primary: "#A5D0B9"
    on-primary: "#0E3727"
    primary-container: "#1B4332"
    on-primary-container: "#86AF99"
    secondary: "#B9CBBF"
    on-secondary: "#25342C"
    secondary-container: "#3D4D44"
    on-secondary-container: "#ABBCB1"
    tertiary: "#FFB59C"
    on-tertiary: "#5C1900"
    tertiary-container: "#702000"
    on-tertiary-container: "#FF8358"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#121412"
    on-background: "#E2E3E0"
    surface: "#121412"
    surface-dim: "#121412"
    surface-bright: "#383A38"
    surface-container-lowest: "#0C0F0D"
    surface-container-low: "#1A1C1A"
    surface-container: "#1E201E"
    surface-container-high: "#282A29"
    surface-container-highest: "#333533"
    on-surface: "#E2E3E0"
    surface-variant: "#414844"
    on-surface-variant: "#C1C8C2"
    outline: "#8B938D"
    outline-variant: "#414844"
    inverse-surface: "#E2E3E0"
    inverse-on-surface: "#2F312F"
    inverse-primary: "#3F6653"
```

## Typography

Sistem tipografi memadukan **Playfair** untuk judul editorial yang elegan dan berkelas, **Poppins** untuk keterbacaan tinggi yang modern dan nyaman di mata pada badan berita serta navigasi, dan **Red Hat Mono** untuk data telemetri sensor, koordinat kecamatan Sleman, dan spesifikasi teknis tanaman.

```yaml
typography:
  display-lg:
    fontFamily: "Playfair"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 62px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Playfair"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  display-md:
    fontFamily: "Playfair"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 46px
    letterSpacing: -0.5px
  display-md-mobile:
    fontFamily: "Playfair"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Playfair"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Playfair"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Playfair"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Poppins"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Poppins"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Poppins"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Poppins"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Poppins"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.4px
```

## Layout & Spacing

Menggunakan grid editorial 12 kolom dengan lebar maksimal `1280px` pada desktop dan margin halaman `24px`–`32px`. Ritme spasi dibangun di atas kelipatan `4px` dan `8px` agar jarak antar kartu berita, bento showcase, dan blok teks tetap seimbang serta lapang.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 32px
```

## Elevation & Depth

Menggunakan strategi **Crisp Editorial & Tonal Layering**: nol bayangan berat (`zero shadows`), kedalaman dibangun melalui kontras permukaan (`surface` → `surface-container-low` → `surface-container-lowest`) dan garis pemisah tipis `1px` (`outline-variant`) yang tegas seperti tata letak majalah cetak modern. Navigasi atas menggunakan latar semi-transparan dengan pemisah garis tipis.

## Shapes

Bahasa bentuk yang bersih dan terstruktur: sudut membulat `8px` untuk kartu berita dan wadah konten, `6px` untuk tombol aksi dan input, serta `9999px` (pill) khusus untuk filter kecamatan/komoditas dan badge status langsung.

```yaml
rounded:
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Gerakan dirancang untuk terasa hidup, organik, dan presisi—seperti pertumbuhan tanaman yang dipantau sensor. Animasi hanya memanipulasi `transform` dan `opacity` agar mulus di 60fps:
- **Hover kartu berita:** Gambar melakukan zoom halus (`scale(1.03)`) dan panah baca bergeser `4px`.
- **Pita ticker & marquee:** Aliran data cuaca mikro Sleman dan daftar komoditas bergerak kontinu secara halus, berhenti saat di-hover.
- **Reveal saat scroll:** Bagian dan kartu masuk perlahan dari bawah (`translateY(16px)` ke `0`, `opacity: 0` ke `1`) dengan kurva deselerasi alami.

```yaml
motion:
  state-change:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-enter:
    duration: 420ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
  media-zoom:
    duration: 500ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
```

## Voice & Content Strategy

- **Nada suara:** Informatif, antusias, membumi, dan bebas jargon korporat kosong. Menulis layaknya jurnalis lapangan yang paham teknis budidaya sekaligus dekat dengan anak muda Sleman.
- **Kapitalisasi:** Sentence case untuk judul berita, tombol, dan label filter.
- **Terminologi:** Gunakan istilah agritech Indonesia yang akrab di lapangan (*Smart Greenhouse*, *Drone Penyemprot*, *Sensor NPK*, *Hidroponik NFT*, *Lereng Merapi*).
- **Label aksi:** Kata kerja yang jelas seperti *Baca Liputan*, *Lihat Profil Petani*, *Eksplor Komoditas*, *Filter Kecamatan*.
- **Format angka & tanggal:** Gunakan format tanggal Indonesia (`25 Des 2026`), angka dengan pemisah titik untuk ribuan (`1.450 kg`), dan metrik konsisten (`°C`, `%`, `ha`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
