# SYSTEM ARCHITECTURE — FAMILYHUB

**Project:** FamilyHub  
**Tagline:** One Family. One Space. Better Together.  
**Document Version:** 1.0  
**Status:** Initial System Architecture  
**Development Phase:** Week 1 — Day 4  
**Architecture Pattern:** Modular Monolith  
**Backend:** Laravel (PHP)  
**Database:** MySQL  

---

## 1. Overview

Dokumen ini menjelaskan rancangan arsitektur sistem FamilyHub, sebuah platform digital untuk membantu keluarga mengelola aktivitas, keuangan, pembagian tugas, informasi, dan kebutuhan rumah tangga dalam satu tempat.

FamilyHub menggunakan pendekatan **Modular Monolith**, yaitu seluruh modul aplikasi berada dalam satu aplikasi utama, tetapi memiliki pembagian tanggung jawab dan struktur kode yang terorganisasi.

Arsitektur ini dipilih agar pengembangan awal lebih sederhana, mudah dipelihara, dan memungkinkan pengembangan fitur secara bertahap.

## 2. Architecture Goals

Arsitektur FamilyHub memiliki tujuan:

1. Maintainability: kode mudah dipahami, dikembangkan, dan dipelihara.
2. Scalability: struktur memungkinkan penambahan modul dan peningkatan kapasitas.
3. Security: data setiap keluarga terlindungi melalui autentikasi dan otorisasi.
4. Modularity: setiap fitur memiliki tanggung jawab yang jelas.
5. Consistency: seluruh modul menggunakan aturan dan struktur data yang konsisten.
6. Extensibility: memungkinkan integrasi REST API dan aplikasi Flutter pada masa mendatang.

## 3. Technology Stack

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Laravel Blade | Menampilkan halaman aplikasi |
| Styling | Tailwind CSS | Desain dan responsivitas |
| Interaction | Alpine.js / JavaScript | Interaksi antarmuka |
| Backend | Laravel / PHP | Business logic dan request handling |
| ORM | Eloquent ORM | Interaksi database |
| Database | MySQL | Penyimpanan data |
| Authentication | Laravel Authentication | Autentikasi pengguna |
| API Authentication | Laravel Sanctum (jika diperlukan) | Autentikasi REST API |
| Development | Laragon | Local development |
| Version Control | Git & GitHub | Pengelolaan source code |

Versi Laravel dan PHP akan ditentukan setelah pemeriksaan kompatibilitas environment lokal.

## 4. High-Level System Architecture

FamilyHub menggunakan arsitektur berlapis dengan satu aplikasi backend utama.

```mermaid
flowchart TB
    U["Family Members<br/>Owner / Admin / Member"]
    B["Web Browser"]
    P["Presentation Layer<br/>Blade + Tailwind CSS + Alpine.js"]
    M["Middleware Layer<br/>Authentication + Family Context"]
    C["Application Layer<br/>Controllers"]
    S["Business Logic Layer<br/>Services + Policies"]
    MOD["Modular Application<br/>Dashboard / Finance / Bills<br/>Calendar / Tasks / Board<br/>Inventory / Notifications"]
    ORM["Data Access Layer<br/>Eloquent ORM"]
    DB[("MySQL Database")]
    FS["File Storage"]

    U --> B
    B --> P
    P --> M
    M --> C
    C --> S
    S --> MOD
    MOD --> ORM
    ORM --> DB
    MOD --> FS
```

### 4.1 Presentation Layer

Bertanggung jawab menampilkan antarmuka aplikasi kepada pengguna.

Komponen:
- Laravel Blade untuk halaman dan template.
- Tailwind CSS untuk styling.
- Alpine.js dan JavaScript untuk interaksi antarmuka.
- Responsive layout untuk desktop, tablet, dan mobile browser.

### 4.2 Middleware Layer

Bertanggung jawab memeriksa request sebelum diproses aplikasi.

