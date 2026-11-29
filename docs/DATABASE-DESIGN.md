# FamilyHub – Database Design

**Document Version:** 1.0  
**Project:** FamilyHub  
**Phase:** Week 1 – Day 3  
**Status:** Initial Database Design  
**Database:** MySQL  
**Architecture:** Modular Monolith  

---

## 1. Overview

Dokumen ini menjelaskan rancangan awal database FamilyHub sebagai dasar pengembangan backend dan implementasi database menggunakan MySQL.

FamilyHub merupakan platform pengelolaan aktivitas dan kebutuhan rumah tangga dengan pendekatan multi-family. Setiap keluarga memiliki workspace tersendiri yang dapat diakses oleh anggota keluarga sesuai peran dan hak aksesnya.

Rancangan database disusun berdasarkan kebutuhan MVP yang telah didokumentasikan dalam PRD dan hasil validasi awal pengguna.

## 2. Database Design Objectives

Tujuan perancangan database:

1. Mendukung arsitektur multi-family.
2. Menjaga pemisahan data antar-workspace keluarga.
3. Mendukung seluruh modul MVP FamilyHub.
4. Menggunakan relasi data yang konsisten.
5. Meminimalkan duplikasi data.
6. Mendukung pengembangan fitur di masa mendatang.
7. Memastikan integritas dan keamanan data.

## 3. Database Naming Convention

Konvensi yang digunakan:

| Elemen | Convention | Contoh |
|---|---|---|
| Table | Plural, snake_case | `family_members` |
| Column | snake_case | `created_at` |
| Primary Key | `id` | `users.id` |
| Foreign Key | `{referenced_table_singular}_id` | `family_id` |
| Boolean | `is_` atau status | `is_active` |
| Timestamp | `created_at`, `updated_at` | Timestamp |
| Monetary | DECIMAL(15,2) | `amount` |

Seluruh tabel utama menggunakan primary key `id` dan timestamp `created_at` serta `updated_at`. Tabel tertentu dapat menggunakan `deleted_at` jika soft delete memang diperlukan.

## 4. Entity Identification

### 4.1 Foundation Module

| Entity | Purpose |
|---|---|
| `users` | Menyimpan akun dan profil pengguna |
| `families` | Menyimpan identitas workspace keluarga |
| `family_members` | Menghubungkan pengguna dengan keluarga beserta perannya |
| `family_invitations` | Mengelola undangan anggota keluarga |

### 4.2 Finance Module

| Entity | Purpose |
|---|---|
| `finance_categories` | Menyimpan kategori pemasukan dan pengeluaran |
| `transactions` | Menyimpan catatan pemasukan dan pengeluaran keluarga |

### 4.3 Bills Module

| Entity | Purpose |
|---|---|
| `bills` | Menyimpan informasi tagihan dan jadwal pembayaran |
| `bill_payments` | Mencatat riwayat pembayaran tagihan |

### 4.4 Family Coordination Module

| Entity | Purpose |
|---|---|
| `calendar_events` | Menyimpan jadwal dan kegiatan keluarga |
| `tasks` | Menyimpan tugas rumah tangga |
| `task_assignments` | Menghubungkan tugas dengan anggota yang bertanggung jawab |
| `board_posts` | Menyimpan pengumuman dan informasi keluarga |

### 4.5 Household Module

| Entity | Purpose |
|---|---|
| `inventory_items` | Menyimpan persediaan barang rumah tangga |
| `shopping_list_items` | Menyimpan daftar kebutuhan belanja |

### 4.6 Notification Module

| Entity | Purpose |
|---|---|
| `notifications` | Menyimpan notifikasi untuk anggota keluarga |

## 5. Table Structure

Atribut berikut merupakan rancangan awal. Tipe data dan batasan dapat disesuaikan saat implementasi migration.

### 5.1 Users

Menyimpan informasi akun pengguna.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(150) | UNIQUE, NOT NULL |
| password | VARCHAR(255) | NOT NULL |
| avatar | VARCHAR(255) | NULL |
| email_verified_at | TIMESTAMP | NULL |
| created_at | TIMESTAMP | NULL |
| updated_at | TIMESTAMP | NULL |

### 5.2 Families

Menyimpan informasi workspace keluarga.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| name | VARCHAR(100) | NOT NULL |
| description | TEXT | NULL |
| created_by | BIGINT UNSIGNED | FK → users.id |
| created_at | TIMESTAMP | NULL |
| updated_at | TIMESTAMP | NULL |

### 5.3 Family Members

