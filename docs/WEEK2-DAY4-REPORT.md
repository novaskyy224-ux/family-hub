
# Week 2 Day 4 — Finance & Bills Database Implementation

## 1. Overview

Week 2 Day 4 berfokus pada implementasi struktur database untuk modul Finance & Bills pada aplikasi FamilyHub.

Pekerjaan mencakup pembuatan tabel kategori keuangan, transaksi, tagihan, riwayat pembayaran, serta pengaturan privasi data keuangan pada setiap keluarga.

**Status:** Completed

## 2. Development Environment

| Komponen | Versi |
|---|---|
| PHP | 8.4.14 |
| Laravel | 13.44.1 |
| Composer | 2.11.3 |
| MySQL | 8.0.30 |
| Database | family_hub |

## 3. Database Migrations

Lima migration berhasil dibuat dan dijalankan:

| Migration | Fungsi |
|---|---|
| create_finance_categories_table | Menyimpan kategori pemasukan dan pengeluaran |
| create_transactions_table | Menyimpan transaksi keuangan keluarga |
| create_bills_table | Menyimpan tagihan keluarga |
| create_bill_payments_table | Menyimpan riwayat pembayaran tagihan |
| add_finance_visibility_to_families_table | Menambahkan pengaturan privasi keuangan |

### 3.1 Finance Categories

Menyimpan kategori transaksi berdasarkan keluarga.

- family_id sebagai foreign key ke families.
- name untuk nama kategori.
- type untuk jenis kategori (income/expense).
- Index gabungan family_id dan type.

### 3.2 Transactions

Menyimpan catatan transaksi keuangan.

- family_id sebagai identitas keluarga.
- category_id sebagai kategori transaksi.
- created_by sebagai pengguna pencatat.
- type untuk pemasukan atau pengeluaran.
- amount menggunakan DECIMAL(15,2).
- description bersifat nullable.
- transaction_date menyimpan tanggal transaksi.
- Index family_id dan transaction_date.
- Index family_id dan type.

### 3.3 Bills

Menyimpan informasi tagihan keluarga.

- family_id sebagai identitas keluarga.
- title untuk nama tagihan.
- amount menggunakan DECIMAL(15,2).
- due_date untuk tenggat pembayaran.
- recurrence bersifat nullable.
- status memiliki nilai default unpaid.
- assigned_to bersifat nullable.
- created_by mencatat pembuat tagihan.
- Index family_id dan due_date.
- Index family_id dan status.

### 3.4 Bill Payments

Menyimpan riwayat pembayaran tagihan.

- bill_id sebagai foreign key ke bills.
- amount menggunakan DECIMAL(15,2).
- paid_at untuk waktu pembayaran.
- paid_by sebagai pengguna yang melakukan pembayaran.
- notes bersifat nullable.
- Index gabungan bill_id dan paid_at.
- Penghapusan fisik tagihan yang memiliki riwayat pembayaran dibatasi menggunakan restrictOnDelete.

Struktur ini mendukung pencatatan pembayaran bertahap (partial payment).

### 3.5 Finance Visibility

Menambahkan kolom finance_visibility pada tabel families.

| Nilai | Keterangan |
|---|---|
| admin_only | Privasi keuangan secara default |
| all_members | Seluruh anggota keluarga dapat melihat transaksi keluarga |

Nilai default: admin_only.

Pengaturan ini menjadi dasar konfigurasi privasi transaksi. Penerapan otorisasi masih perlu diimplementasikan pada backend.

## 4. Business and Security Decisions

### Finance Privacy

- Default visibilitas keuangan adalah admin_only.
- Owner dan Admin direncanakan dapat melihat seluruh transaksi keluarga.
- Member secara default hanya dapat melihat transaksi miliknya.
- Semua anggota dapat mencatat transaksi.
- Member hanya dapat mengubah atau menghapus transaksi miliknya.
- Owner dapat mengubah pengaturan visibilitas menjadi all_members.

Keputusan ini merupakan pendekatan privacy by default. Kuesioner validasi sebelumnya menunjukkan kebutuhan pencatatan keuangan, tetapi belum mengukur preferensi siapa yang boleh melihat transaksi.

### Partial Bill Payments

- Satu tagihan dapat memiliki beberapa catatan pembayaran.
- Total pembayaran dihitung dari seluruh bill_payments terkait.
- Tagihan dianggap lunas ketika total pembayaran mencapai nominal tagihan.
- Status partially paid dapat ditampilkan berdasarkan perhitungan pembayaran.
- Status overdue ditentukan berdasarkan tenggat dan kondisi pelunasan.

Perhitungan dan validasi tersebut masih perlu diimplementasikan pada backend.

## 5. Validation Results

Perintah validasi yang dijalankan:

```bash
php artisan migrate:status
php artisan db:table finance_categories
php artisan db:table transactions
php artisan db:table bills
php artisan db:table bill_payments
php artisan db:table families
```

Hasil validasi:

- Seluruh 10 migration berstatus Ran.
- Kelima migration baru berhasil dieksekusi.
- Struktur kolom berhasil diverifikasi.
- Foreign key dan index berhasil diverifikasi.
- finance_visibility memiliki default admin_only.
- Tidak ditemukan masalah whitespace melalui git diff --cached --check.

## 6. Git Progress

Repository: family-hub-app

Branch: main

Commit:

```text
eeb0d77 feat: add finance and bills database migrations
```

Push ke GitHub berhasil.

Repository berada dalam kondisi clean setelah commit dan push.

## 7. Scope Completion

Pekerjaan yang telah selesai:

- Finance Categories database migration.
- Transactions database migration.
- Bills database migration.
- Bill Payments database migration.
- Finance Visibility database migration.
- Database structure verification.
- Git commit and push.

Pekerjaan yang belum termasuk dalam tahap ini:

- Finance and Bills Eloquent Models.
- Backend business logic.
- Finance authorization policies.
- Transaction CRUD.
- Bill payment calculation and validation.
- User interface untuk Finance & Bills.
- Automated tests.

## 8. Next Development Plan

Tahap berikutnya akan berfokus pada implementasi model dan relasi Eloquent, kemudian dilanjutkan dengan validasi business rules dan backend logic untuk modul Finance & Bills.