Tanggung jawab:
- Memeriksa status autentikasi pengguna.
- Memastikan pengguna memiliki akses ke halaman.
- Memeriksa konteks keluarga yang sedang aktif.
- Menerapkan perlindungan terhadap akses yang tidak sah.

### 4.3 Application Layer

Mengelola request dari pengguna melalui controller.

Tanggung jawab:
- Menerima HTTP request.
- Melakukan validasi input.
- Memanggil service yang sesuai.
- Mengembalikan response berupa halaman atau data.

### 4.4 Business Logic Layer

Menangani aturan bisnis dan proses utama aplikasi.

Contoh:
- Menghitung ringkasan keuangan keluarga.
- Mengelola status pembayaran tagihan.
- Mengatur penugasan pekerjaan rumah.
- Memvalidasi undangan anggota keluarga.
- Mengelola hak akses berdasarkan role.

### 4.5 Data Access Layer

Menggunakan Eloquent ORM untuk mengakses dan mengelola data MySQL.

Tanggung jawab:
- Mengelola operasi CRUD.
- Menangani relasi antar-entitas.
- Menjalankan query database.
- Menjaga konsistensi data melalui transaksi database ketika diperlukan.

### 4.6 Database Layer

MySQL digunakan untuk menyimpan seluruh data utama FamilyHub, termasuk:

- User dan profil.
- Family workspace dan keanggotaan.
- Transaksi keuangan.
- Tagihan dan pembayaran.
- Kalender dan tugas.
- Family Board.
- Inventaris dan daftar belanja.
- Notifikasi.

Struktur database mengikuti dokumen `DATABASE-DESIGN.md`.

## 5. Modular Application Structure

FamilyHub dibagi menjadi beberapa modul berdasarkan tanggung jawab fungsional.

| Module | Main Responsibility |
|---|---|
| Authentication | Registrasi, login, logout, profil |
| Family Management | Workspace, anggota, undangan |
| Dashboard | Ringkasan aktivitas keluarga |
| Finance | Pemasukan, pengeluaran, kategori |
| Bills | Tagihan dan riwayat pembayaran |
| Calendar | Jadwal dan agenda keluarga |
| Tasks | Pembagian dan penyelesaian tugas |
| Family Board | Informasi dan pengumuman |
| Inventory | Persediaan kebutuhan rumah |
| Notifications | Pemberitahuan dalam aplikasi |

Setiap modul harus memiliki batas tanggung jawab yang jelas dan tidak mengakses proses internal modul lain secara sembarangan.

## 6. Proposed Laravel Project Structure

Struktur direktori awal yang diusulkan:

```text
app/
├── Http/
│   ├── Controllers/
│   │   ├── Auth/
│   │   ├── Family/
│   │   ├── DashboardController.php
│   │   ├── FinanceController.php
│   │   ├── BillController.php
│   │   ├── CalendarController.php
│   │   ├── TaskController.php
│   │   ├── BoardController.php
│   │   ├── InventoryController.php
│   │   └── NotificationController.php
│   ├── Middleware/
│   └── Requests/
├── Models/
├── Policies/
└── Services/
    ├── Family/
    ├── Finance/
    ├── Bills/
    ├── Calendar/
    ├── Tasks/
    ├── Board/
    ├── Inventory/
    └── Notifications/

resources/
├── views/
│   ├── layouts/
│   ├── components/
│   ├── auth/
│   ├── dashboard/
│   ├── family/
│   ├── finance/
│   ├── bills/
│   ├── calendar/
│   ├── tasks/
│   ├── board/
│   ├── inventory/
│   └── notifications/
└── css/

routes/
├── web.php
└── api.php

database/
├── migrations/
├── seeders/
└── factories/
```

Struktur ini merupakan rancangan awal. Penyesuaian dapat dilakukan ketika implementasi Laravel dimulai.

## 7. Multi-Family Architecture

FamilyHub dirancang sebagai multi-family platform.

Artinya, satu aplikasi dapat digunakan oleh banyak keluarga dengan workspace yang terpisah.

