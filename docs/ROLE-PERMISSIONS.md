# ROLE & PERMISSIONS — FAMILYHUB

**Project:** FamilyHub  
**Tagline:** One Family. One Space. Better Together.  
**Document Version:** 1.0  
**Status:** Initial Role & Permission Specification  
**Development Phase:** Week 1 — Day 4  

---

## 1. Overview

Dokumen ini mendefinisikan role, hak akses, dan aturan otorisasi pengguna dalam FamilyHub.

FamilyHub merupakan platform multi-family yang memungkinkan banyak keluarga menggunakan satu aplikasi dengan workspace masing-masing.

Setiap pengguna memiliki akun individual dan dapat menjadi anggota dari satu atau beberapa workspace keluarga.

Untuk menjaga keamanan dan keteraturan penggunaan aplikasi, FamilyHub menggunakan tiga role utama:

1. Family Owner
2. Family Admin
3. Family Member

Setiap role memiliki kewenangan berbeda sesuai tanggung jawabnya dalam workspace keluarga.

## 2. Authorization Principles

Sistem otorisasi FamilyHub menggunakan prinsip berikut:

### 2.1 Authentication

Setiap pengguna harus memiliki identitas akun yang valid dan telah melalui proses autentikasi sebelum mengakses fitur yang memerlukan login.

### 2.2 Family Membership

Pengguna hanya dapat mengakses workspace keluarga tempat akun tersebut terdaftar sebagai anggota.

### 2.3 Role-Based Access Control

Setiap pengguna memiliki role dalam konteks keluarga tertentu.

Role pengguna dapat berbeda antara satu keluarga dengan keluarga lainnya.

Contoh:
- Pengguna A merupakan Owner di Keluarga 1.
- Pengguna A merupakan Member di Keluarga 2.

### 2.4 Least Privilege

Pengguna hanya diberikan hak akses yang diperlukan untuk menjalankan tanggung jawabnya.

### 2.5 Backend Authorization

Seluruh pemeriksaan permission wajib dilakukan di backend.

Menyembunyikan tombol atau menu pada frontend tidak dianggap sebagai mekanisme keamanan yang memadai.

### 2.6 Family Data Isolation

Tidak ada pengguna yang boleh mengakses data keluarga lain tanpa keanggotaan dan otorisasi yang valid.

---

## 3. User Roles

### 3.1 Family Owner

Family Owner merupakan pemilik utama workspace keluarga dan memiliki kewenangan tertinggi.

Responsibilities:
- Mengelola identitas dan pengaturan keluarga.
- Mengelola anggota dan role.
- Mengatur kebijakan privasi keluarga.
- Mengelola seluruh modul.
- Mengelola kepemilikan workspace.

Permissions:
- Membuat workspace keluarga.
- Mengubah informasi keluarga.
- Mengundang anggota.
- Mengubah role anggota.
- Menghapus anggota.
- Mengatur izin keuangan.
- Mengelola transaksi dan tagihan.
- Mengelola kalender dan tugas.
- Mengelola Family Board.
- Mengelola inventaris dan daftar belanja.
- Melihat dan mengelola notifikasi.
- Menghapus workspace setelah melalui konfirmasi.

Restrictions:
- Owner tidak dapat menghapus dirinya sendiri selama belum ada Owner pengganti.
- Setiap keluarga wajib memiliki minimal satu Owner.
- Perubahan kepemilikan harus melalui proses transfer yang terkontrol.

### 3.2 Family Admin

Family Admin membantu Owner dalam pengelolaan aktivitas dan operasional keluarga.

Responsibilities:
- Membantu mengelola anggota.
- Mengelola informasi keluarga sesuai kewenangan.
- Mengelola aktivitas dan kebutuhan rumah tangga.
- Membantu pengelolaan transaksi dan tagihan.

Permissions:
- Melihat dashboard.
- Mengubah profil sendiri.
- Mengundang anggota baru.
- Melihat daftar anggota.
- Menghapus anggota dengan role Member.
- Mengelola transaksi sesuai pengaturan privasi.
- Mengelola tagihan.
- Mengelola kalender.
- Membuat dan mengelola tugas.
- Membuat dan mengelola pengumuman Family Board.
- Mengelola inventaris.
- Mengelola daftar belanja.
- Melihat notifikasi.

