# Week 2 Day 6 — Database Factories, Seeders & Test Data

## 1. Overview

Week 2 Day 6 berfokus pada implementasi database factories, demo seeders, dan automated testing untuk memastikan data awal FamilyHub dapat dibuat secara konsisten.

- **Project:** FamilyHub
- **Development Stage:** Week 2 — Backend Foundation
- **Day:** 6
- **Source Repository:** [family-hub-app](https://github.com/novaskyy224-ux/family-hub-app)
- **Source Commit:** `a357cea` — `feat: add database factories and demo seeders`

## 2. Objectives

- Membuat database factories untuk kebutuhan pengujian dan data simulasi.
- Mengintegrasikan trait `HasFactory` pada model terkait.
- Mengimplementasikan `DatabaseSeeder` dengan data demo yang konsisten dan idempotent.
- Membuat automated test untuk memvalidasi hasil seeding.
- Memastikan seluruh pengujian berjalan menggunakan SQLite in-memory tanpa mengubah database MySQL development.

## 3. Database Factories

Berhasil dibuat tujuh factory baru:

| Factory | Purpose |
|---|---|
| FamilyFactory | Membuat data keluarga |
| FamilyMemberFactory | Membuat anggota keluarga |
| FamilyInvitationFactory | Membuat undangan keluarga |
| FinanceCategoryFactory | Membuat kategori keuangan |
| TransactionFactory | Membuat transaksi keuangan |
| BillFactory | Membuat tagihan |
| BillPaymentFactory | Membuat pembayaran tagihan |

`UserFactory` telah tersedia sebelumnya.

Trait `HasFactory` ditambahkan pada tujuh model yang berkaitan agar pembuatan data melalui factory dapat dilakukan secara langsung.

## 4. Database Seeder

`DatabaseSeeder.php` diperbarui untuk menghasilkan data demo FamilyHub.

Data yang dibuat:

| Entity | Quantity |
|---|---:|
| Users | 4 |
| Families | 1 |
| Family Members | 4 |
| Finance Categories | 2 |
| Transactions | 2 |
| Bills | 2 |
| Bill Payments | 1 |

### Demo Scenario

Seeder membuat satu keluarga bernama **Keluarga Demo**, dengan empat akun yang memiliki peran berbeda:

- Owner
- Admin
- Member 1
- Member 2

Data keuangan mencakup transaksi pemasukan dan pengeluaran. Data tagihan mencakup dua tagihan bulanan serta satu pembayaran parsial.

Seeder menggunakan pendekatan `firstOrCreate` untuk menjaga agar eksekusi berulang tidak menghasilkan duplikasi data.

**Development-only credentials:**

- Email: `owner@familyhub.test`
- Email: `admin@familyhub.test`
- Email: `member1@familyhub.test`
- Email: `member2@familyhub.test`
- Password demo: `password`

Kredensial tersebut hanya ditujukan untuk lingkungan development dan tidak boleh digunakan pada production.

## 5. Automated Testing

File pengujian baru:

`tests/Feature/DatabaseSeederTest.php`

Pengujian menggunakan:

- PHPUnit
- Laravel `RefreshDatabase`
- SQLite in-memory
- `DatabaseSeeder`

Test menjalankan seeder sebanyak dua kali untuk memvalidasi idempotency dan memeriksa jumlah data serta relasi penting yang dihasilkan.

### Test Results

| Test | Result |
|---|---|
| DatabaseSeederTest | Passed |
| Assertions | 15 |

Full test suite:

| Metric | Result |
|---|---:|
| Tests Passed | 3 |
| Assertions | 17 |
| Failed Tests | 0 |

## 6. Environment and Safety

Konfigurasi testing menggunakan SQLite in-memory melalui `phpunit.xml`:

- `DB_CONNECTION=sqlite`
- `DB_DATABASE=:memory:`
- `APP_ENV=testing`

Ekstensi PHP `pdo_sqlite` dan `sqlite3` telah diaktifkan.

Pengujian dilakukan tanpa menjalankan `db:seed` secara langsung pada database MySQL development.

Database MySQL development tidak di-reset maupun dihapus.

## 7. Validation

Pemeriksaan yang telah dilakukan:

- PHP syntax validation pada factory dan seeder.
- `git diff --check`.
- Focused test: `DatabaseSeederTest` — 1 passed, 15 assertions.
- Full test suite: 3 passed, 17 assertions.
- Git staging dan commit validation.
- Source repository berhasil di-push ke GitHub.

## 8. Limitations and Notes

- Pengujian seeder telah diverifikasi menggunakan SQLite in-memory, belum melalui eksekusi langsung pada MySQL development.
- Password demo hanya untuk development.
- Pembayaran parsial sudah dapat direpresentasikan melalui data `BillPayment`, tetapi perhitungan status pembayaran secara otomatis masih membutuhkan implementasi business logic berikutnya.
- Factory dan seeder merupakan fondasi untuk pengembangan automated testing serta simulasi data pada tahap selanjutnya.

## 9. Deliverables

- 7 database factories baru.
- Integrasi `HasFactory` pada 7 model.
- Pembaruan `DatabaseSeeder`.
- `DatabaseSeederTest`.
- Source commit: `a357cea`.

## 10. Conclusion

Week 2 Day 6 berhasil menyelesaikan fondasi database factories, demo seeders, dan automated testing FamilyHub.

Data simulasi dapat dibuat secara konsisten, dan pengujian idempotency berhasil membuktikan bahwa seeder dapat dijalankan berulang tanpa menggandakan data.

Pekerjaan ini menjadi dasar untuk melanjutkan pengembangan backend FamilyHub, termasuk implementasi business logic, authorization, dan pengujian fitur pada tahap berikutnya.