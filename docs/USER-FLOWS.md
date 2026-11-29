# USER FLOWS — FAMILYHUB

**Project:** FamilyHub  
**Tagline:** One Family. One Space. Better Together.  
**Document Version:** 1.0  
**Status:** Initial User Flow Specification  
**Development Phase:** Week 1 — Day 4  

---

## 1. Overview

Dokumen ini menjelaskan alur interaksi pengguna (User Flows) pada aplikasi FamilyHub.

FamilyHub merupakan platform digital multi-family yang membantu keluarga mengelola aktivitas, keuangan, pembagian tugas, informasi, dan kebutuhan rumah tangga dalam satu tempat.

User Flow menggambarkan langkah-langkah yang dilakukan pengguna ketika menggunakan fitur aplikasi, termasuk keputusan sistem, validasi, dan kondisi ketika suatu proses berhasil atau gagal.

Dokumen ini menjadi acuan dalam perancangan UI/UX, implementasi frontend, backend, dan pengujian sistem.

## 2. User Roles

FamilyHub memiliki tiga jenis role utama:

| Role | Description |
|---|---|
| Family Owner | Pemilik workspace dengan hak akses tertinggi. |
| Family Admin | Pengelola operasional workspace berdasarkan permission. |
| Family Member | Anggota keluarga yang menggunakan fitur sesuai permission. |

Setiap pengguna memiliki akun individual dan dapat menjadi anggota dari beberapa workspace keluarga.

## 3. User Flow Overview

Alur utama aplikasi FamilyHub:

1. User Registration and Login.
2. Create Family Workspace.
3. Invite and Join Family.
4. Switch Family Workspace.
5. Manage Finance Transactions.
6. Manage Bills and Payments.
7. Manage Family Calendar.
8. Manage Tasks.
9. Manage Family Board.
10. Manage Inventory and Shopping List.
11. View Notifications.

### 3.1 Main Application Flow

```mermaid
flowchart TD
    A([Start]) --> B[Open FamilyHub]
    B --> C{Authenticated?}

    C -->|No| D[Login / Register]
    D --> E{Authentication Valid?}
    E -->|No| D
    E -->|Yes| F[Load User Account]

    C -->|Yes| F

    F --> G{Has Family Workspace?}

    G -->|No| H[Create Workspace or Accept Invitation]
    H --> I{Workspace Available?}
    I -->|No| H
    I -->|Yes| J[Select Active Workspace]

    G -->|Yes| J

    J --> K[Load Dashboard]
    K --> L[Select Feature]

    L --> M[Finance]
    L --> N[Bills]
    L --> O[Calendar]
    L --> P[Tasks]
    L --> Q[Family Board]
    L --> R[Inventory]
    L --> S[Notifications]

    M --> T[Validate Permission]
    N --> T
    O --> T
    P --> T
    Q --> T
    R --> T
    S --> T

    T --> U{Authorized?}
    U -->|No| V[Show Access Denied]
    U -->|Yes| W[Execute Requested Action]

    W --> X[Update Data]
    X --> Y[Refresh Dashboard / Feature]
    Y --> L
    V --> L
```

## 4. Authentication User Flow

### 4.1 Registration Flow

**Actor:** New User

**Goal:** Membuat akun FamilyHub.

```mermaid
flowchart TD
    A([Start]) --> B[Open Registration Page]
    B --> C[Enter Name, Email, Password]
    C --> D[Submit Registration]
    D --> E{Input Valid?}

    E -->|No| F[Show Validation Error]
    F --> C

    E -->|Yes| G{Email Already Registered?}
    G -->|Yes| H[Show Email Already Used]
    H --> C

    G -->|No| I[Create User Account]
    I --> J[Hash Password and Save User]
    J --> K[Open Login / Continue Session]
    K --> L([End])
```

**Expected Result:**
- Akun pengguna berhasil dibuat.
- Email tersimpan sebagai identitas unik.
- Password tersimpan dalam bentuk hash.
- Pengguna dapat melanjutkan ke proses login.

### 4.2 Login Flow

**Actor:** Registered User

**Goal:** Masuk ke aplikasi FamilyHub.

```mermaid
flowchart TD
    A([Start]) --> B[Open Login Page]
    B --> C[Enter Email and Password]
    C --> D[Submit Login]
    D --> E{Credentials Valid?}

    E -->|No| F[Show Login Error]
    F --> C

    E -->|Yes| G[Create Authenticated Session]
    G --> H{Has Family Workspace?}

    H -->|Yes| I[Select Workspace]
    H -->|No| J[Create or Join Family]

    I --> K[Open Dashboard]
    J --> K
    K --> L([End])
```