Menyimpan keanggotaan pengguna dalam keluarga.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| family_id | BIGINT UNSIGNED | FK → families.id |
| user_id | BIGINT UNSIGNED | FK → users.id |
| role | VARCHAR(30) | NOT NULL |
| status | VARCHAR(20) | NOT NULL |
| joined_at | TIMESTAMP | NULL |
| created_at | TIMESTAMP | NULL |
| updated_at | TIMESTAMP | NULL |

Role awal: `owner`, `admin`, dan `member`.

Constraint: kombinasi `family_id` dan `user_id` harus UNIQUE agar satu pengguna tidak tercatat dua kali dalam keluarga yang sama.

### 5.4 Family Invitations

Mengelola undangan untuk bergabung ke workspace keluarga.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| family_id | BIGINT UNSIGNED | FK → families.id |
| invited_by | BIGINT UNSIGNED | FK → users.id |
| email | VARCHAR(150) | NOT NULL |
| token_hash | VARCHAR(255) | NOT NULL |
| status | VARCHAR(20) | NOT NULL |
| expires_at | TIMESTAMP | NOT NULL |
| accepted_at | TIMESTAMP | NULL |
| created_at | TIMESTAMP | NULL |
| updated_at | TIMESTAMP | NULL |

Token undangan disimpan dalam bentuk hash, bukan token asli.

### 5.5 Finance Categories

Menyimpan kategori transaksi keuangan.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| family_id | BIGINT UNSIGNED | FK → families.id |
| name | VARCHAR(100) | NOT NULL |
| type | VARCHAR(20) | NOT NULL |
| created_at | TIMESTAMP | NULL |
| updated_at | TIMESTAMP | NULL |

`type` membedakan kategori `income` dan `expense`.

### 5.6 Transactions

Menyimpan catatan pemasukan dan pengeluaran.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| family_id | BIGINT UNSIGNED | FK → families.id |
| category_id | BIGINT UNSIGNED | FK → finance_categories.id |
| created_by | BIGINT UNSIGNED | FK → users.id |
| type | VARCHAR(20) | NOT NULL |
| amount | DECIMAL(15,2) | NOT NULL |
| description | TEXT | NULL |
| transaction_date | DATE | NOT NULL |
| created_at | TIMESTAMP | NULL |
| updated_at | TIMESTAMP | NULL |

`type` menggunakan nilai `income` atau `expense`. Nilai `amount` harus lebih besar dari nol.

### 5.7 Bills

Menyimpan informasi tagihan keluarga.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| family_id | BIGINT UNSIGNED | FK → families.id |
| title | VARCHAR(150) | NOT NULL |
| amount | DECIMAL(15,2) | NOT NULL |
| due_date | DATE | NOT NULL |
| recurrence | VARCHAR(30) | NULL |
| status | VARCHAR(20) | NOT NULL |
| assigned_to | BIGINT UNSIGNED | FK → users.id, NULL |
| created_by | BIGINT UNSIGNED | FK → users.id |
| created_at | TIMESTAMP | NULL |
| updated_at | TIMESTAMP | NULL |

Status awal: `unpaid`, `paid`, dan `overdue`. Status `overdue` dapat ditentukan berdasarkan tanggal jatuh tempo dan status pembayaran.

### 5.8 Bill Payments

Menyimpan riwayat pembayaran tagihan.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| bill_id | BIGINT UNSIGNED | FK → bills.id |
| amount | DECIMAL(15,2) | NOT NULL |
| paid_at | TIMESTAMP | NOT NULL |
| paid_by | BIGINT UNSIGNED | FK → users.id |
| notes | TEXT | NULL |
| created_at | TIMESTAMP | NULL |
| updated_at | TIMESTAMP | NULL |

Pencatatan pembayaran dipisahkan dari data tagihan agar riwayat pembayaran dapat dipertahankan.

### 5.9 Calendar Events

Menyimpan jadwal kegiatan keluarga.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| family_id | BIGINT UNSIGNED | FK → families.id |
| created_by | BIGINT UNSIGNED | FK → users.id |
| title | VARCHAR(150) | NOT NULL |
| description | TEXT | NULL |
| start_at | DATETIME | NOT NULL |
| end_at | DATETIME | NULL |
| location | VARCHAR(255) | NULL |
| created_at | TIMESTAMP | NULL |
| updated_at | TIMESTAMP | NULL |

### 5.10 Tasks

Menyimpan tugas rumah tangga.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| family_id | BIGINT UNSIGNED | FK → families.id |
| created_by | BIGINT UNSIGNED | FK → users.id |
| title | VARCHAR(150) | NOT NULL |
| description | TEXT | NULL |
| due_date | DATETIME | NULL |
| status | VARCHAR(20) | NOT NULL |
| priority | VARCHAR(20) | NOT NULL |
| created_at | TIMESTAMP | NULL |
| updated_at | TIMESTAMP | NULL |

