# Fadstore Showcase (Cloudflare Workers + D1)

Website katalog produk affiliate dengan halaman publik dan panel admin. Data produk disimpan di Cloudflare D1.

## Fitur
- Katalog publik responsif dengan pencarian.
- Panel admin terpisah dengan login.
- Tambah, edit, dan hapus produk.
- Tautan affiliate dan URL gambar produk.
- Penyimpanan permanen menggunakan D1.

## Persiapan
1. Pasang Node.js versi LTS.
2. Buka terminal di folder proyek.
3. Jalankan `npm install -g wrangler`.
4. Jalankan `wrangler login` dan izinkan akses melalui browser.

## Buat database D1
Jalankan:
```bash
wrangler d1 create fadstore-showcase-db
```
Salin `database_id` dari hasil perintah, lalu ganti nilai placeholder `GANTI_DENGAN_DATABASE_ID` di `wrangler.toml`.

Buat tabel:
```bash
wrangler d1 execute fadstore-showcase-db --file=./schema.sql
```

## Atur rahasia admin
Gunakan username dan password yang kuat. Jalankan satu per satu:
```bash
wrangler secret put ADMIN_USERNAME
wrangler secret put ADMIN_PASSWORD
wrangler secret put SESSION_SECRET
```
Untuk `SESSION_SECRET`, gunakan string acak panjang. Jangan masukkan password atau token ke dalam source code maupun GitHub.

## Deploy
```bash
wrangler deploy
```
Setelah berhasil, Worker akan memiliki alamat `*.workers.dev`. Uji katalog dan login admin di alamat tersebut terlebih dahulu.

## Domain khusus
Hubungkan `showcase.fadstore.my.id` melalui pengaturan Custom Domains Cloudflare setelah Worker berhasil diuji. Jangan ubah DNS sebelum siap melakukan langkah ini.

## Catatan
- Tambahkan gambar dengan URL gambar publik yang dapat diakses browser.
- Sebagian marketplace membatasi akses otomatis ke gambar; bila gambar tidak tampil, gunakan URL gambar publik lain.
- Proyek ini belum mengunggah file gambar ke penyimpanan; kolom gambar menggunakan URL.
- Kuota dan batas layanan mengikuti paket Cloudflare yang aktif.