**Expected Result:**
- Pengguna berhasil masuk.
- Sistem memuat workspace yang tersedia.
- Pengguna diarahkan ke dashboard setelah memilih atau membuat workspace.

## 5. Family Workspace User Flow

### 5.1 Create Family Workspace

**Actor:** Authenticated User

**Goal:** Membuat workspace keluarga baru.

```mermaid
flowchart TD
    A([Start]) --> B[Open Family Workspace]
    B --> C[Select Create Family]
    C --> D[Enter Family Information]
    D --> E[Submit Form]
    E --> F{Data Valid?}

    F -->|No| G[Show Validation Error]
    G --> D

    F -->|Yes| H[Create Family Workspace]
    H --> I[Assign Creator as Owner]
    I --> J[Create Family Membership]
    J --> K[Open Family Dashboard]
    K --> L([End])
```

**Expected Result:**
- Workspace berhasil dibuat.
- Pembuat otomatis mendapatkan role Family Owner.
- Workspace siap digunakan untuk mengelola aktivitas keluarga.

### 5.2 Invite Family Member

**Actor:** Family Owner / Family Admin

**Goal:** Mengundang pengguna untuk bergabung ke workspace.

```mermaid
flowchart TD
    A([Start]) --> B[Open Family Settings]
    B --> C[Select Invite Member]
    C --> D[Enter Invitation Information]
    D --> E[Submit Invitation]
    E --> F{Has Invitation Permission?}

    F -->|No| G[Show Access Denied]
    F -->|Yes| H[Generate Unique Invitation Token]

    H --> I[Store Hashed Token and Expiration]
    I --> J[Share Invitation Link]
    J --> K[Invitee Opens Invitation]
    K --> L{Invitation Valid?}

    L -->|No| M[Show Invalid or Expired Invitation]
    L -->|Yes| N[Login or Register]
    N --> O{Already a Member?}

    O -->|Yes| P[Show Already Joined]
    O -->|No| Q[Accept Invitation]
    Q --> R[Create Family Membership]
    R --> S[Assign Default Member Role]
    S --> T[Open Family Workspace]
    T --> U([End])
```

**Expected Result:**
- Undangan hanya dapat dibuat oleh Owner atau Admin.
- Token memiliki masa berlaku dan hanya dapat digunakan sekali.
- Pengguna yang menerima undangan ditambahkan sebagai Member.
- Sistem mencegah keanggotaan ganda pada workspace yang sama.

### 5.3 Switch Family Workspace

**Actor:** User with Multiple Family Memberships

**Goal:** Berpindah dari satu workspace keluarga ke workspace lain.

```mermaid
flowchart TD
    A([Start]) --> B[Open Workspace Selector]
    B --> C[Display Available Workspaces]
    C --> D[Select Target Workspace]
    D --> E{Is Active Member?}

    E -->|No| F[Reject Workspace Access]
    E -->|Yes| G[Update Active Workspace Context]

    G --> H[Reload Workspace Data]
    H --> I[Open Selected Dashboard]
    I --> J([End])
    F --> J
```

**Expected Result:**
- Pengguna hanya dapat memilih workspace yang menjadi keanggotaannya.
- Dashboard menampilkan data workspace yang dipilih.
- Data workspace sebelumnya tidak tercampur dengan workspace aktif.

## 6. Finance Management User Flow

### 6.1 Add Finance Transaction

**Actor:** Authorized Family Member

**Goal:** Mencatat pemasukan atau pengeluaran keluarga.

```mermaid
flowchart TD
    A([Start]) --> B[Open Finance Module]
    B --> C[Select Add Transaction]
    C --> D[Choose Income or Expense]
    D --> E[Enter Amount, Category, Date and Description]
    E --> F[Submit Transaction]
    F --> G{Has Permission?}

    G -->|No| H[Show Access Denied]
    G -->|Yes| I{Transaction Data Valid?}

    I -->|No| J[Show Validation Error]
    J --> E

    I -->|Yes| K[Save Transaction]
    K --> L[Update Finance Summary]
    L --> M[Display Updated Transaction]
    M --> N([End])
```

**Expected Result:**
- Transaksi tersimpan pada workspace aktif.
- Sistem mencatat pengguna pembuat transaksi.
- Ringkasan pemasukan, pengeluaran, dan saldo diperbarui.

### 6.2 Edit or Delete Transaction

**Actor:** Transaction Owner / Authorized Owner or Admin

**Goal:** Mengubah atau menghapus transaksi.

