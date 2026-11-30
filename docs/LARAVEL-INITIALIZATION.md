# Laravel Project Initialization

**Project:** FamilyHub  
**Version:** 1.0  
**Status:** Completed  
**Phase:** Week 2 — Day 2  
**Framework:** Laravel 13.44.1

## 1. Overview

Dokumen ini mencatat proses inisialisasi aplikasi FamilyHub menggunakan Laravel sebagai backend framework. Inisialisasi mencakup instalasi framework, pemeriksaan kebutuhan platform, konfigurasi awal, pengujian aplikasi lokal, dan integrasi GitHub.

## 2. Development Environment

| Component | Version |
|---|---|
| PHP | 8.4.14 |
| Composer | 2.11.3 |
| Laravel | 13.44.1 |
| MySQL | 8.0.30 |
| Git | 2.51.0 |
| Local Environment | Laragon |
| Operating System | Windows |

## 3. Project Structure

Aplikasi Laravel dibuat pada direktori:

`D:\laragon\www\family-hub-app`

Struktur utama:

```text
family-hub-app/
├── app/
├── bootstrap/
├── config/
├── database/
├── public/
├── resources/
├── routes/
├── storage/
├── tests/
├── vendor/
├── .env
├── .env.example
├── .gitignore
├── artisan
├── composer.json
├── composer.lock
├── package.json
└── vite.config.js
```

## 4. Installation Process

Project dibuat menggunakan Composer:

```powershell
composer create-project laravel/laravel:^13.0 family-hub-app
```

Hasil instalasi berhasil menghasilkan Laravel Framework 13.44.1.

## 5. Initial Configuration

Konfigurasi dasar aplikasi:

```env
APP_NAME=FamilyHub
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000
SESSION_DRIVER=file
```

Application key berhasil dibuat dan diregenerasi menggunakan:

```powershell
php artisan key:generate
```

File `.env` tidak dimasukkan ke Git repository.

## 6. Platform Requirements Verification

Pemeriksaan dilakukan menggunakan:

```powershell
composer check-platform-reqs
```

Hasil pemeriksaan menunjukkan seluruh platform requirements yang diperiksa berhasil dipenuhi, termasuk PHP 8.4.14 dan ekstensi PHP yang dibutuhkan.

## 7. Application Testing

Development server dijalankan menggunakan:

```powershell
php artisan serve
```

Aplikasi berhasil diakses melalui:

`http://127.0.0.1:8000`

Laravel Welcome Page berhasil ditampilkan di browser.

Pada proses awal ditemukan kendala SQLite driver karena konfigurasi session menggunakan database. Kendala diselesaikan dengan menggunakan:

```env
SESSION_DRIVER=file
```

Setelah konfigurasi dibersihkan dan server dijalankan ulang, halaman aplikasi dapat ditampilkan dengan normal.

## 8. GitHub Repository Setup

Source code disimpan pada repository terpisah:

`https://github.com/novaskyy224-ux/family-hub-app`

Initial commit:

```text
d1ccc7f
chore: initialize Laravel 13 application
```

Git remote:

```text
origin
https://github.com/novaskyy224-ux/family-hub-app.git
```

Source code berhasil di-push ke branch `main`.

File `.env` telah dipastikan diabaikan menggunakan `.gitignore`.

## 9. Development Decisions

- Dokumentasi produk dan source code dikelola dalam dua repository berbeda.
- Laravel digunakan sebagai fondasi backend FamilyHub.
- MySQL 8.0.30 ditetapkan sebagai target database aplikasi.
- Session menggunakan file pada tahap inisialisasi.
- Integrasi database MySQL belum dilakukan dan menjadi bagian Week 2 Day 3.
- Implementasi fitur aplikasi belum dimulai.

## 10. Completion Checklist

- [x] Laravel 13 berhasil diinstal.
- [x] Composer dependencies berhasil dipasang.
- [x] Platform requirements berhasil diperiksa.
- [x] Application key berhasil dibuat.
- [x] Konfigurasi session disesuaikan.
- [x] Laravel development server berhasil dijalankan.
- [x] Laravel Welcome Page berhasil ditampilkan.
- [x] Git repository aplikasi dibuat.
- [x] Source code berhasil di-commit dan di-push.
- [x] File `.env` diabaikan oleh Git.
- [x] Working tree bersih.

## 11. Conclusion

Week 2 Day 2 berhasil menyelesaikan inisialisasi aplikasi FamilyHub menggunakan Laravel 13.44.1.

Aplikasi telah dapat dijalankan pada lingkungan lokal dan source code awal telah tersimpan di GitHub.

Tahap selanjutnya adalah Week 2 Day 3, yaitu konfigurasi database MySQL, penyesuaian environment, dan persiapan migrasi database sesuai rancangan FamilyHub.