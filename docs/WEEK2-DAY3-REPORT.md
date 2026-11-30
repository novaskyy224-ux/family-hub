# Week 2 Day 3 — Database Configuration & Foundation Migrations

**Project:** FamilyHub  
**Week:** 2  
**Day:** 3  
**Status:** Completed  
**Date:** 30 November 2026

---

## 1. Objective

Menghubungkan aplikasi FamilyHub berbasis Laravel dengan database MySQL, menyesuaikan struktur tabel pengguna, serta mengimplementasikan database Foundation sebagai dasar arsitektur multi-family.

## 2. Environment

| Component | Version / Configuration |
|---|---|
| PHP | 8.4.14 |
| Laravel | 13.44.1 |
| Composer | 2.11.3 |
| MySQL | 8.0.30 |
| Database | family_hub |
| Connection | mysql |
| Host | 127.0.0.1 |
| Port | 3306 |

## 3. Implementation

### 3.1 Database Configuration

- Mengonfigurasi koneksi Laravel menggunakan MySQL.
- Mengatur database `family_hub` pada environment lokal.
- Menjalankan `php artisan config:clear`.
- Memastikan Laravel berhasil terhubung ke MySQL.

### 3.2 Users Table Customization

Menyesuaikan migration bawaan Laravel berdasarkan kebutuhan FamilyHub:

- `name`: VARCHAR(100).
- `email`: VARCHAR(150), unique.
- `avatar`: VARCHAR(255), nullable.
- Mempertahankan `email_verified_at`, `password`, `remember_token`, dan timestamps.

Memperbarui model `User` agar atribut `avatar` dapat diisi melalui mass assignment.

### 3.3 Foundation Database Migrations

Mengimplementasikan tiga tabel baru:

**Families**
- Menyimpan identitas workspace keluarga.
- Memiliki kolom `name`, `description`, dan `created_by`.
- Foreign key `created_by` mengarah ke `users.id`.

**Family Members**
- Menghubungkan pengguna dengan keluarga.
- Menyimpan `family_id`, `user_id`, `role`, `status`, dan `joined_at`.
- Memiliki unique constraint gabungan `family_id` dan `user_id`.
- Foreign key menggunakan cascade delete.

**Family Invitations**
- Mengelola undangan bergabung ke workspace keluarga.
- Menyimpan email, token hash, status, masa berlaku, dan waktu penerimaan.
- Token undangan dirancang disimpan dalam bentuk hash.
- Memiliki index gabungan `family_id` dan `email`.

## 4. Validation

Validasi dilakukan menggunakan perintah Artisan:

```bash
php artisan migrate
php artisan migrate:status
php artisan db:table users
php artisan db:table families
php artisan db:table family_members
php artisan db:table family_invitations
php artisan db:show
```

Hasil validasi:

- Seluruh migration yang dijalankan berstatus `Ran`.
- Struktur kolom tabel sesuai dengan rancangan database.
- Primary key, foreign key, dan unique constraint berhasil terbentuk.
- Koneksi database menggunakan MySQL berhasil.
- Tidak ditemukan error pada proses migration.

## 5. Git & Version Control

Source code repository:

`https://github.com/novaskyy224-ux/family-hub-app`

Commit:

```text
4a0ad06 feat: implement family foundation database migrations
```

Commit berhasil di-push ke branch `main`.

Status akhir repository aplikasi: clean dan sinkron dengan `origin/main`.

## 6. Issues & Resolution

**Issue: Migration table not found**

Penyebab: database belum menjalankan migration pertama.

Penyelesaian: menjalankan `php artisan migrate` sehingga tabel migration dan tabel bawaan Laravel berhasil dibuat.

**Issue: Penyesuaian struktur users**

Penyelesaian: menyesuaikan migration `users` sebelum implementasi lebih lanjut karena database masih berada pada tahap awal pengembangan.

## 7. Deliverables

- Koneksi Laravel ke MySQL berhasil.
- Migration tabel `users` disesuaikan.
- Migration tabel `families` dibuat.
- Migration tabel `family_members` dibuat.
- Migration tabel `family_invitations` dibuat.
- Struktur Foundation berhasil divalidasi.
- Source code berhasil di-commit dan di-push ke GitHub.

## 8. Next Plan — Week 2 Day 4

Melanjutkan implementasi database modul Finance:

1. `finance_categories`
2. `transactions`
3. `bills`
4. `bill_payments`

Implementasi akan mengacu pada `docs/DATABASE-DESIGN.md`, termasuk relasi antartabel, batasan data, foreign key, dan isolasi data berdasarkan `family_id`.

---

**Conclusion**

Week 2 Day 3 berhasil diselesaikan. Laravel telah terhubung dengan MySQL dan seluruh tabel Foundation berhasil dibuat serta divalidasi. Repository aplikasi juga telah diperbarui melalui commit dan push ke GitHub.

Foundation database ini menjadi dasar untuk pengembangan modul-modul FamilyHub berikutnya.