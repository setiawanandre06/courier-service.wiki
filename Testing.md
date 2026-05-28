# Panduan Pengujian (Testing)

Stabilitas dan keandalan kode pada **Courier Service** dijamin oleh rangkaian pengujian otomatis (*automated testing*) yang komprehensif. Rangkaian uji ini mencakup seluruh skenario operasional API Kurir.

---

## Cara menjalankan test
```
php artisan test --filter CourierTest
```

---

### Skenario Uji yang Dicakup:

1. **Listing & Query**:
   * `test_can_list_all_couriers`: Memastikan daftar kurir dapat dimuat dengan status `200 OK`.
   * `test_can_search_couriers_by_name_with_fuzzy_search`: Memvalidasi keakuratan fitur pencarian samar (*fuzzy search*) menggunakan satu atau beberapa kata kunci.
   * `test_can_filter_couriers_by_level`: Memastikan penyaringan multi-level (contoh: `?level=2,3`) berfungsi dengan benar dan hanya mengembalikan tingkat kurir yang diminta.
   * `test_can_sort_couriers_by_different_fields`: Menguji pengurutan dinamis berdasarkan nama (bawaan) maupun level kurir.
   * `test_can_paginate_couriers`: Memverifikasi struktur paginasi data kurir beserta *link* navigasi halaman dan informasi meta total data.

2. **Pembuatan Data (Create)**:
   * `test_can_create_courier_with_valid_data`: Memastikan data kurir baru dapat disimpan dan respons sukses `201 Created` dikembalikan beserta data terkait di database.
   * `test_cannot_create_courier_with_missing_fields`: Memastikan penolakan pendaftaran jika terdapat kolom wajib yang kosong (respons `422 Unprocessable Entity`).
   * `test_cannot_create_courier_with_duplicate_unique_fields`: Menguji proteksi validasi terhadap input email, nomor telepon, atau plat nomor kendaraan yang sudah terdaftar di sistem.

3. **Detail (Show)**:
   * `test_can_show_courier_details`: Memastikan rincian profil kurir tertentu dapat diakses berdasarkan ID.
   * `test_cannot_show_non_existing_courier_details`: Memastikan pengembalian status `404 Not Found` ketika mencoba mengakses ID kurir yang tidak eksis.

4. **Pembaruan Data (Update)**:
   * `test_can_update_courier_details`: Menguji pembaruan profil kurir secara penuh (`PUT`) dengan data baru yang valid.
   * `test_can_partially_update_courier_details`: Menguji pembaruan parsial (`PATCH`) untuk memperbarui beberapa kolom saja (misalnya hanya nama dan email).
   * `test_cannot_update_courier_with_duplicate_fields`: Memastikan validasi tetap berjalan saat pembaruan data untuk mencegah email/telepon/plat duplikat dengan kurir lain.
   * `test_cannot_update_non_existing_courier_details`: Memastikan penolakan pembaruan jika ID kurir tidak ditemukan.

5. **Penghapusan Data (Delete)**:
   * `test_can_delete_courier`: Memastikan data kurir dapat dihapus secara permanen dari sistem dan status database diperbarui.
   * `test_cannot_delete_non_existing_courier`: Mengembalikan status `404 Not Found` jika menghapus ID kurir yang tidak terdaftar.

---