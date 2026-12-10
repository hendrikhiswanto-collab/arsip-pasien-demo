# Arsip Pasien Rehabonesia — DEMO (data fiktif)

**Demo live:** https://hendrikhiswanto-collab.github.io/arsip-pasien-demo/

> ⚠️ Semua data di repo ini **fiktif** (nama karangan, No HP `0812-0000-xxxx`, alamat "fiktif").
> Tidak ada data pasien nyata. Aplikasi asli berjalan di Google Apps Script dan hanya bisa dibuka oleh akun klinik.

## Masalah yang diselesaikan
Arsip pasien klinik selama ini berupa map kertas dan file Excel per bulan. Mencari riwayat satu pasien berarti membuka banyak file.
Aplikasi ini menggantikan map kertas: **1 pasien = 1 map digital (No RM)** berisi semua kunjungannya.

## Fitur inti (Langkah 6)
**Cari pasien → buka map → lihat riwayat kunjungan.**
Ketik nama, No RM, atau 4 digit No HP. Hasil diurutkan dari kunjungan terakhir.

Fitur pendukung di demo: tambah kunjungan, pasien baru, kontrol berikutnya (tab Jadwal), izin promo (CRM).

## Cara mencoba
1. Buka link demo (tanpa login, bisa di HP).
2. Ketik `dewi`, `dedi kusuma` (contoh nama kembar bertanda PERLU CEK), atau `0000` di kolom cari.
3. Ketuk nama pasien untuk membuka map dan riwayatnya.
4. Tambah kunjungan, isi "Kontrol berikutnya", lalu cek tab **Jadwal**.
5. Tautan langsung: [`?q=dedi kusuma`](https://hendrikhiswanto-collab.github.io/arsip-pasien-demo/?q=dedi%20kusuma) (hasil cari), [`?rm=DEMO-030#riwayat`](https://hendrikhiswanto-collab.github.io/arsip-pasien-demo/?rm=DEMO-030#riwayat) (riwayat pasien), [`?v=jadwal`](https://hendrikhiswanto-collab.github.io/arsip-pasien-demo/?v=jadwal) (jadwal kontrol).
6. Tombol **Reset demo** mengembalikan data awal. Perubahan hanya tersimpan di browser Anda.

## Alur
```mermaid
flowchart LR
  A[Pasien datang] --> B{Cari nama / No RM / HP}
  B -- ketemu --> C[Buka map pasien]
  B -- tidak ada --> D[Pasien baru<br/>No RM otomatis]
  D --> C
  C --> E[Baca riwayat kunjungan]
  E --> F[Catat kunjungan baru<br/>keluhan, tindakan, progress]
  F --> G[Isi kontrol berikutnya<br/>+ izin promo]
  G --> H[Tab Jadwal:<br/>daftar pasien kontrol]
```

## Arsitektur
| | Aplikasi asli (privat) | Demo ini (publik) |
|---|---|---|
| Tampilan | `Index.html` | sama (disalin) |
| Data | Google Sheet master, akses 3 akun klinik | 30 pasien fiktif dibuat di browser + localStorage |
| Backend | Google Apps Script (`Code.gs`) | fungsi JavaScript tiruan di browser |
| Login | wajib akun Google klinik | tanpa login |

## File
- `index.html` — seluruh demo (HTML + CSS + JS + data fiktif) dalam satu file.
- Data fiktif dibuat oleh fungsi `genSeed()` di dalam `index.html` (seed tetap, tanggal menyesuaikan hari ini).

Dibuat untuk tugas akhir MBCL Cohort 4 (Claude for Non-Tech Professional) dengan bantuan Claude Code.
