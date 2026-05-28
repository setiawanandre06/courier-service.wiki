# Skema Tabel Couriers

Saat ini, entitas utama aplikasi dikelola di dalam tabel **`couriers`**.

---

## Tabel: `couriers`

Tabel ini menyimpan informasi dari masing-masing kurir yang terdaftar di dalam sistem, jenis & plat nomor kendaraan, level, dan status kurir.

### Detail Kolom (Struktur Tabel)

| Nama Kolom | Tipe Data | Nullable | Key / Constraints | Nilai Default | Deskripsi |
| :--- | :--- | :---: | :--- | :---: | :--- |
| **`id`** | `bigint(20) unsigned` | No | Primary Key, Auto Increment | *None* | ID Kurir (Auto Increment) |
| **`name`** | `varchar(255)` | No | - | *None* | Nama lengkap kurir. |
| **`email`** | `varchar(255)` | No | Unique | *None* | Alamat email kurir |
| **`phone_number`** | `varchar(255)` | No | Unique | *None* | Nomor telepon kurir |
| **`vehicle_type`** | `varchar(255)` | No | - | *None* | Jenis kendaraan kurir (Contoh: Motorcycle, Car) |
| **`vehicle_plate`** | `varchar(255)` | No | Unique | *None* | Nomor plat kendaraan kurir |
| **`level`** | `tinyint(4)` | No | - | `1` | Level Kurir (Skala 1-5) |
| **`is_active`** | `tinyint(1)` | No | - | `1` (True) | Status Kurir (0 / 1) |
| **`joined_at`** | `timestamp` |  Yes | - | `NULL` | Tanggal dan waktu kurir bergabung |
| **`created_at`** | `timestamp` |  Yes | - | `NULL` | Tanggal dan waktu rekaman data ini dibuat |
| **`updated_at`** | `timestamp` |  Yes | - | `NULL` | Tanggal dan waktu rekaman data ini terakhir kali diperbarui |
