# Week 3 Day 1 — Authentication Integration

## 1. Overview

Week 3 Day 1 berfokus pada implementasi sistem autentikasi dasar FamilyHub menggunakan Laravel session-based authentication.

Pengembangan mencakup registrasi pengguna, login, logout, session management, proteksi route, dashboard awal, serta automated testing untuk memastikan alur autentikasi berjalan dengan benar.

- **Project:** FamilyHub
- **Development Stage:** Week 3 — Backend Hardening and Core Features
- **Day:** 1
- **Focus:** Session-Based Authentication
- **Source Repository:** [family-hub-app](https://github.com/novaskyy224-ux/family-hub-app)
- **Source Commit:** `62cd1d8` — `feat: implement session-based authentication`

## 2. Objectives

- Mengimplementasikan registrasi akun pengguna.
- Mengimplementasikan login menggunakan email dan password.
- Mengimplementasikan logout dan session invalidation.
- Mengamankan halaman dashboard menggunakan authentication middleware.
- Membatasi halaman login dan register untuk pengguna yang belum login.
- Mengimplementasikan validasi input menggunakan Form Request.
- Membuat automated tests untuk memvalidasi alur autentikasi.
- Memastikan seluruh pengujian berjalan menggunakan SQLite in-memory.

## 3. Authentication Implementation

### 3.1 Registration

File:
- `app/Http/Requests/Auth/RegisterRequest.php`
- `AuthenticatedSessionController.php`
- `resources/views/auth/register.blade.php`

Implementasi registrasi mencakup:

- Validasi nama pengguna, maksimal 100 karakter.
- Validasi email dan batas panjang 150 karakter.
- Pemeriksaan keunikan email pada tabel users.
- Validasi password minimal 8 karakter.
- Konfirmasi password melalui `password_confirmation`.
- Pembuatan akun pengguna baru.
- Login otomatis setelah registrasi berhasil.
- Session regeneration setelah autentikasi.

Password diproses menggunakan Laravel Hash sebelum disimpan ke database.

### 3.2 Login

File:
- `app/Http/Requests/Auth/LoginRequest.php`
- `AuthenticatedSessionController.php`
- `resources/views/auth/login.blade.php`

Fitur login mencakup:

- Validasi email dan password.
- Autentikasi menggunakan `Auth::attempt()`.
- Dukungan opsi Remember Me.
- Session regeneration setelah login berhasil.
- Penanganan kredensial yang tidak sesuai.
- Redirect menuju dashboard setelah autentikasi berhasil.

### 3.3 Logout

Logout diimplementasikan melalui method `destroy()` pada `AuthenticatedSessionController`.

Proses logout mencakup:

- Mengakhiri autentikasi pengguna melalui `Auth::logout()`.
- Menginvalidasi session.
- Membuat ulang CSRF token.
- Mengarahkan pengguna kembali ke halaman login.

### 3.4 Dashboard

File:
- `app/Http/Controllers/DashboardController.php`
- `resources/views/dashboard.blade.php`

Dashboard awal FamilyHub menyediakan:

- Branding FamilyHub.
- Sapaan berdasarkan nama pengguna yang sedang login.
- Informasi sambutan.
- Tombol logout.

Dashboard masih merupakan halaman awal untuk memverifikasi integrasi autentikasi. Modul aktivitas keluarga dan fitur utama FamilyHub belum diimplementasikan pada halaman ini.

## 4. Route and Middleware Configuration

Route autentikasi didaftarkan pada `routes/web.php`.

### Guest Routes

| Method | URI | Purpose |
|---|---|---|
| GET | `/register` | Menampilkan halaman registrasi |
| POST | `/register` | Memproses registrasi |
| GET | `/login` | Menampilkan halaman login |
| POST | `/login` | Memproses login |

Route tersebut menggunakan middleware `guest`.

### Authenticated Routes

| Method | URI | Purpose |
|---|---|---|
| GET | `/dashboard` | Menampilkan dashboard |
| POST | `/logout` | Memproses logout |

Route tersebut menggunakan middleware `auth`.

Konfigurasi ini memastikan pengguna yang belum login tidak dapat mengakses dashboard, sedangkan pengguna yang sudah login tidak perlu mengakses kembali halaman login atau registrasi.

## 5. Frontend Implementation

Halaman autentikasi menggunakan Blade Template dan Tailwind CSS.

Implemented views:

- `resources/views/auth/login.blade.php`
- `resources/views/auth/register.blade.php`
- `resources/views/dashboard.blade.php`

Desain menggunakan pendekatan:

- Minimalis dan modern.
- Layout form terpusat.
- Warna dominan indigo.
- Background netral.
- Form input dengan struktur sederhana.
- Navigasi antara login dan register.

Frontend dependencies dipasang menggunakan npm.

Environment:
- Node.js `v22.19.0`
- npm `10.9.3`
- Vite `7.3.8`
- Tailwind CSS `4.x`

Build command:

```bash
npm install
npm run build
```

Build berhasil menghasilkan:

- `public/build/manifest.json`
- Compiled CSS asset
- Compiled JavaScript asset

NPM audit melaporkan 0 vulnerabilities pada saat instalasi.

## 6. Automated Testing

File pengujian baru:

`tests/Feature/Auth/AuthenticationTest.php`

Pengujian menggunakan:

- PHPUnit
- Laravel Feature Testing
- `RefreshDatabase`
- SQLite in-memory
- Laravel Authentication Facade

### Authentication Test Cases

| Test Case | Result |
|---|---|
| User can register and is authenticated | Passed |
| User cannot register with existing email | Passed |
| User can login with valid credentials | Passed |
| User cannot login with invalid password | Passed |
| Guest cannot access dashboard | Passed |
| Authenticated user can logout | Passed |

Focused authentication test:

| Metric | Result |
|---|---:|
| Tests Passed | 6 |
| Assertions | 26 |
| Failed Tests | 0 |

### Full Test Suite

Command:

```bash
php artisan test
```

Results:

| Metric | Result |
|---|---:|
| Unit Tests | 1 |
| Feature Tests | 28 |
| Total Tests Passed | 29 |
| Assertions | 74 |
| Failed Tests | 0 |
| Duration | 1.36 seconds |

Seluruh test yang tersedia berhasil dijalankan tanpa kegagalan.

## 7. Manual Browser Verification

Pengujian manual dilakukan melalui Laravel development server.

Command:

```bash
php artisan serve
```

Base URL:

`http://127.0.0.1:8000`

Skenario yang diverifikasi:

1. Membuka halaman registrasi.
2. Melakukan registrasi akun pengujian.
3. Memastikan pengguna otomatis diarahkan ke dashboard.
4. Memastikan nama pengguna ditampilkan pada dashboard.
5. Melakukan logout.
6. Memastikan pengguna diarahkan kembali ke halaman login.

Hasil pengamatan:

- Halaman register berhasil ditampilkan.
- Halaman login berhasil ditampilkan.
- Dashboard berhasil diakses setelah registrasi.
- Nama pengguna berhasil ditampilkan.
- Logout berhasil mengakhiri sesi pengguna.
- Setelah logout, pengguna diarahkan kembali ke halaman login.

Pengujian manual tersebut melengkapi automated testing untuk alur autentikasi dasar.

## 8. Environment and Safety

Konfigurasi automated testing menggunakan SQLite in-memory melalui `phpunit.xml`:

```xml
<env name="APP_ENV" value="testing"/>
<env name="DB_CONNECTION" value="sqlite"/>
<env name="DB_DATABASE" value=":memory:"/>
<env name="SESSION_DRIVER" value="array"/>
```

Pemeriksaan dan validasi yang dilakukan:

- PHP syntax validation.
- Laravel Pint.
- `git diff --check`.
- Focused authentication tests.
- Full automated test suite.
- Vite production build.
- Manual browser verification.

Pengujian database dilakukan menggunakan konfigurasi testing dan tidak memerlukan reset database MySQL development.

## 9. Git Progress

Source implementation berhasil disimpan dan dipublikasikan ke GitHub.

Commit:

```text
62cd1d8 feat: implement session-based authentication
```

Commit mencakup 10 file dengan total 3.138 baris penambahan.

File utama yang ditambahkan atau diperbarui:

- `AuthenticatedSessionController.php`
- `DashboardController.php`
- `LoginRequest.php`
- `RegisterRequest.php`
- `login.blade.php`
- `register.blade.php`
- `dashboard.blade.php`
- `routes/web.php`
- `AuthenticationTest.php`
- `package-lock.json`

Repository:

https://github.com/novaskyy224-ux/family-hub-app

Push ke branch `main` berhasil dilakukan.

## 10. Limitations and Follow-up Items

Beberapa fitur dan aspek teknis masih perlu dikembangkan:

| Item | Status |
|---|---|
| Basic registration | Implemented |
| Basic login | Implemented |
| Logout and session invalidation | Implemented |
| Dashboard authentication protection | Implemented |
| Family workspace creation | Not implemented |
| Family invitation and joining flow | Not implemented |
| Active family context selection | Not implemented |
| User profile management | Not implemented |
| Email verification workflow | Not implemented |
| Password reset interface and workflow | Not implemented |

Catatan pengembangan:

- Registrasi saat ini hanya membuat akun pengguna dan belum otomatis membuat Family Workspace.
- Dashboard masih berupa halaman sambutan awal.
- Pengelolaan profil pengguna belum tersedia.
- Integrasi autentikasi dengan family membership dan authorization perlu dilanjutkan.
- Implementasi fitur transaksi harus tetap menggunakan identitas pengguna terautentikasi sebagai sumber actor identity.
- Perlindungan akses berdasarkan keanggotaan keluarga perlu diterapkan pada controller dan route fitur berikutnya.

## 11. Deliverables

Week 3 Day 1 menghasilkan:

- Session-based authentication.
- Registration functionality.
- Login functionality.
- Logout functionality.
- Authentication middleware integration.
- Login and registration Form Requests.
- Initial authenticated dashboard.
- Six authentication feature tests.
- Successful Vite production build.
- Successful manual browser verification.
- Source commit `62cd1d8`.
- GitHub push berhasil.

## 12. Conclusion

Week 3 Day 1 berhasil menyelesaikan implementasi autentikasi dasar FamilyHub menggunakan Laravel session-based authentication.

Fitur registrasi, login, logout, session management, serta proteksi dashboard telah diimplementasikan dan diuji.

Automated testing menghasilkan 29 test passed dengan 74 assertions dan tanpa kegagalan. Pengujian manual melalui browser juga berhasil memverifikasi alur registrasi, akses dashboard, dan logout.

Dengan selesainya tahap ini, FamilyHub telah memiliki fondasi autentikasi pengguna untuk mendukung pengembangan fitur aplikasi berikutnya.

Tahap selanjutnya akan berfokus pada pengembangan Family Workspace, membership management, dan integrasi autentikasi dengan konteks keluarga.

---

**Project:** FamilyHub

**Milestone:** Week 3 Day 1

**Status:** Completed

**Source Commit:** `62cd1d8`

**Next Milestone:** Week 3 Day 2 — Family Workspace and Membership Foundation