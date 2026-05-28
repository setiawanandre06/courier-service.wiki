## Ringkasan Layanan

**Courier Service** adalah aplikasi yang digunakan untuk mencatat identitas kurir.

### Fitur Utama:
* **Pengelolaan Kurir (CRUD)**: API lengkap untuk Create, Read, Update dan Delete Courier.
* **Pencarian Samar (Fuzzy Search)**: Pencarian kurir berdasarkan nama yang pintar dan toleran terhadap variasi penulisan.
* **Filter Multi-Level**: Penyaringan data kurir berdasarkan level kurir secara dinamis.
* **Pengurutan & Paginasi Fleksibel**: Pengurutan hasil berdasarkan nama, tanggal bergabung, tanggal pembuatan, atau level kurir dengan batasan jumlah item per halaman (*pagination*) yang dapat disesuaikan.
* **Skema Validasi Ketat**: Memastikan seluruh data yang disimpan (seperti nomor telepon, email, dan plat nomor kendaraan) unik dan tervalidasi dengan baik.

---

## Tech Stack

Aplikasi ini menggunakan Tech Stack:
* **Framework**: Laravel 13.x
* **Bahasa Pemrograman**: PHP 8.3+
* **API**: Laravel Sanctum
* **Pengujian Otomatis**: PHPUnit 12.x