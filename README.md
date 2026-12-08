# Portal Unduh & Distribusi Resmi RamSawit

Repositori mandiri website portal unduhan dan dokumentasi publik aplikasi **RamSawit** — sistem kasir dan manajemen operasional ram timbangan kelapa sawit (TBS) berbasis Android (.apk) dan Windows (.exe).

## 🚀 Fitur Portal

- **Landing Page Interaktif**: Desain enterprise bertaraf IBM Carbon Design System dengan palet IBM Blue (`#0F62FE`).
- **Panduan Lengkap & Setup BYOD**: Dokumentasi instalasi Android & Windows, setup Supabase, script SQL master (`v2.6.0`) siap copy-paste, panduan operasional 7 modul, serta layanan setup via WhatsApp.
- **Kalkulator Margin TBS**: Simulasi margin pembelian petani dan penjualan pabrik 2 fase dengan estimasi potongan dan susut timbangan.
- **Bilingual & Dark Mode**: Mendukung Bahasa Indonesia dan Bahasa Inggris, serta toggle mode gelap otomatis.
- **Pusat Rilis Mandiri**: Distribusi paket rilis resmi APK Android dan Windows 64-bit portabel.
- **Endpoint Auto-Update API (`version.json`)**: Endpoint standar yang dikonsumsi langsung oleh aplikasi klien Android & Windows untuk verifikasi pembaruan otomatis (in-app updates).

---

## 📁 Struktur Berkas

```
.
├── index.html          # Beranda utama, hero, kalkulator TBS, pratinjau demo, FAQ
├── fitur.html          # Dokumentasi 8 modul utama RamSawit
├── panduan.html        # Panduan lengkap instalasi, setup Supabase, SQL master & operasional
├── changelog.html      # Riwayat versi rilis commit asli
├── privasi.html        # Kebijakan privasi
├── syarat.html         # Syarat & ketentuan layanan
├── styles.css          # Styling IBM Carbon & responsif (light/dark mode)
├── app.js              # Interaksi (i18n, kalkulator, pencarian, copy SQL, carousel)
├── version.json        # Kontrak metadata versi untuk auto-update klien
├── vercel.json         # Konfigurasi deployment, header & redirect 301 Vercel
├── netlify.toml        # Konfigurasi deployment, header & redirect 301 Netlify
├── images/             # Logo resmi RamSawit
├── screenshots/        # Tangkapan layar aplikasi riil
└── downloads/          # Paket binary rilis resmi & skema database:
    ├── RamSawit_V.2.5.10_arm64.apk
    ├── RamSawit_V.2.5.10_Windows.zip
    ├── RamSawit_V.2.5.4.apk
    └── master_tenant_schema.sql
```

---

## 🌐 Panduan Deployment

Website portal ini bersifat **statis murni (jamstack)** tanpa server backend yang rumit, sehingga dapat di-deploy dalam hitungan detik.

### Opsi A: Deployment via Vercel (Disarankan)

1. Buat repositori baru di GitHub Anda, misalnya bernama `ramsawit-portal`.
2. Push seluruh isi folder ini ke repositori tersebut:
   ```bash
   git init
   git add .
   git commit -m "2.5.10 feat: portal ramsawit dengan panduan lengkap & skema sql v2.6.0"
   git branch -M main
   git remote add origin https://github.com/<username>/ramsawit-portal.git
   git push -u origin main
   ```
3. Buka [Vercel Dashboard](https://vercel.com/new).
4. Klik **Import Project** dan pilih repositori `ramsawit-portal`.
5. Biarkan pengaturan default (Framework Preset: *Other*, Root Directory: `./`).
6. Klik **Deploy**. Website portal langsung aktif dengan domain `https://ramsawit-portal.vercel.app` (lengkap dengan SSL otomatis).

### Opsi B: Deployment via Netlify

1. Buka [Netlify Dashboard](https://app.netlify.com).
2. Pilih **Add new site** -> **Import an existing project** dari GitHub.
3. Pilih repositori `ramsawit-portal`.
4. Klik **Deploy site**.

---

## 🔄 Pembaruan Versi Baru (Auto-Update Workflow)

Ketika rilis versi baru dirilis (misal `v2.6.0`):
1. Masukkan file APK dan ZIP baru ke folder `downloads/` (serta perbarui `downloads/master_tenant_schema.sql` dan blok SQL di `panduan.html` bila ada pembaruan skema database).
2. Perbarui nomor versi dan catatan rilis pada `version.json`:
   ```json
   {
     "latest_version": "2.6.0",
     "version_code": 2600,
     "release_date": "YYYY-MM-DD",
     "changelog": ["..."]
   }
   ```
3. Update nomor versi di `index.html`, `panduan.html`, dan `changelog.html`.
4. Commit dan push ke GitHub — Vercel/Netlify akan otomatis melakukan redeployment dalam hitungan detik, dan seluruh aplikasi klien kasir akan otomatis mendeteksi rilis baru tersebut.