Restrictions:
- Tidak dapat menghapus workspace.
- Tidak dapat mengubah role pengguna.
- Tidak dapat menghapus Owner atau Admin lainnya.
- Tidak dapat mengambil alih kepemilikan workspace.
- Tidak dapat mengubah kebijakan utama privasi keluarga.

### 3.3 Family Member

Family Member merupakan anggota standar yang menggunakan fitur FamilyHub untuk berpartisipasi dalam aktivitas keluarga.

Responsibilities:
- Berpartisipasi dalam aktivitas keluarga.
- Memperbarui informasi pribadi.
- Membantu pengelolaan tugas dan kebutuhan rumah tangga.
- Menambahkan informasi yang relevan sesuai izin.

Permissions:
- Melihat dashboard.
- Mengubah profil sendiri.
- Melihat daftar anggota.
- Melihat informasi keluarga sesuai izin.
- Melihat transaksi sesuai pengaturan privasi.
- Menambahkan transaksi.
- Mengubah atau menghapus transaksi milik sendiri sesuai kebijakan.
- Melihat tagihan sesuai pengaturan privasi.
- Mengelola agenda kalender.
- Membuat tugas.
- Menyelesaikan tugas yang diberikan.
- Memberikan kontribusi pada Family Board sesuai izin.
- Mengelola inventaris.
- Mengelola daftar belanja.
- Melihat notifikasi.

Restrictions:
- Tidak dapat mengubah pengaturan utama keluarga.
- Tidak dapat mengundang anggota tanpa izin.
- Tidak dapat mengubah role anggota.
- Tidak dapat menghapus anggota lain.
- Tidak dapat menghapus workspace.
- Tidak dapat mengakses data keluarga yang bukan tempatnya terdaftar.

---

## 4. Role & Permission Matrix

Keterangan:

- ✓ = Diizinkan.
- — = Tidak diizinkan.
- Configurable = Bergantung pada pengaturan atau permission keluarga.

| Permission | Owner | Admin | Member |
|---|---|---|---|
| Melihat dashboard | ✓ | ✓ | ✓ |
| Mengubah profil sendiri | ✓ | ✓ | ✓ |
| Melihat daftar anggota | ✓ | ✓ | ✓ |
| Mengubah informasi keluarga | ✓ | ✓ | — |
| Mengundang anggota | ✓ | ✓ | — |
| Mengubah role anggota | ✓ | — | — |
| Menghapus Member | ✓ | ✓ | — |
| Menghapus Admin | ✓ | — | — |
| Menghapus Owner | Transfer required | — | — |
| Menghapus workspace | ✓ | — | — |
| Mengatur privasi keluarga | ✓ | — | — |
| Melihat transaksi | ✓ | Configurable | Configurable |
| Menambahkan transaksi | ✓ | ✓ | ✓ |
| Mengubah transaksi sendiri | ✓ | ✓ | ✓ |
| Mengubah transaksi orang lain | ✓ | Configurable | — |
| Menghapus transaksi sendiri | ✓ | ✓ | ✓ |
| Menghapus transaksi orang lain | ✓ | Configurable | — |
| Melihat tagihan | ✓ | Configurable | Configurable |
| Mengelola tagihan | ✓ | ✓ | Configurable |
| Melihat kalender | ✓ | ✓ | ✓ |
| Membuat agenda | ✓ | ✓ | ✓ |
| Mengubah agenda sendiri | ✓ | ✓ | ✓ |
| Mengubah agenda orang lain | ✓ | Configurable | — |
| Membuat tugas | ✓ | ✓ | ✓ |
| Mengelola seluruh tugas | ✓ | ✓ | — |
| Menyelesaikan tugas sendiri | ✓ | ✓ | ✓ |
| Membuat pengumuman | ✓ | ✓ | — |
| Mengelola pengumuman | ✓ | ✓ | — |
| Melihat Family Board | ✓ | ✓ | ✓ |
| Mengelola inventaris | ✓ | ✓ | ✓ |
| Mengelola daftar belanja | ✓ | ✓ | ✓ |
| Melihat notifikasi | ✓ | ✓ | ✓ |

Permission yang berstatus Configurable harus diperiksa berdasarkan pengaturan keluarga dan kebijakan modul terkait.

---

## 5. Finance Privacy Policy

Keuangan merupakan salah satu modul penting FamilyHub.

Untuk menjaga privasi, Owner memiliki kewenangan menentukan visibilitas informasi keuangan keluarga.

### 5.1 Finance Visibility