Setiap keluarga memiliki:
- Identitas workspace.
- Daftar anggota.
- Pengaturan dan informasi keluarga.
- Data transaksi dan tagihan.
- Jadwal dan tugas.
- Informasi dan inventaris.

### 7.1 Data Isolation

Setiap data yang dimiliki keluarga harus memiliki relasi ke `family_id`, sesuai rancangan database.

Prinsip pengamanan:

1. Pengguna harus memiliki autentikasi yang valid.
2. Pengguna harus terdaftar sebagai anggota keluarga yang bersangkutan.
3. Setiap operasi data harus memvalidasi keanggotaan dan hak akses.
4. Query data keluarga harus dibatasi berdasarkan konteks keluarga yang telah diverifikasi.
5. Pengguna tidak boleh mengakses data keluarga lain hanya dengan mengubah ID pada URL atau request.

**Penting:** Filter pada frontend bukan mekanisme keamanan. Validasi akses harus dilakukan di backend melalui middleware, policies, dan pemeriksaan kepemilikan data.

### 7.2 Family Context

Ketika pengguna memiliki akses ke lebih dari satu keluarga, sistem perlu mengetahui workspace yang sedang aktif.

Konteks keluarga aktif harus divalidasi kembali terhadap keanggotaan pengguna pada setiap request yang membutuhkan akses data keluarga.

Mekanisme pemilihan dan penyimpanan family context akan ditentukan lebih lanjut ketika implementasi dimulai.

## 8. Authentication and Authorization Flow

Alur autentikasi dan otorisasi:

```mermaid
flowchart TD
    A["User opens FamilyHub"] --> B["Login / Register"]
    B --> C{"Authentication valid?"}
    C -->|No| D["Show validation error"]
    D --> B
    C -->|Yes| E["Load user account"]
    E --> F["Check family membership"]
    F --> G{"Has family workspace?"}
    G -->|No| H["Create or Join Family"]
    G -->|Yes| I["Open Family Workspace"]
    H --> I
    I --> J["Load Dashboard"]
    J --> K["Check role and permissions"]
    K --> L["Access authorized features"]
```

Autentikasi bertugas memastikan identitas pengguna, sedangkan otorisasi menentukan tindakan yang boleh dilakukan pengguna.

Keduanya merupakan proses yang berbeda dan harus diterapkan secara konsisten.

## 9. Data Flow

Contoh aliran data pada modul Finance:

1. Pengguna membuka halaman Finance.
2. Sistem memeriksa autentikasi dan keanggotaan keluarga.
3. Pengguna memasukkan transaksi.
4. Controller menerima dan memvalidasi input.
5. Service memproses aturan bisnis transaksi.
6. Eloquent menyimpan data transaksi ke MySQL.
7. Sistem mengembalikan hasil kepada pengguna.
8. Dashboard dapat menampilkan ringkasan terbaru.

Alur ini juga menjadi acuan umum untuk modul lain dengan business logic masing-masing.

## 10. API Architecture

Pada MVP, aplikasi web menjadi antarmuka utama.

REST API dipersiapkan sebagai jalur integrasi untuk kebutuhan masa depan, seperti:
- Aplikasi mobile Flutter.
- Integrasi dengan layanan eksternal.
- Pengembangan fitur lintas platform.

API tidak harus dibangun seluruhnya pada tahap awal.

Apabila REST API diimplementasikan, endpoint harus menerapkan autentikasi, validasi, otorisasi, dan pembatasan akses berdasarkan keluarga.

Laravel Sanctum menjadi opsi autentikasi API yang akan dievaluasi sesuai kebutuhan implementasi.

## 11. File Storage Architecture

File yang mungkin digunakan FamilyHub meliputi:
- Foto profil pengguna.
- Foto atau lampiran informasi keluarga.
- Lampiran transaksi atau kebutuhan rumah tangga apabila fitur tersebut diperlukan.

File disimpan melalui mekanisme Laravel Storage.

