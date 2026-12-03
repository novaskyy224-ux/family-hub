# Week 3 Day 3 — Family Membership Management & Invitation Workflow

## 1. Overview

**Project:** FamilyHub  
**Week:** 3  
**Day:** 3  
**Focus:** Family Membership Management & Invitation Workflow  
**Status:** Completed

Week 3 Day 3 berfokus pada pengembangan mekanisme undangan anggota keluarga agar Owner dan Admin dapat mengundang pengguna lain untuk bergabung ke dalam Family Workspace.

Implementasi mencakup otorisasi, pembuatan undangan, notifikasi email, validasi undangan, serta proses penerimaan undangan.

## 2. Objectives

- Mengimplementasikan otorisasi pengundangan anggota keluarga.
- Memungkinkan Owner dan Admin mengundang anggota melalui email.
- Mengirimkan notifikasi undangan melalui email.
- Mengamankan token undangan menggunakan hashing.
- Membatasi masa berlaku undangan selama tujuh hari.
- Memastikan hanya pengguna dengan email yang sesuai dapat menerima undangan.
- Mengintegrasikan proses penerimaan undangan dengan Family Workspace.

## 3. Implementation

### 3.1 Authorization

Memperbarui `FamilyPolicy` dengan kemampuan `invite()`.

Ketentuan akses:

| Role | Invite Member |
|---|---|
| Owner aktif | Allowed |
| Admin aktif | Allowed |
| Member aktif | Denied |
| Pending Member | Denied |
| Guest | Denied |

### 3.2 Invitation Service

Membuat `FamilyInvitationService` untuk menangani proses bisnis undangan.

Fitur yang diimplementasikan:

- Normalisasi alamat email menjadi lowercase.
- Pemeriksaan apakah pengguna sudah menjadi anggota keluarga.
- Pembuatan token acak menggunakan `Str::random(64)`.
- Penyimpanan token dalam bentuk hash menggunakan Laravel Hash.
- Masa berlaku undangan selama tujuh hari.
- Pencabutan undangan lama yang masih pending ketika undangan baru dibuat untuk email yang sama dalam keluarga yang sama.
- Penerimaan undangan menggunakan database transaction.
- Pembuatan membership baru dengan role `member` dan status `active`.
- Penolakan token tidak valid, kedaluwarsa, dicabut, atau sudah digunakan.
- Pemeriksaan kecocokan email pengguna dengan email undangan.

### 3.3 Email Notification

Membuat `FamilyInvitationNotification` menggunakan Laravel Notifications.

Informasi email meliputi:

- Nama keluarga pengundang.
- Nama pengguna yang mengundang.
- Informasi FamilyHub.
- Tautan untuk melihat undangan.
- Informasi masa berlaku undangan.

Konfigurasi SMTP Gmail berhasil diuji dan email undangan berhasil diterima pada akun email pengujian.

### 3.4 HTTP Integration

Membuat komponen berikut:

- `FamilyInvitationController`
- `FamilyInvitationAcceptanceController`
- `StoreFamilyInvitationRequest`
- `resources/views/invitations/show.blade.php`

Endpoint yang ditambahkan:

| Method | Endpoint | Route Name |
|---|---|---|
| POST | `/families/{family}/invitations` | `families.invitations.store` |
| GET | `/invitations/{token}` | `invitations.show` |
| POST | `/invitations/{token}/accept` | `invitations.accept` |

Seluruh endpoint berada di dalam middleware autentikasi.

Dashboard juga diperbarui dengan formulir undangan yang hanya ditampilkan kepada Owner dan Admin.

## 4. Manual Testing

Pengujian manual dilakukan menggunakan dua akun berbeda.

Hasil pengujian:

- Owner berhasil membuat undangan.
- Email undangan berhasil diterima melalui Gmail.
- Pengguna dengan email yang diundang berhasil mendaftar dan masuk.
- Pengguna berhasil menerima undangan.
- Pengguna tersebut terdaftar sebagai anggota aktif Family Workspace.
- Dashboard akun anggota menampilkan Family Workspace yang telah diikuti.