```mermaid
flowchart TD
    A([Start]) --> B[Open Finance Module]
    B --> C[Select Transaction]
    C --> D[Choose Edit or Delete]
    D --> E[Check Transaction Ownership and Permission]

    E -->|Unauthorized| F[Show Access Denied]
    E -->|Authorized| G{Selected Action?}

    G -->|Edit| H[Update Transaction Information]
    H --> I[Validate Changes]
    I --> J{Valid?}
    J -->|No| H
    J -->|Yes| K[Save Changes]

    G -->|Delete| L[Show Confirmation]
    L --> M{Confirm Delete?}
    M -->|No| N[Cancel Action]
    M -->|Yes| O[Delete Transaction]

    K --> P[Update Finance Summary]
    O --> P
    P --> Q([End])
    F --> Q
    N --> Q
```

**Expected Result:**
- Pengguna hanya dapat mengelola transaksi sesuai permission.
- Transaksi yang diubah atau dihapus akan memengaruhi ringkasan keuangan.

## 7. Bills and Payments User Flow

### 7.1 Create Bill

**Actor:** Family Owner / Family Admin

**Goal:** Menambahkan tagihan keluarga.

```mermaid
flowchart TD
    A([Start]) --> B[Open Bills Module]
    B --> C[Select Add Bill]
    C --> D[Enter Bill Information]
    D --> E[Set Amount and Due Date]
    E --> F[Submit Bill]
    F --> G{Has Permission?}

    G -->|No| H[Show Access Denied]
    G -->|Yes| I{Data Valid?}

    I -->|No| J[Show Validation Error]
    J --> D

    I -->|Yes| K[Save Bill]
    K --> L[Set Status to Unpaid]
    L --> M[Display Bill]
    M --> N([End])
```

### 7.2 Confirm Bill Payment

**Actor:** Authorized User

**Goal:** Memperbarui status tagihan setelah pembayaran dilakukan.

```mermaid
flowchart TD
    A([Start]) --> B[Open Bills Module]
    B --> C[Select Unpaid Bill]
    C --> D[Select Confirm Payment]
    D --> E{Has Payment Permission?}

    E -->|No| F[Show Access Denied]
    E -->|Yes| G[Show Payment Confirmation]

    G --> H{Payment Confirmed?}
    H -->|No| I[Cancel Action]
    H -->|Yes| J[Record Payment Information]

    J --> K[Update Bill Status]
    K --> L[Set Status to Paid]
    L --> M[Update Bill Summary]
    M --> N([End])

    F --> N
    I --> N
```

**Expected Result:**
- Sistem mencatat pembayaran sesuai mekanisme yang ditetapkan.
- Status tagihan diperbarui menjadi Paid.
- Riwayat pembayaran dapat ditelusuri.

## 8. Calendar Management User Flow

**Actor:** Authorized Family Member

**Goal:** Membuat dan mengelola agenda keluarga.

```mermaid
flowchart TD
    A([Start]) --> B[Open Calendar Module]
    B --> C[Select Add Event]
    C --> D[Enter Event Information]
    D --> E[Set Date and Time]
    E --> F[Submit Event]
    F --> G{Has Permission?}

    G -->|No| H[Show Access Denied]
    G -->|Yes| I{Event Data Valid?}

    I -->|No| J[Show Validation Error]
    J --> D

    I -->|Yes| K[Save Calendar Event]
    K --> L[Display Event on Calendar]
    L --> M([End])

    H --> M
```

**Expected Result:**
- Agenda tersimpan pada workspace aktif.
- Agenda ditampilkan berdasarkan tanggal.
- Pengubahan dan penghapusan mengikuti hak akses pengguna.

## 9. Task Management User Flow

### 9.1 Create and Assign Task

**Actor:** Authorized Family Member

**Goal:** Membuat tugas dan menentukan anggota yang bertanggung jawab.

```mermaid
flowchart TD
    A([Start]) --> B[Open Tasks Module]
    B --> C[Select Add Task]
    C --> D[Enter Task Information]
    D --> E[Select Assignee]
    E --> F[Set Due Date]
    F --> G[Submit Task]
    G --> H{Assignee is Active Member?}

    H -->|No| I[Show Invalid Assignee]
    I --> E

    H -->|Yes| J{Has Permission?}
    J -->|No| K[Show Access Denied]
    J -->|Yes| L[Save Task and Assignment]

    L --> M[Set Status to Pending]
    M --> N[Create Notification]
    N --> O[Display Task]
    O --> P([End])
    K --> P
```

### 9.2 Complete Task

**Actor:** Assigned Family Member