Ketentuan:
- Validasi jenis dan ukuran file.
- Hindari menyimpan file sensitif di direktori publik tanpa perlindungan.
- Gunakan nama file yang aman dan tidak mudah ditebak.
- Periksa otorisasi sebelum memberikan akses ke file privat.

Jenis lampiran yang benar-benar masuk MVP akan ditentukan saat implementasi fitur.

## 12. Security Architecture

Keamanan menjadi tanggung jawab seluruh lapisan aplikasi.

| Security Area | Implementation Direction |
|---|---|
| Authentication | Password hashing dan session management |
| Authorization | Middleware dan Laravel Policies |
| Data Isolation | Family membership dan family_id validation |
| Input Validation | Laravel Form Request |
| CSRF | Laravel CSRF protection |
| SQL Injection | Eloquent dan parameterized queries |
| Session Security | Secure session configuration |
| API Security | Authentication dan authorization |
| File Upload | Validasi file dan akses terkontrol |
| Secrets | Environment variables |
| Transport Security | HTTPS pada deployment |

Pengujian keamanan juga harus mencakup upaya akses data antar-keluarga atau IDOR (Insecure Direct Object Reference).

## 13. Deployment Architecture

Arah deployment awal:

```text
User Device
    |
    v
Web Browser
    |
    v
HTTPS
    |
    v
Web Server
    |
    v
Laravel Application
    |
    v
MySQL Database
    |
    v
Application Storage
```

Lingkungan pengembangan:
- Windows.
- Laragon.
- PHP.
- MySQL.
- Git dan GitHub.

Lingkungan produksi:
- Linux VPS atau layanan hosting yang kompatibel dengan kebutuhan Laravel.
- Web server.
- PHP runtime.
- MySQL.
- HTTPS.
- Backup database dan file.

Penyedia hosting dan spesifikasi server belum ditentukan.

## 14. Architecture Decisions

| ID | Decision | Status |
|---|---|---|
| SA-001 | Menggunakan Modular Monolith | Proposed |
| SA-002 | Backend menggunakan Laravel | Proposed |
| SA-003 | Database menggunakan MySQL | Proposed |
| SA-004 | Frontend menggunakan Blade dan Tailwind CSS | Proposed |
| SA-005 | Menggunakan Eloquent ORM | Proposed |
| SA-006 | Menggunakan family-based data isolation | Required |
| SA-007 | REST API dipersiapkan untuk integrasi mendatang | Planned |
| SA-008 | Flutter sebagai kemungkinan aplikasi mobile mendatang | Future |
| SA-009 | Deployment menggunakan environment yang kompatibel dengan Laravel | Planned |

## 15. Open Architecture Decisions

Beberapa hal masih memerlukan keputusan lebih lanjut:

| ID | Question | Status |
|---|---|---|
| OSA-001 | Versi Laravel dan PHP yang digunakan? | Pending |
| OSA-002 | Bagaimana mekanisme pemilihan family context? | Pending |
| OSA-003 | Apakah REST API dibangun bersamaan dengan web MVP? | Pending |
| OSA-004 | Bagaimana strategi penyimpanan file privat? | Pending |
| OSA-005 | Hosting apa yang akan digunakan? | Pending |
| OSA-006 | Bagaimana strategi background jobs dan scheduling? | Pending |

Keputusan yang belum final tidak boleh dianggap sebagai fitur atau implementasi yang sudah tersedia.

## 16. Conclusion

Arsitektur FamilyHub dirancang menggunakan pendekatan Modular Monolith dengan Laravel dan MySQL.

Pendekatan ini memungkinkan pengembangan fitur secara bertahap, menjaga pemisahan tanggung jawab setiap modul, serta mendukung kebutuhan multi-family platform.

Aspek paling penting dalam arsitektur ini adalah keamanan data antar-keluarga. Setiap request yang mengakses data keluarga harus melalui proses autentikasi, pemeriksaan keanggotaan, dan otorisasi backend.

Dokumen ini menjadi acuan arsitektur awal sebelum proses implementasi aplikasi FamilyHub dimulai.

---

**Document End — FamilyHub System Architecture v1.0**