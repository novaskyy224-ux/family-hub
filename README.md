# FamilyHub

**One Family. One Space. Better Together.**

FamilyHub adalah platform manajemen keluarga berbasis web yang dirancang untuk membantu anggota keluarga mengelola aktivitas, keuangan, tanggung jawab, informasi, dan kebutuhan rumah tangga dalam satu ruang digital yang terintegrasi.

FamilyHub dikembangkan dengan konsep **Multi-Family Platform**, sehingga setiap keluarga memiliki ruang kerja (*family workspace*) tersendiri dengan akun anggota, pengaturan, dan data yang terpisah.

---

## 1. Project Overview

### Background

Dalam kehidupan sehari-hari, keluarga sering menghadapi berbagai kendala dalam mengatur aktivitas rumah tangga. Informasi jadwal tersebar di berbagai percakapan, pengeluaran tidak tercatat secara teratur, pembagian tugas belum terorganisasi, dan pembayaran tagihan terkadang terlupakan.

Penggunaan berbagai aplikasi atau media komunikasi secara terpisah juga membuat anggota keluarga kesulitan memperoleh informasi yang sama.

FamilyHub hadir sebagai solusi digital untuk menyatukan kebutuhan manajemen keluarga dalam satu platform yang mudah digunakan, terorganisasi, dan dapat diakses oleh seluruh anggota keluarga sesuai hak aksesnya.

### Vision

Menjadi platform digital yang membantu keluarga membangun kehidupan rumah tangga yang lebih terorganisasi, transparan, dan terkoordinasi melalui pengelolaan informasi dalam satu tempat.

### Mission

- Mempermudah koordinasi jadwal dan aktivitas keluarga.
- Membantu keluarga mengelola pembagian tugas rumah tangga.
- Menyediakan pencatatan pemasukan dan pengeluaran keluarga.
- Membantu mengingatkan pembayaran tagihan.
- Menyediakan pusat informasi dan pengumuman keluarga.
- Membantu memantau persediaan kebutuhan rumah tangga.

---

## 2. Project Goals

Tujuan utama pengembangan FamilyHub adalah:

1. Mengintegrasikan pengelolaan aktivitas keluarga dalam satu platform.
2. Mempermudah komunikasi dan koordinasi antaranggota keluarga.
3. Meningkatkan keteraturan pencatatan keuangan rumah tangga.
4. Membantu pembagian tanggung jawab secara lebih terstruktur.
5. Mengurangi risiko keterlambatan pembayaran tagihan.
6. Menyediakan informasi keluarga yang mudah ditemukan dan dikelola.

---

## 3. Target Users

FamilyHub ditujukan untuk keluarga dengan sekitar 3–6 anggota yang ingin mengelola aktivitas rumah tangga secara digital.

Setiap anggota keluarga dapat memiliki akun masing-masing.

### User Roles

| Role | Description |
|---|---|
| Family Owner | Membuat workspace keluarga dan memiliki kewenangan utama dalam pengelolaannya. |
| Family Admin | Membantu Owner mengelola operasional dan anggota keluarga sesuai izin yang diberikan. |
| Family Member | Mengakses informasi dan menggunakan fitur keluarga sesuai hak aksesnya. |

Setiap keluarga memiliki workspace privat. Data satu keluarga tidak boleh dapat diakses oleh anggota keluarga lain tanpa otorisasi.

---

## 4. Core Features (MVP)

FamilyHub versi pertama berfokus pada fitur-fitur utama berikut.

| Module | Description |
|---|---|
| Authentication | Registrasi, login, logout, profil, dan pemulihan kata sandi. |
| Family Management | Membuat keluarga, bergabung menggunakan kode undangan, dan mengelola anggota. |
| Dashboard | Ringkasan aktivitas, tugas, keuangan, tagihan, pengumuman, dan persediaan. |
| Family Calendar | Mengatur jadwal dan kegiatan keluarga. |
| Task Management | Membuat, membagikan, dan memantau tugas anggota keluarga. |
| Family Finance | Mencatat pemasukan, pengeluaran, dan ringkasan keuangan. |
| Bill Management | Mencatat tagihan, nominal, tenggat pembayaran, dan statusnya. |
| Family Board | Membagikan pengumuman dan informasi penting keluarga. |
| Home Inventory | Memantau persediaan barang dan membuat daftar belanja. |
| Notifications | Menampilkan pemberitahuan terkait aktivitas keluarga. |