**Goal:** Menandai tugas sebagai selesai.

```mermaid
flowchart TD
    A([Start]) --> B[Open My Tasks]
    B --> C[Select Assigned Task]
    C --> D[Select Mark as Complete]
    D --> E{Authorized to Complete?}

    E -->|No| F[Show Access Denied]
    E -->|Yes| G[Update Task Status]

    G --> H[Set Status to Completed]
    H --> I[Record Completion Time]
    I --> J[Update Task Display]
    J --> K([End])

    F --> K
```

**Expected Result:**
- Tugas tersimpan dan terhubung dengan penanggung jawab.
- Status berubah sesuai tindakan pengguna.
- Sistem mencatat waktu penyelesaian.

## 10. Family Board User Flow

**Actor:** Family Owner / Family Admin

**Goal:** Membagikan pengumuman kepada anggota keluarga.

```mermaid
flowchart TD
    A([Start]) --> B[Open Family Board]
    B --> C[Select Create Announcement]
    C --> D[Enter Title and Content]
    D --> E[Submit Announcement]
    E --> F{Has Permission?}

    F -->|No| G[Show Access Denied]
    F -->|Yes| H{Content Valid?}

    H -->|No| I[Show Validation Error]
    I --> D

    H -->|Yes| J[Publish Announcement]
    J --> K[Display on Family Board]
    K --> L[Notify Relevant Members]
    L --> M([End])

    G --> M
```

**Expected Result:**
- Pengumuman berhasil diterbitkan.
- Pengumuman dapat dibaca anggota workspace.
- Sistem menjaga privasi informasi antar-keluarga.

## 11. Inventory and Shopping List User Flow

### 11.1 Manage Inventory

**Actor:** Authorized Family Member

**Goal:** Memantau dan memperbarui persediaan barang rumah tangga.

```mermaid
flowchart TD
    A([Start]) --> B[Open Inventory Module]
    B --> C{Choose Action}

    C -->|Add Item| D[Enter Item Information]
    C -->|Update Quantity| E[Select Existing Item]
    C -->|Delete Item| F[Select Item to Delete]

    D --> G[Validate Permission and Data]
    E --> G
    F --> G

    G --> H{Authorized and Valid?}
    H -->|No| I[Show Error]
    H -->|Yes| J{Selected Action?}

    J -->|Add| K[Save New Inventory Item]
    J -->|Update| L[Update Item Quantity]
    J -->|Delete| M[Confirm and Delete Item]

    K --> N[Refresh Inventory]
    L --> N
    M --> N
    N --> O([End])
    I --> O
```

### 11.2 Manage Shopping List

**Actor:** Family Member

**Goal:** Membuat dan memperbarui daftar belanja keluarga.

```mermaid
flowchart TD
    A([Start]) --> B[Open Shopping List]
    B --> C[Select Add Item]
    C --> D[Enter Item Name and Quantity]
    D --> E[Submit Item]
    E --> F{Data Valid?}

    F -->|No| G[Show Validation Error]
    G --> D

    F -->|Yes| H[Save Shopping List Item]
    H --> I[Display Shopping List]
    I --> J{Item Purchased?}

    J -->|No| I
    J -->|Yes| K[Mark Item as Purchased]
    K --> L[Update Item Status]
    L --> M([End])
```

## 12. Notification User Flow

**Actor:** Authenticated User

**Goal:** Melihat dan mengelola notifikasi pribadi.

```mermaid
flowchart TD
    A([Start]) --> B[Open Notification Center]
    B --> C[Load User Notifications]
    C --> D[Display Notification List]
    D --> E[Select Notification]
    E --> F{Notification Belongs to User?}

    F -->|No| G[Reject Access]
    F -->|Yes| H[Display Notification Detail]

    H --> I{Mark as Read?}
    I -->|Yes| J[Update Read Status]
    I -->|No| K[Keep Current Status]

    J --> L[Refresh Notification List]
    K --> L
    L --> M([End])
    G --> M
```

**Expected Result:**
- Pengguna hanya melihat notifikasi miliknya.
- Status notifikasi dapat diperbarui menjadi telah dibaca.
- Notifikasi tidak memberikan akses terhadap data yang tidak diizinkan.

## 13. Common Error and Exception Flows

Setiap modul harus menangani kondisi kesalahan secara konsisten.