Owner dapat mengatur apakah:
- Seluruh anggota dapat melihat seluruh transaksi.
- Hanya Owner dan Admin yang dapat melihat seluruh transaksi.
- Akses transaksi diberikan berdasarkan kebijakan yang ditetapkan keluarga.

### 5.2 Transaction Permissions

Aturan transaksi:
1. Semua anggota dapat menambahkan transaksi.
2. Pengguna dapat mengubah transaksi yang dibuatnya sendiri.
3. Pengguna dapat menghapus transaksi yang dibuatnya sendiri.
4. Owner dapat mengelola seluruh transaksi.
5. Admin dapat mengelola transaksi sesuai kebijakan yang diberikan.
6. Member tidak dapat mengubah atau menghapus transaksi anggota lain.

### 5.3 Bill Permissions

Aturan tagihan:
- Owner memiliki akses penuh.
- Admin dapat mengelola tagihan.
- Member dapat melihat tagihan berdasarkan kebijakan privasi keluarga.
- Hak pembayaran atau konfirmasi pembayaran dapat diberikan sesuai kebutuhan modul.

### 5.4 Privacy Enforcement

Visibilitas keuangan harus diperiksa di backend.

Data transaksi tidak boleh dikirim ke frontend apabila pengguna tidak memiliki hak untuk melihatnya.

---

## 6. Family Membership Rules

FamilyHub mendukung satu akun yang menjadi anggota beberapa keluarga.

Contoh:

| User | Family | Role |
|---|---|---|
| User A | Family Alpha | Owner |
| User A | Family Beta | Member |
| User B | Family Alpha | Admin |
| User C | Family Alpha | Member |
| User C | Family Beta | Owner |

Ketentuan:
1. Setiap keanggotaan memiliki role masing-masing.
2. Role berlaku hanya pada workspace terkait.
3. Pengguna dapat berpindah workspace sesuai keanggotaan.
4. Pengguna tidak otomatis memperoleh akses ke workspace lain.
5. Pengguna yang keluar dari keluarga kehilangan akses terhadap data workspace tersebut, sesuai kebijakan retensi data.

Relasi keanggotaan mengikuti tabel `family_members` pada `DATABASE-DESIGN.md`.

---

## 7. Invitation and Member Management

### 7.1 Invitation Permissions

Hanya Owner dan Admin yang dapat mengundang anggota baru.

### 7.2 Invitation Rules

1. Setiap undangan harus memiliki token unik.
2. Token undangan harus memiliki masa berlaku.
3. Token disimpan dalam bentuk hash pada database.
4. Undangan hanya dapat digunakan sesuai status dan masa berlakunya.
5. Undangan yang telah digunakan tidak dapat digunakan kembali.
6. Undangan yang kedaluwarsa harus ditolak.
7. Pengguna yang menerima undangan harus melalui validasi akun dan keanggotaan.

### 7.3 Member Removal

- Owner dapat menghapus Admin dan Member.
- Admin dapat menghapus Member.
- Admin tidak dapat menghapus Owner atau Admin lainnya.
- Member tidak dapat menghapus anggota lain.
- Sistem harus memastikan setiap keluarga tetap memiliki minimal satu Owner.

---

## 8. Workspace Ownership Rules

Setiap keluarga wajib memiliki setidaknya satu Owner.

Ketentuan:
1. Pembuat workspace pertama menjadi Owner.
2. Owner dapat mentransfer kepemilikan kepada anggota lain melalui proses konfirmasi.
3. Owner lama dapat tetap menjadi Admin atau Member setelah transfer apabila tidak dikeluarkan.
4. Workspace tidak dapat kehilangan seluruh Owner.
5. Penghapusan workspace hanya dapat dilakukan oleh Owner.
6. Penghapusan workspace harus melalui konfirmasi dan mengikuti kebijakan penghapusan data.

---

## 9. Authorization Workflow

Setiap request yang mengakses data keluarga harus melalui proses otorisasi.

```mermaid
flowchart TD
    A["User Request"] --> B["Authentication Check"]
    B --> C{"Authenticated?"}
    C -->|No| D["Reject Request"]
    C -->|Yes| E["Load Family Context"]
    E --> F["Validate Membership"]
    F --> G{"Is Family Member?"}
    G -->|No| D
    G -->|Yes| H["Load User Role"]
    H --> I["Check Permission"]
    I --> J{"Authorized?"}
    J -->|No| D
    J -->|Yes| K["Validate Resource Ownership"]
    K --> L{"Resource Accessible?"}
    L -->|No| D
    L -->|Yes| M["Execute Action"]
```

