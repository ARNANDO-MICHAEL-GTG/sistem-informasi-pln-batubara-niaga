# Sistem Informasi Terintegrasi PT PLN Batubara Niaga

**Sistem Informasi Berbasis Web untuk Pengelolaan Data Pegawai, Content Plan, dan Inventaris Souvenir pada PT PLN Batubara Niaga.**

## 📌 Tentang Project

Project ini merupakan aplikasi berbasis web yang dikembangkan untuk mendukung pengelolaan data dan kegiatan administrasi pada PT PLN Batubara Niaga.

Aplikasi ini mengintegrasikan beberapa proses pengelolaan data dalam satu sistem, sehingga membantu proses pencatatan, pemantauan, dan pengelolaan informasi menjadi lebih terstruktur.

Project dikembangkan menggunakan framework Laravel dengan antarmuka berbasis template Sneat Bootstrap Admin.

## 🎯 Tujuan Pengembangan

- Mengintegrasikan pengelolaan data pegawai dalam satu aplikasi.
- Mempermudah pengelolaan dan pemantauan Content Plan.
- Membantu pencatatan inventaris dan pengeluaran souvenir.
- Menyediakan informasi monitoring stok souvenir.
- Mendukung pengelolaan akun dan hak akses pengguna.

## ✨ Fitur Utama

### 1. Dashboard
- Menampilkan ringkasan informasi pegawai.
- Menampilkan jumlah jenis souvenir.
- Menampilkan total stok souvenir tersisa.
- Menampilkan total pengeluaran souvenir.
- Menampilkan ringkasan Content Plan.

### 2. Pengelolaan Data Pegawai
- Menampilkan data pegawai.
- Menambahkan dan mengelola data pegawai.
- Mendukung pencarian dan pengelolaan informasi pegawai.

### 3. Content Plan
- Menambahkan dan mengelola Content Plan.
- Mengubah dan melihat detail Content Plan.
- Mengelola status Draft, Review, Approved, dan Published.

### 4. Inventaris Souvenir
- Mengelola daftar souvenir.
- Mencatat pengadaan dan jumlah stok souvenir.
- Mencatat pengeluaran souvenir.
- Memperbarui sisa stok berdasarkan transaksi operasional.

### 5. Monitoring Stok Souvenir
- Menampilkan total jenis souvenir.
- Menampilkan total stok tersisa.
- Menampilkan jumlah souvenir yang telah dikeluarkan.
- Menampilkan status ketersediaan stok setiap souvenir.

### 6. Manajemen Akun dan Hak Akses
- Mendukung akun Admin dan Karyawan.
- Pengelolaan akun pengguna.
- Pengaturan hak akses berdasarkan peran pengguna.

### 7. Fitur Pendukung
- Notifikasi akun.
- Notifikasi ulang tahun pegawai.
- Pencarian data secara global.

## 🛠️ Teknologi yang Digunakan

| Teknologi | Keterangan |
|---|---|
| PHP 8.3 | Bahasa pemrograman backend |
| Laravel 12 | Framework aplikasi |
| MySQL | Database |
| HTML5 | Struktur halaman |
| CSS3 | Pengaturan tampilan |
| JavaScript | Interaktivitas aplikasi |
| Bootstrap 5 | Framework antarmuka |
| Vite | Pengelolaan aset frontend |
| Git & GitHub | Version control dan penyimpanan source code |

## ⚙️ Persyaratan Sistem

Pastikan perangkat telah memiliki:

- PHP 8.3 atau versi yang kompatibel dengan project (minimal PHP 8.2).
- Composer.
- MySQL.
- Node.js.
- NPM.
- Git.
- Laragon atau lingkungan pengembangan PHP dan MySQL lainnya.

## 🚀 Instalasi dan Menjalankan Project

### 1. Clone Repository

```bash
git clone https://github.com/ARNANDO-MICHAEL-GTG/sistem-informasi-pln-batubara-niaga.git
```

### 2. Masuk ke Direktori Project

```bash
cd sistem-informasi-pln-batubara-niaga
```

### 3. Install Dependency Laravel

```bash
composer install
```

### 4. Konfigurasi Environment

Salin file `.env.example` menjadi `.env`.

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

### 5. Buat Application Key

```bash
php artisan key:generate
```

### 6. Konfigurasi Database

Buat database baru melalui MySQL, kemudian sesuaikan konfigurasi berikut pada file `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nama_database
DB_USERNAME=root
DB_PASSWORD=
```

Sesuaikan nama database, username, dan password dengan konfigurasi MySQL pada perangkat masing-masing.

### 7. Jalankan Database Migration

```bash
php artisan migrate
```

Perintah ini digunakan untuk membuat tabel-tabel yang dibutuhkan aplikasi berdasarkan file migration.

### 8. Membuat Akun Admin

Setelah database berhasil dimigrasikan, buat akun Admin menggunakan perintah:

```bash
php artisan user:create
```

Ikuti instruksi pada terminal untuk memasukkan nama, email, dan password Admin.

### 9. Install Dependency Frontend

```bash
npm install
```

### 10. Build Aset Frontend

```bash
npm run build
```

### 11. Jalankan Aplikasi

```bash
php artisan serve
```

Buka browser dan akses:

```text
http://127.0.0.1:8000
```

## 👤 Pendaftaran Akun Karyawan

Karyawan dapat membuat akun melalui halaman registrasi aplikasi dengan tahapan berikut:

1. Karyawan melakukan pendaftaran melalui halaman registrasi aplikasi.
2. Setelah pendaftaran berhasil, akun memiliki status menunggu persetujuan (*pending*).
3. Admin melakukan pemeriksaan dan persetujuan akun melalui menu manajemen persetujuan akun.
4. Karyawan dapat login setelah akun disetujui oleh Admin.

## 📁 Struktur Direktori

```text
sistem-informasi-pln-batubara-niaga/
├── app/
│   ├── Console/
│   ├── Http/
│   ├── Models/
│   └── Providers/
├── bootstrap/
├── config/
├── database/
│   ├── migrations/
│   └── seeders/
├── public/
├── resources/
│   ├── assets/
│   ├── css/
│   ├── js/
│   └── views/
├── routes/
├── storage/
├── tests/
├── .env.example
├── artisan
├── composer.json
├── package.json
└── README.md
```

## 👨‍💻 Pengembang

**Arnando Michael GTG**

Project ini dikembangkan sebagai bagian dari kegiatan Praktik Kerja Lapangan (PKL) pada:

**PT PLN Batubara Niaga**

## 📄 Atribusi Template

Aplikasi ini menggunakan Sneat Free Bootstrap 5 Laravel Admin Template sebagai dasar antarmuka aplikasi.

- Template: [Sneat Laravel Admin Template](https://themeselection.com/item/sneat-dashboard-free-laravel/)
- Developer Template: [ThemeSelection](https://themeselection.com/)
- License: MIT

Penyesuaian, pengembangan fitur, dan implementasi sistem dilakukan untuk memenuhi kebutuhan aplikasi pengelolaan data pegawai, Content Plan, dan inventaris souvenir PT PLN Batubara Niaga.
