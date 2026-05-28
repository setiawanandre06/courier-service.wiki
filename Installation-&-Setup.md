# Panduan Instalasi & Pengaturan Lokal

Halaman ini menjelaskan langkah-langkah untuk menyiapkan dan menjalankan **Courier Service** di local dev Anda.

---

## Prasyarat Sistem

Sebelum memulai, pastikan sistem Anda telah terpasang dengan:
* **PHP**: versi `^8.3` atau lebih tinggi
* **Composer**: Pengelola dependensi PHP
* **SQLite / MySQL**: Layanan database (secara standar menggunakan SQLite)

## Langkah Instalasi Manual (Langkah demi Langkah)

### 1. Kloning Repositori
Kloning repositori ke mesin lokal Anda:
```bash
git clone https://github.com/setiawanandre06/courier-service.git
cd courier-service
```

### 2. Pasang Dependensi Backend (Composer)
Unduh dependensi PHP yang diperlukan:
```bash
composer install
```

### 3. Adjust File .env
(Jika belum ada) Copy file `.env.example` menjadi file `.env`:
```bash
cp .env.example .env
```
Buka file `.env` yang baru dibuat dan sesuaikan konfigurasi basis data Anda. Proyek ini mendukung penggunaan basis data **SQLite** maupun **MySQL**.

#### Opsi A: Menggunakan SQLite
1. Buat file database SQLite kosong di dalam direktori `database`:
   ```bash
   touch database/database.sqlite
   ```
2. Di dalam file `.env`, pastikan konfigurasinya seperti berikut:
   ```ini
   DB_CONNECTION=sqlite
   # DB_DATABASE=/absolute/path/to/database/database.sqlite
   ```

#### Opsi B: Menggunakan MySQL
1. Buat basis data baru di server MySQL Anda (contoh menggunakan phpMyAdmin, TablePlus, atau CLI MySQL):
   ```sql
   CREATE DATABASE courier_service;
   ```
2. Di dalam file `.env`, sesuaikan nilai konfigurasi koneksi berikut dengan kredensial MySQL Anda:
   ```ini
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=courier_service
   DB_USERNAME=username_mysql_anda
   DB_PASSWORD=password_mysql_anda
   ```

### 4. Generate Application Key
```bash
php artisan key:generate
```

### 5. Jalankan Migrasi Database
Buat skema tabel basis data dengan menjalankan migrasi:
```bash
php artisan migrate
```

## Run Server Local Dev (Backend)

Setelah proses instalasi dan migrasi database selesai, Anda dapat menjalankan server development backend dengan command:

```bash
php artisan serve
```
Aplikasi Anda akan aktif dan dapat diakses untuk testing API pada alamat:
**`http://127.0.0.1:8000`**

---