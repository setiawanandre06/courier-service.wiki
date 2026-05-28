## Link Repository : 
```
[courier-service](https://github.com/setiawanandre06/courier-service)
```

---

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

## Navigasi Dokumentasi

* [**Panduan Instalasi & Pengaturan**](Installation-&-Setup)  
  *Cara mengkloning repositori, mengatur konfigurasi lokal, memasang dependensi, migrasi database, dan menjalankan server pengembangan.*
  
* [**Skema Basis Data**](Skema-Tabel-Couriers)  
  *Detail struktur tabel `couriers`, tipe data kolom, aturan keunikan (unique constraints), dan status aktif kurir.*
  
* [**Referensi REST API**](API-Reference)  
  *Dokumentasi endpoint publik `/api/couriers` lengkap dengan parameter kueri filter, payload request, aturan validasi, serta contoh respons JSON.*
  
* [**Panduan Pengujian (Testing)**](Testing)  
  *Cara menjalankan seluruh pengujian otomatis (feature dan unit tests) guna memastikan stabilitas sistem.*