Status awal: `pending`, `in_progress`, dan `completed`.

### 5.11 Task Assignments

Menghubungkan tugas dengan anggota keluarga yang bertanggung jawab. Pemisahan ini memungkinkan satu tugas memiliki lebih dari satu penanggung jawab.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| task_id | BIGINT UNSIGNED | FK → tasks.id |
| user_id | BIGINT UNSIGNED | FK → users.id |
| assigned_at | TIMESTAMP | NULL |
| created_at | TIMESTAMP | NULL |
| updated_at | TIMESTAMP | NULL |

Kombinasi `task_id` dan `user_id` harus UNIQUE.

### 5.12 Board Posts

Menyimpan pengumuman dan informasi keluarga.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| family_id | BIGINT UNSIGNED | FK → families.id |
| user_id | BIGINT UNSIGNED | FK → users.id |
| title | VARCHAR(150) | NOT NULL |
| content | TEXT | NOT NULL |
| created_at | TIMESTAMP | NULL |
| updated_at | TIMESTAMP | NULL |

### 5.13 Inventory Items

Menyimpan persediaan kebutuhan rumah tangga.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| family_id | BIGINT UNSIGNED | FK → families.id |
| name | VARCHAR(150) | NOT NULL |
| quantity | DECIMAL(10,2) | NOT NULL |
| unit | VARCHAR(30) | NULL |
| minimum_quantity | DECIMAL(10,2) | NULL |
| updated_by | BIGINT UNSIGNED | FK → users.id, NULL |
| created_at | TIMESTAMP | NULL |
| updated_at | TIMESTAMP | NULL |

### 5.14 Shopping List Items

Menyimpan kebutuhan belanja keluarga.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| family_id | BIGINT UNSIGNED | FK → families.id |
| item_name | VARCHAR(150) | NOT NULL |
| quantity | DECIMAL(10,2) | NULL |
| unit | VARCHAR(30) | NULL |
| is_purchased | BOOLEAN | NOT NULL |
| created_by | BIGINT UNSIGNED | FK → users.id |
| created_at | TIMESTAMP | NULL |
| updated_at | TIMESTAMP | NULL |

### 5.15 Notifications

Menyimpan notifikasi untuk pengguna dalam suatu keluarga.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT UNSIGNED | PK |
| family_id | BIGINT UNSIGNED | FK → families.id |
| user_id | BIGINT UNSIGNED | FK → users.id |
| title | VARCHAR(150) | NOT NULL |
| message | TEXT | NOT NULL |
| type | VARCHAR(50) | NOT NULL |
| read_at | TIMESTAMP | NULL |
| created_at | TIMESTAMP | NULL |
| updated_at | TIMESTAMP | NULL |

Notifikasi in-app menjadi cakupan awal. Push notification dapat dikembangkan kemudian.

## 6. Entity Relationship Diagram (ERD)

Diagram berikut menggambarkan relasi utama antarentitas FamilyHub.

```mermaid
erDiagram
    USERS ||--o{ FAMILY_MEMBERS : joins
    FAMILIES ||--o{ FAMILY_MEMBERS : has
    FAMILIES ||--o{ FAMILY_INVITATIONS : sends
    USERS ||--o{ FAMILY_INVITATIONS : creates

    FAMILIES ||--o{ FINANCE_CATEGORIES : owns
    FAMILIES ||--o{ TRANSACTIONS : records
    FINANCE_CATEGORIES ||--o{ TRANSACTIONS : categorizes
    USERS ||--o{ TRANSACTIONS : creates

    FAMILIES ||--o{ BILLS : owns
    BILLS ||--o{ BILL_PAYMENTS : has
    USERS ||--o{ BILL_PAYMENTS : pays

    FAMILIES ||--o{ CALENDAR_EVENTS : schedules
    USERS ||--o{ CALENDAR_EVENTS : creates

    FAMILIES ||--o{ TASKS : owns
    TASKS ||--o{ TASK_ASSIGNMENTS : has
    USERS ||--o{ TASK_ASSIGNMENTS : assigned

    FAMILIES ||--o{ BOARD_POSTS : publishes
    USERS ||--o{ BOARD_POSTS : writes

    FAMILIES ||--o{ INVENTORY_ITEMS : owns
    FAMILIES ||--o{ SHOPPING_LIST_ITEMS : owns

    FAMILIES ||--o{ NOTIFICATIONS : contains
    USERS ||--o{ NOTIFICATIONS : receives
```

## 7. Multi-Family Data Isolation

FamilyHub menggunakan pendekatan multi-family. Karena itu, setiap data yang dimiliki keluarga harus memiliki relasi ke `families`.

