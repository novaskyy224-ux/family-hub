# Week 2 — Day 5 Report
## Eloquent Models & Relationships

**Project:** FamilyHub  
**Week:** 2  
**Day:** 5  
**Focus:** Implementasi Eloquent Models dan Relationships  
**Status:** Completed

---

## 1. Objectives

Mengimplementasikan Eloquent Models untuk merepresentasikan struktur database FamilyHub serta membangun relasi antar-model menggunakan Laravel Eloquent ORM.

## 2. Implementation

### Models

Berhasil dibuat tujuh model baru dan memperbarui satu model yang sudah tersedia.

| Model | Keterangan |
|---|---|
| User | Diperbarui dengan relasi keluarga dan keuangan |
| Family | Model keluarga |
| FamilyMember | Model keanggotaan keluarga |
| FamilyInvitation | Model undangan keluarga |
| FinanceCategory | Kategori transaksi keuangan |
| Transaction | Transaksi pemasukan dan pengeluaran |
| Bill | Tagihan keluarga |
| BillPayment | Riwayat pembayaran tagihan |

### Fillable Attributes

Setiap model menggunakan `#[Fillable]` untuk mendefinisikan atribut yang diperbolehkan dalam mass assignment.

### Attribute Casting

Casting diterapkan sesuai kebutuhan:

- Nominal keuangan: `decimal:2`.
- Tanggal transaksi: `date`.
- Tanggal jatuh tempo: `date`.
- Waktu pembayaran: `datetime`.
- Waktu bergabung dan masa berlaku undangan: `datetime`.
- Password: `hashed` melalui model User.

## 3. Relationships

Berhasil mengimplementasikan dan memeriksa 30 definisi relasi Eloquent.

| Relationship Type | Jumlah |
|---|---:|
| BelongsTo | 14 |
| HasMany | 14 |
| BelongsToMany | 2 |
| **Total** | **30** |

Relasi mencakup:

- User dan Family.
- Family dan FamilyMember.
- Family dan FamilyInvitation.
- Family dan FinanceCategory.
- Family dan Transaction.
- Family dan Bill.
- Bill dan BillPayment.
- User dan aktivitas transaksi maupun pembayaran.

Relasi many-to-many menggunakan tabel pivot `family_members`, termasuk atribut `role`, `status`, dan `joined_at`.

## 4. Validation and Testing

Pemeriksaan yang telah dilakukan:

| Validation | Result |
|---|---|
| PHP syntax check untuk 8 model | Passed |
| Tinker relationship verification | 30/30 passed |
| `git diff --check` | Passed |
| Laravel automated tests | 2 passed |
| Git working tree | Clean |

Pengujian relasi melalui Tinker memverifikasi tipe relasi dan model tujuan tanpa melakukan perubahan data database.

Automated tests yang dijalankan masih merupakan dua test bawaan Laravel.

## 5. Security Considerations

Beberapa pertimbangan keamanan yang menjadi dasar implementasi berikutnya:

- Mass assignment dibatasi melalui `#[Fillable]`.
- Password menggunakan hashing melalui cast `hashed`.
- Token undangan disimpan dalam bentuk hash melalui atribut `token_hash`.
- Relasi keluarga tidak otomatis memberikan hak akses.
- Validasi keanggotaan, kepemilikan data, dan role harus diterapkan melalui authorization dan policies.
- Atribut seperti `family_id`, `created_by`, dan `paid_by` harus ditentukan atau diverifikasi di sisi server, bukan dipercaya langsung dari input pengguna.

## 6. Git Progress

**Repository:** `family-hub-app`

**Commit:**

`ed972ec feat: add Eloquent models and relationships`

Source code berhasil di-push ke branch `main`.

Working tree dalam kondisi clean.

## 7. Deliverables

- [x] FinanceCategory model
- [x] Transaction model
- [x] Bill model
- [x] BillPayment model
- [x] Family model
- [x] FamilyMember model
- [x] FamilyInvitation model
- [x] User model relationships
- [x] Eloquent relationship verification
- [x] PHP syntax validation
- [x] Laravel automated tests
- [x] Source code commit and push

## 8. Conclusion

Week 2 Day 5 berhasil diselesaikan. FamilyHub kini memiliki fondasi Eloquent Models dan relasi antar-model untuk kebutuhan keluarga, keanggotaan, undangan, transaksi keuangan, serta tagihan.

Implementasi ini menjadi dasar untuk pengembangan business logic, authorization, dan fitur aplikasi pada tahap berikutnya.

**Next Step:** Melanjutkan pengembangan business logic dan authorization FamilyHub sesuai urutan roadmap pengembangan.git status