| Condition | Expected System Response |
|---|---|
| User is not authenticated | Redirect to login page. |
| User has no permission | Display access denied message. |
| Invalid form data | Display validation errors. |
| Workspace does not exist | Display workspace not found. |
| User is not a family member | Reject access to workspace data. |
| Invitation is expired | Display expired invitation message. |
| Invitation has already been used | Reject invitation acceptance. |
| Requested record does not exist | Display data not found. |
| Database operation fails | Display a safe error message and preserve data consistency. |
| Network or server error | Display an appropriate retry message when applicable. |

Error responses must not expose sensitive technical information such as database credentials, internal server paths, or stack traces.

## 14. Navigation Structure

Struktur navigasi utama FamilyHub:

```text
FamilyHub
│
├── Authentication
│   ├── Login
│   └── Register
│
├── Family Workspace
│   ├── Workspace Selector
│   ├── Create Workspace
│   ├── Family Settings
│   ├── Member Management
│   └── Invitation Management
│
└── Dashboard
    ├── Finance
    │   ├── Transaction List
    │   ├── Add Transaction
    │   └── Transaction Details
    │
    ├── Bills
    │   ├── Bill List
    │   ├── Add Bill
    │   └── Payment Details
    │
    ├── Calendar
    │   ├── Calendar View
    │   └── Event Details
    │
    ├── Tasks
    │   ├── Task List
    │   ├── Add Task
    │   └── Task Details
    │
    ├── Family Board
    │   ├── Announcement List
    │   └── Announcement Details
    │
    ├── Inventory
    │   ├── Inventory List
    │   └── Shopping List
    │
    └── Notifications
        └── Notification List
```

## 15. User Flow Design Principles

Seluruh user flow harus mengikuti prinsip berikut:

1. **Clarity:** Setiap langkah harus mudah dipahami.
2. **Consistency:** Pola interaksi antarfitur harus konsisten.
3. **Accessibility:** Antarmuka harus dapat digunakan oleh berbagai kelompok usia.
4. **Feedback:** Sistem harus memberikan respons setelah pengguna melakukan tindakan.
5. **Error Prevention:** Sistem harus mencegah kesalahan input dan tindakan yang tidak diizinkan.
6. **Data Privacy:** Pengguna hanya dapat mengakses data sesuai keanggotaan dan permission.
7. **Efficiency:** Alur harus meminimalkan langkah yang tidak diperlukan.
8. **Confirmation:** Tindakan penting seperti penghapusan data harus meminta konfirmasi.

## 16. Relationship with Other Documents

| Document | Relationship |
|---|---|
| PRD.md | Menentukan kebutuhan produk dan fitur. |
| UX-SPEC.md | Menentukan spesifikasi pengalaman pengguna. |
| DESIGN-SYS.md | Menentukan standar visual antarmuka. |
| INTERACTION.md | Menentukan detail interaksi komponen. |
| ACCEPTANCE.md | Menentukan kriteria penerimaan fitur. |
| SYSTEM-ARCHITECTURE.md | Menentukan struktur arsitektur aplikasi. |
| ROLE-PERMISSIONS.md | Menentukan hak akses pengguna. |
| BUSINESS-RULES.md | Menentukan aturan bisnis setiap fitur. |
| DATABASE-DESIGN.md | Menentukan struktur penyimpanan data. |

## 17. Open Decisions

Beberapa alur masih membutuhkan penyempurnaan:

| ID | Decision | Status |
|---|---|---|
| UF-001 | Apakah registrasi membutuhkan verifikasi email? | Pending |
| UF-002 | Apakah pengguna dapat menerima beberapa undangan untuk keluarga yang sama? | Pending |
| UF-003 | Bagaimana proses transfer ownership workspace? | Pending |
| UF-004 | Apakah pembayaran sebagian tersedia pada MVP? | Pending |
| UF-005 | Apakah agenda berulang tersedia pada MVP? | Pending |
| UF-006 | Apakah notifikasi memiliki halaman pengaturan preferensi? | Pending |
| UF-007 | Apakah pengguna dapat mengubah tugas yang telah selesai menjadi pending kembali? | Pending |

Keputusan tersebut perlu diselaraskan dengan PRD, Business Rules, dan Technical Decisions sebelum implementasi fitur terkait.

## 18. Conclusion

Dokumen User Flows FamilyHub mendefinisikan alur interaksi utama pengguna pada seluruh modul aplikasi.

Dengan adanya dokumentasi ini, proses pengembangan dapat mengikuti alur yang lebih terstruktur, mulai dari autentikasi, pengelolaan workspace, hingga aktivitas keuangan dan kebutuhan rumah tangga.

User Flows menjadi acuan dalam penyusunan desain antarmuka, implementasi fitur, dan pengujian pengalaman pengguna.

---

**Document End — FamilyHub User Flows v1.0**