# Sistem Jadwal Desainer (Freelance Designer Slot & Deadline Manager)

Aplikasi berbasis web untuk membantu *freelance designer* mengatur kuota slot pengerjaan harian dan memantau tenggat waktu (*deadline*) pesanan klien agar kapasitas kerja tetap terukur dan terhindar dari *overbooking*.

## Masalah yang Diselesaikan
* **Overbooking Pesanan:** Mencegah desainer menerima proyek melebihi kapasitas jam/slot kerja harian.
* **Pemantauan Deadline:** Menyajikan jadwal prioritas pengerjaan berdasarkan tenggat waktu dan tingkat kesulitan desain.
* **Transparansi Kapasitas:** Memudahkan pengecekan ketersediaan slot kosong pada tanggal tertentu.

## Fitur Utama (Rencana Pengembangan)
- [ ] **Manajemen Kuota Slot Harian:** Pengaturan batas maksimal slot pengerjaan per hari.
- [ ] **Manajemen Pesanan & Klien:** Pencatatan detail proyek desain, kategori, revisi, dan status pengerjaan.
- [ ] **Kalender & Tracking Deadline:** Pemantauan jadwal aktif dan peringatan proyek mendekati tenggat waktu.
- [ ] **Dashboard Ringkasan:** Statistik beban kerja harian/mingguan dan proyek yang sedang berjalan.

## Tech Stack
* **Backend:** PHP 8.x, Laravel 12
* **Database:** MySQL
* **Frontend:** Blade Template, Bootstrap / Tailwind CSS *(sesuaikan dengan yang dipakai)*
* **Development Environment:** Laragon, VS Code, Git & GitHub

## Cara Instalasi Lokal
1. **Clone repositori ini:**
   ```bash
   git clone https://github.com/maulana6jan-cloud/sistem-jadwal-desainer.git
   cd sistem-jadwal-desainer
   ```
2. **Instal dependensi PHP:**
   ```bash
   composer install
   ```
3. **Salin file konfigurasi environment dan buat application key:**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
4. **Konfigurasi Database:**
   Buat database baru di MySQL/phpMyAdmin (misalnya `db_jadwal_desainer`), lalu sesuaikan `DB_DATABASE`, `DB_USERNAME`, dan `DB_PASSWORD` pada file `.env`.
5. **Jalankan migrasi database:**
   ```bash
   php artisan migrate
   ```
6. **Jalankan aplikasi:**
   ```bash
   php artisan serve
   ```

## Status Proyek
🚧 **In Development** — Tahap inisialisasi proyek dan perancangan skema database.