### Future Development

Fitur berikut belum termasuk dalam MVP dan dapat dipertimbangkan untuk pengembangan selanjutnya:

- Aplikasi mobile berbasis Flutter.
- Push notifications.
- Integrasi Google Calendar.
- Integrasi perbankan.
- Pembayaran tagihan otomatis.
- Chat keluarga.
- Rekomendasi dan analisis berbasis AI.
- Pemindaian barcode untuk inventaris.

---

## 5. Technology Stack

Teknologi yang direncanakan untuk pengembangan FamilyHub:

| Category | Technology |
|---|---|
| Backend | Laravel |
| Programming Language | PHP |
| Database | MySQL |
| Frontend | Laravel Blade |
| CSS Framework | Tailwind CSS |
| JavaScript | JavaScript / Alpine.js |
| API | REST API |
| API Authentication | Laravel Sanctum (untuk kebutuhan API) |
| Local Development | Laragon |
| Version Control | Git |
| Repository | GitHub |
| Future Mobile | Flutter |

**Architecture:** Modular Monolith.

Pendekatan ini dipilih agar pengembangan aplikasi tetap terstruktur dalam satu codebase, tetapi setiap modul memiliki tanggung jawab yang jelas.

Teknologi dan implementasi dapat disesuaikan berdasarkan hasil validasi dan kebutuhan teknis selama pengembangan.

---

## 6. System Architecture Overview

FamilyHub menggunakan pendekatan Multi-Family Platform.

Konsep utamanya adalah setiap pengguna memiliki akun individual dan dapat menjadi anggota satu atau lebih workspace keluarga sesuai kebijakan aplikasi.

Gambaran hubungan sistem:

```text
FamilyHub Platform
│
├── Authentication
│   ├── Register
│   ├── Login
│   └── User Profile
│
├── Family Workspace A
│   ├── Owner
│   ├── Admin
│   ├── Members
│   ├── Calendar
│   ├── Tasks
│   ├── Finance
│   ├── Bills
│   ├── Family Board
│   └── Inventory
│
├── Family Workspace B
│   ├── Owner
│   ├── Admin
│   ├── Members
│   └── Family Data
│
└── Shared Platform Services
    ├── Notifications
    ├── Authentication
    └── Authorization
```

**Important:** Isolasi data antar-workspace merupakan aturan utama sistem. Setiap operasi data harus memeriksa keanggotaan dan hak akses pengguna di sisi server.

---

## 7. Project Documentation

FamilyHub memiliki enam dokumen spesifikasi utama yang menjadi pedoman selama proses perencanaan, desain, implementasi, dan pengujian.

| Document | Description |
|---|---|
| [PRD.md](./docs/PRD.md) | Product Requirements Document |
| [UX-SPEC.md](./docs/UX-SPEC.md) | User Experience Specification |
| [DESIGN-SYS.md](./docs/DESIGN-SYS.md) | Design System |
| [INTERACTION.md](./docs/INTERACTION.md) | Interaction Specification |
| [ACCEPTANCE.md](./docs/ACCEPTANCE.md) | Acceptance Criteria |
| [AGENTS.md](./AGENTS.md) | AI Agent Guidelines |

Dokumen-dokumen tersebut saling berkaitan dan menjadi sumber acuan utama. Perubahan kebutuhan atau keputusan produk harus diperbarui pada dokumen yang relevan.

---

## 8. UI/UX Design Direction

FamilyHub mengusung konsep desain:

**Modern, Minimalist, Professional, and User-Friendly.**

Antarmuka dirancang agar mudah digunakan oleh seluruh anggota keluarga, termasuk pengguna yang tidak terbiasa menggunakan aplikasi digital.

### Visual Identity

| Element | Value |
|---|---|
| Deep Navy | `#172554` |
| Primary Blue | `#2563EB` |
| Light Blue | `#EFF6FF` |
| White | `#FFFFFF` |
| Slate | `#64748B` |
| Green | `#16A34A` |
| Amber | `#F59E0B` |
| Red | `#DC2626` |

### Typography

- Primary Font: Inter
- Alternative Font: Plus Jakarta Sans

### UX Principles