Pengujian menggunakan workspace `Eko Family`.

## 5. Automated Testing

Pengujian dilakukan menggunakan PHPUnit melalui Laravel Artisan Test.

Hasil pengujian:

| Test Suite | Result |
|---|---:|
| Unit ExampleTest | 1 passed |
| AuthenticationTest | 6 passed |
| DatabaseSeederTest | 1 passed |
| Feature ExampleTest | 1 passed |
| FamilyInvitationAcceptanceControllerTest | 7 passed |
| FamilyInvitationAcceptanceTest | 5 passed |
| FamilyInvitationControllerTest | 5 passed |
| FamilyInvitationNotificationTest | 1 passed |
| FamilyInvitationServiceTest | 4 passed |
| FamilyPolicyTest | 7 passed |
| FamilyServiceTest | 2 passed |
| FamilyWorkspaceTest | 4 passed |
| StoreTransactionRequestTest | 8 passed |
| TransactionPolicyTest | 6 passed |
| TransactionServiceTest | 6 passed |
| **Total** | **64 passed** |

**Assertions:** 170  
**Duration:** 2.03 seconds

### Code Quality

- PHP syntax validation: passed.
- Laravel Pint: 12 relevant Day 3 PHP files passed.
- Blade view compilation: passed.
- Full automated test suite: passed.

Catatan: pemeriksaan Pint terhadap seluruh project sebelumnya menemukan delapan style issues pada file di luar cakupan perubahan Day 3. File tersebut tidak diubah dalam pekerjaan ini.

## 6. Files Added or Updated

Komponen utama yang ditambahkan atau diperbarui:

- `app/Policies/FamilyPolicy.php`
- `app/Services/FamilyInvitationService.php`
- `app/Notifications/FamilyInvitationNotification.php`
- `app/Http/Controllers/FamilyInvitationController.php`
- `app/Http/Controllers/FamilyInvitationAcceptanceController.php`
- `app/Http/Requests/StoreFamilyInvitationRequest.php`
- `resources/views/invitations/show.blade.php`
- `resources/views/dashboard.blade.php`
- `routes/web.php`
- `tests/Feature/FamilyInvitationServiceTest.php`
- `tests/Feature/FamilyInvitationNotificationTest.php`
- `tests/Feature/FamilyInvitationControllerTest.php`
- `tests/Feature/FamilyInvitationAcceptanceTest.php`
- `tests/Feature/FamilyInvitationAcceptanceControllerTest.php`
- `tests/Feature/FamilyPolicyTest.php`

Total: 15 files changed, 1,195 insertions.

## 7. Git Commit

**Repository:** `novaskyy224-ux/family-hub-app`

**Branch:** `main`

**Commit:** `70a740f`

**Message:** `feat: implement family invitation workflow`

Source code berhasil di-push ke GitHub.

## 8. Known Limitations and Future Improvements

- Tautan undangan saat ini menggunakan domain lokal `.test`, sehingga belum dapat digunakan oleh anggota keluarga dari perangkat atau jaringan eksternal.
- Verifikasi kepemilikan email belum diterapkan sebagai persyaratan sebelum penerimaan undangan.
- Pencarian token saat ini memeriksa hash dari undangan pending yang belum kedaluwarsa. Pendekatan ini perlu dioptimalkan ketika jumlah undangan meningkat.
- Pengelolaan anggota seperti perubahan role, penghapusan anggota, dan pembatalan undangan melalui antarmuka belum menjadi bagian dari implementasi hari ini.

## 9. Conclusion

Week 3 Day 3 berhasil diselesaikan.

FamilyHub kini memiliki alur undangan anggota keluarga yang mencakup pembuatan undangan, pengiriman notifikasi email, validasi identitas berdasarkan email akun, dan penerimaan undangan.

Owner dan Admin dapat mengundang anggota baru, sedangkan Member biasa tidak memiliki izin untuk mengundang anggota.

Implementasi telah melewati pengujian manual, validasi sintaks PHP, pemeriksaan Laravel Pint pada file terkait, dan seluruh 64 automated tests.

**Status: Completed.**