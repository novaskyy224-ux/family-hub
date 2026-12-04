# Week 3 Day 4 — Family Member Management

## 1. Overview

**Project:** FamilyHub  
**Week:** 3  
**Day:** 4  
**Focus:** Family Member Management  
**Status:** Completed

Week 3 Day 4 berfokus pada pengembangan fitur pengelolaan anggota keluarga dalam Family Workspace.

Implementasi mencakup pengaturan role anggota, penghapusan anggota dari workspace, pembatasan akses berdasarkan role, serta perbaikan alur undangan kembali bagi anggota yang sebelumnya telah dikeluarkan.

Fitur dirancang dengan mempertimbangkan keamanan dan konsistensi data membership pada setiap Family Workspace.

## 2. Objectives

- Memungkinkan Owner mengubah role anggota keluarga.
- Memungkinkan Owner mengeluarkan Admin dan Member.
- Memungkinkan Admin mengeluarkan Member saja.
- Membatasi Member agar tidak dapat mengelola anggota lain.
- Memastikan Owner tidak dapat mengeluarkan dirinya sendiri melalui fitur penghapusan anggota.
- Mempertahankan riwayat membership menggunakan status `removed`.
- Memungkinkan anggota yang sudah dikeluarkan untuk menerima undangan kembali.
- Mengintegrasikan pengelolaan anggota ke Dashboard FamilyHub.
- Memastikan seluruh proses memiliki validasi dan otorisasi pada backend.

## 3. Implementation

### 3.1 Authorization and Policy

Memperbarui `FamilyPolicy` dengan dua kemampuan baru:

- `removeMember()`
- `changeMemberRole()`

Ketentuan akses:

| Role | Remove Member | Change Role |
|---|---|---|
| Owner aktif | Admin dan Member | Admin dan Member |
| Admin aktif | Member saja | Denied |
| Member aktif | Denied | Denied |
| Pending Member | Denied | Denied |
| Guest | Denied | Denied |

Aturan tambahan:

- Anggota hanya dapat dikelola dalam Family Workspace yang sama.
- Anggota yang sudah tidak aktif tidak dapat dikelola melalui fitur ini.
- Pengguna tidak dapat mengeluarkan dirinya sendiri.
- Owner tidak dapat dikeluarkan melalui fitur pengelolaan anggota biasa.
- Role Owner tidak dapat diberikan melalui fitur perubahan role.

### 3.2 Family Member Service

Membuat `FamilyMemberService` untuk menangani proses bisnis pengelolaan anggota.

Fitur yang diimplementasikan:

- Penghapusan anggota menggunakan perubahan status membership menjadi `removed`.
- Perubahan role anggota menjadi `admin` atau `member`.
- Validasi role sebelum perubahan dilakukan.
- Pemeriksaan otorisasi menggunakan Laravel Gate.
- Penggunaan database transaction untuk menjaga konsistensi proses.
- Penguncian data Family dan FamilyMember menggunakan `lockForUpdate()` selama proses perubahan.
- Memastikan target anggota berasal dari Family Workspace yang sesuai.

Penghapusan anggota tidak menghapus record membership dari database. Status diubah menjadi `removed` sehingga riwayat membership tetap tersedia.

### 3.3 HTTP Integration

Membuat komponen berikut:

- `FamilyMemberController`
- `UpdateFamilyMemberRoleRequest`

Endpoint yang ditambahkan:

| Method | Endpoint | Route Name |
|---|---|---|
| DELETE | `/families/{family}/members/{member}` | `families.members.remove` |
| PATCH | `/families/{family}/members/{member}/role` | `families.members.update-role` |

Seluruh endpoint berada di dalam middleware autentikasi.

Controller melakukan pemeriksaan akses terhadap Family Workspace sebelum meneruskan proses kepada service.

Request perubahan role membatasi nilai yang diperbolehkan menjadi `admin` dan `member`.

### 3.4 Dashboard Integration

Memperbarui `DashboardController` agar memuat daftar anggota aktif dari setiap Family Workspace.

Dashboard diperbarui dengan informasi:

