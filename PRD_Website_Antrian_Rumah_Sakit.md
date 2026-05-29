# Product Requirements Document (PRD)
## Website Antrian Rumah Sakit

**Versi:** 1.0  
**Tanggal:** Mei 2026  
**Status:** Draft  

---

## 1. Overview

### 1.1 Latar Belakang
Rumah sakit menghadapi tantangan dalam mengelola antrian pasien secara efisien. Antrian manual menyebabkan penumpukan fisik, waktu tunggu yang tidak terukur, dan pengalaman pasien yang buruk. Website antrian digital hadir sebagai solusi untuk mendigitalisasi dan mengoptimalkan alur antrian.

### 1.2 Tujuan Produk
Membangun sistem antrian berbasis web yang memungkinkan pasien mengambil nomor antrian secara online, memantau posisi antrian secara real-time, dan mengurangi penumpukan fisik di area tunggu rumah sakit.

### 1.3 Target Pengguna
| Peran | Deskripsi |
|---|---|
| **Pasien** | Individu yang datang berobat ke rumah sakit |
| **Petugas Loket** | Staff yang melayani pasien di tiap poli/loket |
| **Admin Rumah Sakit** | Pengelola sistem antrian secara keseluruhan |
| **Dokter / Tenaga Medis** | Melihat daftar pasien yang akan dilayani |

---

## 2. Fitur Utama

### 2.1 Modul Pasien (Frontend Publik)

#### F-01: Ambil Nomor Antrian
- Pasien dapat memilih poli/layanan yang dituju
- Sistem menampilkan estimasi waktu tunggu sebelum konfirmasi
- Setelah konfirmasi, sistem menerbitkan nomor antrian beserta kode QR
- Nomor antrian dapat dikirim via SMS atau email (opsional)

#### F-02: Pantau Antrian Real-Time
- Halaman publik menampilkan nomor antrian yang sedang dilayani
- Estimasi waktu tunggu ditampilkan dalam menit
- Auto-refresh setiap 10–30 detik tanpa reload halaman (WebSocket atau polling)
- Notifikasi browser saat nomor antrian hampir dipanggil (2–3 nomor sebelum giliran)

#### F-03: Cek Status Antrian Personal
- Pasien dapat memasukkan nomor antrian atau scan QR untuk melihat posisi saat ini
- Informasi: posisi antrian, estimasi waktu tunggu, status (menunggu / dipanggil / selesai)

#### F-04: Batalkan Antrian
- Pasien dapat membatalkan antrian yang belum dipanggil
- Konfirmasi wajib sebelum pembatalan diproses

---

### 2.2 Modul Loket / Petugas

#### F-05: Dashboard Loket
- Petugas login menggunakan akun yang disediakan admin
- Menampilkan antrian aktif untuk poli/loket yang ditangani
- Tombol "Panggil Berikutnya" untuk memanggil nomor antrian selanjutnya
- Tombol "Panggil Ulang" untuk memanggil nomor yang sama
- Tombol "Lewati" jika pasien tidak hadir setelah dipanggil 2–3 kali
- Tombol "Selesai" untuk menandai pasien sudah dilayani

#### F-06: Display Nomor Antrian (Layar Tunggu)
- Halaman khusus untuk ditampilkan di layar TV/monitor di ruang tunggu
- Menampilkan: nomor yang sedang dipanggil, poli tujuan, dan 3–5 nomor berikutnya
- Update otomatis tanpa interaksi manual

---

### 2.3 Modul Admin

#### F-07: Manajemen Poli / Layanan
- CRUD data poli (nama, kode, kapasitas harian, jam operasional)
- Aktifkan / nonaktifkan poli
- Atur jeda antar sesi (pagi/siang)

#### F-08: Manajemen Pengguna
- CRUD akun petugas loket dan dokter
- Assign petugas ke poli tertentu
- Reset password

#### F-09: Reset Antrian Harian
- Admin dapat mereset semua nomor antrian (dilakukan tiap hari atau otomatis via scheduler)
- Konfirmasi wajib sebelum reset dilakukan

#### F-10: Laporan & Statistik
- Total pasien per hari / per poli
- Rata-rata waktu tunggu
- Poli dengan antrian tertinggi
- Export data ke CSV atau PDF

---

## 3. Alur Pengguna (User Flow)

### 3.1 Pasien Mengambil Antrian
```
Halaman Utama
    → Pilih Poli / Layanan
    → Lihat estimasi waktu tunggu
    → Konfirmasi ambil antrian
    → Terima nomor antrian + QR Code
    → Pantau status antrian secara real-time
    → Datang ke loket saat dipanggil
```

### 3.2 Petugas Melayani Antrian
```
Login sebagai Petugas
    → Dashboard loket (otomatis filter ke poli yang di-assign)
    → Klik "Panggil Berikutnya"
    → Sistem memanggil nomor + update display layar tunggu
    → Klik "Selesai" setelah pasien dilayani
    → Lanjut ke pasien berikutnya
```

---

## 4. Persyaratan Non-Fungsional