- Simplicity
- Consistency
- Visibility
- Accessibility
- Error Prevention
- Privacy
- Responsive Design

---

## 9. Development Roadmap

Pengembangan FamilyHub direncanakan melalui beberapa fase.

| Phase | Focus | Main Activities |
|---|---|---|
| Phase 1 | Foundation | Setup Laravel, database, authentication, family workspace, roles, invitations, dan data isolation. |
| Phase 2 | Core Activities | Dashboard, calendar, task management, dan Family Board. |
| Phase 3 | Household Management | Finance, bills, inventory, dan shopping lists. |
| Phase 4 | Quality & Notifications | In-app notifications, testing, responsive design, security, dan validasi. |
| Phase 5 | Pilot Deployment | Deployment, onboarding, user testing, feedback, dan perbaikan. |

Roadmap ini merupakan rencana awal dan dapat berubah berdasarkan hasil validasi pengguna serta evaluasi teknis.

---

## 10. Security & Privacy

Keamanan dan privasi merupakan bagian penting dari FamilyHub.

Prinsip keamanan yang diterapkan:

- Password disimpan menggunakan hashing.
- Validasi input dilakukan di sisi server.
- Penggunaan CSRF protection.
- Pembatasan akses berdasarkan role dan membership.
- Isolasi data antar-family workspace.
- Perlindungan terhadap SQL Injection dan IDOR.
- Penggunaan HTTPS pada deployment.
- Informasi sensitif tidak disimpan dalam repository.
- Backup database secara berkala.
- Pengelolaan konfigurasi melalui environment variables.

Informasi keuangan dan aktivitas privat harus mengikuti pengaturan hak akses yang ditentukan.

---

## 11. Project Status

**Current Version:** 1.0  
**Current Stage:** Product Documentation & Planning  
**Development Status:** Pre-Development

| Activity | Status |
|---|---|
| Product Concept | Completed |
| Product Requirements | Drafted |
| UX Specification | Drafted |
| Design System Specification | Drafted |
| Interaction Specification | Drafted |
| Acceptance Criteria | Drafted |
| AI Agent Guidelines | Drafted |
| Product Validation | Pending |
| Technical Planning | Pending |
| UI Implementation | Not Started |
| Backend Implementation | Not Started |
| Database Implementation | Not Started |
| Testing | Not Started |
| Deployment | Not Started |

Status dokumen *Drafted* berarti spesifikasi awal sudah disusun, tetapi masih dapat mengalami revisi setelah validasi dan perencanaan teknis.

---

## 12. Development Principles

Selama pengembangan FamilyHub, prinsip berikut harus dijaga:

1. **Documentation First** — Setiap implementasi harus mengacu pada dokumentasi proyek.
2. **MVP First** — Prioritaskan kebutuhan inti sebelum menambahkan fitur lanjutan.
3. **Security First** — Setiap modul harus mempertimbangkan keamanan dan privasi.
4. **User-Centered Design** — Keputusan desain harus mempertimbangkan kebutuhan dan kemudahan pengguna.
5. **Modular Development** — Setiap fitur dikembangkan dengan struktur yang terorganisasi.
6. **Test Before Release** — Fitur harus melewati pengujian sebelum dianggap selesai.
7. **Incremental Progress** — Pengembangan dilakukan secara bertahap dan perubahan dicatat melalui Git.

---

## 13. Getting Started

Pada tahap dokumentasi, repository ini belum memerlukan instalasi dependency atau konfigurasi aplikasi.

Untuk memulai proses pengembangan:

1. Baca `PRD.md` untuk memahami tujuan dan ruang lingkup produk.
2. Pelajari `UX-SPEC.md` untuk memahami pengalaman pengguna.
3. Pelajari `DESIGN-SYS.md` dan `INTERACTION.md` untuk memahami standar antarmuka.
4. Gunakan `ACCEPTANCE.md` sebagai acuan pengujian.
5. Ikuti `AGENTS.md` ketika menggunakan AI coding agent.

Petunjuk instalasi dan konfigurasi teknis akan ditambahkan setelah fondasi implementasi Laravel disiapkan.

---

## 14. License

Dianda Naufal Rahmanda

---

**FamilyHub — One Family. One Space. Better Together.**

*Building a more organized family life, one step at a time.*