- Nama anggota.
- Email anggota.
- Role anggota.
- Jumlah anggota aktif.
- Formulir perubahan role.
- Tombol penghapusan anggota.
- Formulir undangan anggota.

Kontrol pengelolaan anggota ditampilkan berdasarkan role pengguna:

- Owner dapat mengubah role dan mengeluarkan Admin atau Member.
- Admin hanya dapat mengeluarkan Member.
- Member tidak memiliki kontrol pengelolaan anggota.

### 3.5 Re-invitation Workflow

Memperbarui `FamilyInvitationService` untuk mendukung undangan kembali kepada pengguna yang sebelumnya telah dikeluarkan dari Family Workspace.

Perbaikan yang dilakukan:

- Membership dengan status `removed` tidak lagi menghalangi pembuatan undangan baru.
- Membership aktif atau status lain selain `removed` tetap diperhitungkan dalam pemeriksaan anggota yang sudah terdaftar.
- Pengguna yang menerima undangan kembali akan menggunakan record membership sebelumnya.
- Status membership diperbarui menjadi `active`.
- Role membership diatur kembali menjadi `member`.
- Waktu `joined_at` diperbarui.
- Tidak dibuat record membership duplikat.
- Undangan yang berhasil diterima diperbarui menjadi `accepted`.

Proses penerimaan undangan tetap menggunakan validasi token, pemeriksaan email, database transaction, dan penguncian data.

### 3.6 Homepage Route Test

Memperbarui `tests/Feature/ExampleTest.php`.

Perubahan dilakukan karena halaman utama FamilyHub sekarang mengarahkan guest ke halaman login, bukan lagi menampilkan halaman dengan HTTP 200 secara langsung.

Test diperbarui untuk memastikan guest diarahkan ke route login.

## 4. Manual Testing

Pengujian manual dilakukan melalui browser menggunakan Family Workspace `Eko Family`.

Hasil pengujian:

- Halaman login FamilyHub berhasil ditampilkan.
- Dashboard menampilkan informasi Family Workspace.
- Daftar anggota aktif berhasil ditampilkan.
- Owner berhasil mengubah role anggota dari Member menjadi Admin.
- Owner berhasil mengembalikan role anggota dari Admin menjadi Member.
- Pesan notifikasi keberhasilan perubahan role ditampilkan.
- Kontrol pengelolaan anggota ditampilkan sesuai role pengguna.

Pengujian manual perubahan role berhasil dilakukan melalui browser.

## 5. Automated Testing

Pengujian dilakukan menggunakan PHPUnit melalui Laravel Artisan Test.

Hasil pengujian akhir:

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
| FamilyInvitationServiceTest | 6 passed |
| FamilyMemberControllerTest | 6 passed |
| FamilyMemberServiceTest | 6 passed |
| FamilyPolicyTest | 10 passed |
| FamilyServiceTest | 2 passed |
| FamilyWorkspaceTest | 4 passed |
| StoreTransactionRequestTest | 8 passed |
| TransactionPolicyTest | 6 passed |
| TransactionServiceTest | 6 passed |
| **Total** | **81 passed** |

**Assertions:** 208  
**Failed Tests:** 0  
**Duration:** 1.97 seconds

### Code Quality

- PHP syntax validation: passed.
- Laravel Pint pada file PHP yang diperbarui atau dibuat: passed.
- Blade view compilation: passed.
- Dashboard manual browser testing: passed.
- Full automated test suite: passed.

## 6. Files Added or Updated

Komponen utama yang ditambahkan atau diperbarui:

- `app/Http/Controllers/DashboardController.php`
- `app/Http/Controllers/FamilyMemberController.php`
- `app/Http/Requests/UpdateFamilyMemberRoleRequest.php`
- `app/Policies/FamilyPolicy.php`
- `app/Services/FamilyMemberService.php`
- `app/Services/FamilyInvitationService.php`
- `resources/views/dashboard.blade.php`
- `routes/web.php`
- `tests/Feature/ExampleTest.php`
- `tests/Feature/FamilyInvitationServiceTest.php`
- `tests/Feature/FamilyMemberControllerTest.php`
- `tests/Feature/FamilyMemberServiceTest.php`
- `tests/Feature/FamilyPolicyTest.php`

Total