### 9.1 Authorization Checks

Pemeriksaan backend meliputi:

- Authentication: identitas pengguna valid.
- Membership: pengguna terdaftar pada keluarga.
- Role: role pengguna sesuai.
- Permission: tindakan diizinkan.
- Resource Ownership: data yang diakses berada dalam cakupan kewenangan pengguna.

---

## 10. Proposed Laravel Authorization Structure

Rancangan struktur:

```text
app/
├── Models/
│   ├── User.php
│   ├── Family.php
│   └── FamilyMember.php
│
├── Policies/
│   ├── FamilyPolicy.php
│   ├── FinancePolicy.php
│   ├── BillPolicy.php
│   ├── TaskPolicy.php
│   ├── CalendarPolicy.php
│   ├── BoardPolicy.php
│   └── InventoryPolicy.php
│
├── Services/
│   └── Authorization/
│       └── FamilyAccessService.php
│
└── Http/
    └── Middleware/
        └── EnsureFamilyMembership.php
```

Struktur ini merupakan rancangan implementasi awal dan dapat disesuaikan ketika proses coding dimulai.

---

## 11. Security Requirements

Ketentuan keamanan:

1. Seluruh akses data keluarga wajib memvalidasi membership.
2. Semua permission harus diperiksa di backend.
3. Tidak boleh mengandalkan ID yang dikirim frontend tanpa validasi.
4. Pengguna tidak boleh mengubah role dirinya sendiri.
5. Pengguna tidak boleh mengakses resource milik keluarga lain.
6. Operasi sensitif harus memiliki validasi tambahan.
7. Perubahan role dan kepemilikan harus melalui proses yang terkontrol.
8. Informasi keuangan harus mengikuti pengaturan privasi.
9. Penghapusan data harus memperhatikan relasi dan kebijakan retensi.
10. Akses tidak sah harus menghasilkan penolakan yang sesuai.

---

## 12. Permission Decision Records

| ID | Decision | Status |
|---|---|---|
| RP-001 | Setiap keluarga memiliki minimal satu Owner | Accepted |
| RP-002 | Admin tidak dapat mengubah role pengguna | Accepted |
| RP-003 | Semua Member boleh menambahkan transaksi | Accepted |
| RP-004 | Visibilitas keuangan dapat diatur Owner | Accepted |
| RP-005 | Admin boleh menghapus Member | Accepted |
| RP-006 | Hanya Owner dan Admin dapat membuat pengumuman | Accepted |
| RP-007 | Owner dapat mentransfer kepemilikan | Accepted |
| RP-008 | Satu akun dapat bergabung dengan beberapa keluarga | Accepted |
| RP-009 | Member hanya dapat mengubah atau menghapus transaksi sendiri | Accepted |
| RP-010 | Semua akses data keluarga wajib divalidasi backend | Required |

---

## 13. Open Decisions

Hal-hal yang masih membutuhkan evaluasi:

| ID | Question | Status |
|---|---|---|
| ORP-001 | Apakah pengaturan privasi keuangan dapat berbeda per anggota? | Pending |
| ORP-002 | Apakah Member dapat mengonfirmasi pembayaran tagihan? | Pending |
| ORP-003 | Apakah Member dapat mengubah agenda yang dibuat anggota lain? | Pending |
| ORP-004 | Apakah izin Family Board dapat diatur per anggota? | Pending |
| ORP-005 | Bagaimana retensi data setelah pengguna keluar dari keluarga? | Pending |

Keputusan yang masih berstatus Pending tidak boleh dianggap sebagai fitur yang sudah ditetapkan.

---

## 14. Conclusion

FamilyHub menerapkan tiga role utama, yaitu Family Owner, Family Admin, dan Family Member.

Sistem otorisasi menggunakan pendekatan Role-Based Access Control yang dikombinasikan dengan validasi keanggotaan keluarga dan kepemilikan resource.

Setiap role memiliki hak akses yang sesuai dengan tanggung jawabnya.

Privasi keuangan, keamanan workspace, serta pemisahan data antar-keluarga menjadi aspek utama dalam rancangan permission FamilyHub.

Dokumen ini menjadi acuan implementasi autentikasi, otorisasi, middleware, dan policies pada tahap pengembangan aplikasi.

---

**Document End — FamilyHub Role & Permission Matrix v1.0**