| Kategori | Persyaratan |
|---|---|
| **Performa** | Halaman utama load < 2 detik; update real-time < 3 detik |
| **Skalabilitas** | Mendukung minimal 500 antrian aktif bersamaan |
| **Ketersediaan** | Uptime 99% pada jam operasional (06.00–22.00) |
| **Keamanan** | Autentikasi JWT untuk petugas dan admin; rate limiting pada endpoint ambil antrian |
| **Responsif** | Tampilan optimal di mobile (360px), tablet, dan desktop |
| **Aksesibilitas** | Ukuran font minimum 16px; kontras warna memenuhi WCAG AA |
| **Browser Support** | Chrome, Firefox, Safari, Edge (2 versi terakhir) |

---

## 5. Arsitektur Teknis (Rekomendasi)

### 5.1 Stack Teknologi
| Layer | Teknologi |
|---|---|
| **Framework** | Laravel 11+ (PHP 8.2+) |
| **Frontend** | Blade + Livewire 3 + Alpine.js + Tailwind CSS |
| **Database** | MySQL 8+ / PostgreSQL 15+ |
| **Cache & Lock** | Redis (via Laravel Cache) |
| **Real-time** | Laravel Reverb (WebSocket) + Laravel Echo |
| **Auth** | Laravel Sanctum |
| **Queue** | Laravel Queue (driver Redis) |
| **Build Tool** | Vite |
| **Hosting** | VPS / Cloud (DigitalOcean, AWS, atau on-premise) |

### 5.2 Entitas Data Utama
```
polis     : id, nama, kode, status, jam_buka, jam_tutup, kapasitas_harian
antrians  : id, poli_id, sesi_id, nomor, kode_unik, status, nama_pasien, no_hp,
            waktu_ambil, waktu_panggil, waktu_selesai
users     : id, nama, email, password, role (admin/petugas/dokter), poli_id, aktif
sesis     : id, poli_id, tanggal, nomor_terakhir, status
```

### 5.3 Endpoint API (Ringkasan)
```
POST   /api/antrian              → Ambil nomor antrian
GET    /api/antrian/:kode        → Cek status antrian
DELETE /api/antrian/:kode        → Batalkan antrian
GET    /api/poli                 → Daftar poli aktif
GET    /api/poli/:id/antrian     → Antrian aktif per poli (loket)
POST   /api/loket/panggil        → Panggil nomor berikutnya
POST   /api/loket/selesai        → Tandai selesai dilayani
GET    /api/admin/statistik      → Data laporan
```

---

## 6. Halaman yang Dibutuhkan

| Halaman | Akses | Keterangan |
|---|---|---|
| `/` | Publik | Halaman utama — pilih poli & ambil antrian |
| `/status/:kode` | Publik | Cek status antrian personal |
| `/display/:poli` | Publik (TV) | Layar tunggu — tampilan nomor antrian |
| `/login` | Publik | Login petugas & admin |
| `/loket` | Petugas | Dashboard kelola antrian |
| `/admin` | Admin | Panel manajemen poli, pengguna, laporan |
| `/admin/poli` | Admin | CRUD poli |
| `/admin/pengguna` | Admin | CRUD akun |
| `/admin/laporan` | Admin | Statistik & export |

---

## 7. Batasan Produk (Out of Scope - v1.0)

- Integrasi dengan sistem SIMRS (Sistem Informasi Manajemen Rumah Sakit)
- Pembayaran online
- Rekam medis digital
- Notifikasi WhatsApp / Push Notification mobile app
- Multi-cabang / multi-rumah sakit
- Booking jadwal dokter spesifik

---

## 8. Kriteria Penerimaan (Definition of Done)

- [ ] Pasien dapat mengambil nomor antrian tanpa login
- [ ] Antrian terpantau real-time dengan delay < 5 detik
- [ ] Petugas dapat memanggil dan menyelesaikan antrian via dashboard
- [ ] Layar display otomatis update saat nomor dipanggil
- [ ] Admin dapat reset antrian harian
- [ ] Sistem berjalan stabil dengan 100 pengguna bersamaan (load test)
- [ ] Tampilan responsif di mobile dan desktop
- [ ] Semua endpoint API terdokumentasi

---

## 9. Timeline Pengembangan (Estimasi)

| Fase | Durasi | Deliverable |
|---|---|---|
| **Fase 1 - Setup & Auth** | 1 minggu | Struktur proyek Laravel, migrations, Sanctum auth |
| **Fase 2 - Core Antrian** | 2 minggu | Ambil antrian (Redis lock), cek status, update real-time (Reverb) |
| **Fase 3 - Dashboard Loket** | 1 minggu | Livewire loket, display layar tunggu |
| **Fase 4 - Admin Panel** | 1 minggu | CRUD poli & pengguna, reset antrian harian |
| **Fase 5 - Laporan & QA** | 1 minggu | Statistik, export CSV, testing, bug fix |
| **Total** | **~6 minggu** | MVP siap deploy |

---

*Dokumen ini akan diperbarui seiring perkembangan proyek.*