Aturan utama:

1. Pengguna hanya dapat mengakses workspace keluarga tempat ia terdaftar sebagai anggota aktif.
2. Setiap operasi membaca, menambahkan, mengubah, dan menghapus data harus memeriksa keanggotaan serta hak akses.
3. Query data keluarga harus dibatasi berdasarkan `family_id` dari workspace yang sedang aktif.
4. Backend wajib melakukan validasi kepemilikan data, bukan hanya mengandalkan filter pada frontend.
5. Relasi antar-data harus memastikan bahwa data yang dihubungkan berasal dari keluarga yang sama.

Contoh konsep query:

```sql
SELECT *
FROM transactions
WHERE family_id = :active_family_id;
```

Contoh tersebut hanya ilustrasi. Implementasi sebenarnya harus mendapatkan `active_family_id` dari konteks workspace yang telah diverifikasi di backend, bukan mempercayai nilai yang dikirim pengguna tanpa pemeriksaan.

## 8. Database Integrity and Indexing

Aturan integritas:

- Seluruh primary key menggunakan `id`.
- Foreign key digunakan untuk menjaga konsistensi relasi.
- Kombinasi `family_id` dan `user_id` pada `family_members` harus UNIQUE.
- Kombinasi `task_id` dan `user_id` pada `task_assignments` harus UNIQUE.
- Nominal keuangan menggunakan `DECIMAL`, bukan FLOAT.
- Field wajib menggunakan `NOT NULL`.
- Penghapusan data harus mempertimbangkan relasi dan kebutuhan riwayat.

Index yang direncanakan:

| Table | Index |
|---|---|
| family_members | `family_id`, `user_id`, UNIQUE (`family_id`, `user_id`) |
| transactions | `family_id`, `transaction_date`, `category_id` |
| bills | `family_id`, `due_date`, `status` |
| calendar_events | `family_id`, `start_at` |
| tasks | `family_id`, `status`, `due_date` |
| notifications | `user_id`, `read_at`, `created_at` |
| inventory_items | `family_id`, `name` |

Index final perlu dievaluasi berdasarkan pola query dan volume data saat implementasi.

## 9. Security and Privacy Considerations

1. Password disimpan menggunakan mekanisme hashing yang aman.
2. Token undangan disimpan dalam bentuk hash.
3. Validasi akses dilakukan di backend.
4. Data keluarga tidak boleh dapat diakses melalui manipulasi ID.
5. Hak akses Owner, Admin, dan Member diterapkan melalui authorization policy.
6. Data transaksi dan informasi keluarga dilindungi berdasarkan aturan privasi yang akan ditetapkan.
7. Semua input harus divalidasi sebelum disimpan ke database.

## 10. Open Database Decisions

Beberapa hal masih perlu dikonfirmasi sebelum implementasi:

| ID | Decision | Status |
|---|---|---|
| DB-001 | Apakah pengguna dapat bergabung dengan beberapa keluarga? | Proposed: Yes |
| DB-002 | Apakah semua anggota boleh melihat transaksi keuangan? | Open |
| DB-003 | Apakah kategori keuangan dapat dibuat sendiri oleh keluarga? | Proposed: Yes |
| DB-004 | Apakah pembayaran tagihan mendukung pembayaran sebagian? | Open |
| DB-005 | Apakah tugas dapat memiliki lebih dari satu penanggung jawab? | Proposed: Yes |
| DB-006 | Apakah kalender mendukung kegiatan berulang? | Open |
| DB-007 | Apakah notifikasi in-app menjadi satu-satunya notifikasi MVP? | Proposed: Yes |

## 11. Implementation Notes

Rancangan ini akan menjadi acuan saat pengembangan database menggunakan Laravel Migration dan Eloquent ORM.

Urutan implementasi yang disarankan:

1. Foundation: users, families, family_members, family_invitations.
2. Finance: finance_categories, transactions.
3. Bills: bills, bill_payments.
4. Coordination: calendar_events, tasks, task_assignments, board_posts.
5. Household: inventory_items, shopping_list_items.
6. Notifications: notifications.

Relasi dan authorization harus diuji, khususnya untuk memastikan pengguna dari keluarga yang berbeda tidak dapat mengakses data satu sama lain.

## 12. Conclusion

Rancangan database FamilyHub disusun untuk mendukung kebutuhan MVP dan arsitektur multi-family. Struktur entitas dirancang agar setiap keluarga memiliki ruang data yang terisolasi, sementara pengguna dapat terhubung ke workspace keluarga melalui relasi keanggotaan.

Dokumen ini merupakan rancangan awal dan masih dapat mengalami penyesuaian sebelum implementasi database dilakukan.