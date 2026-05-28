# Referensi REST API Publik

RESTful API untuk **Courier Service** didesain bersih, mengikuti prinsip standar HTTP, dan mengembalikan data dalam format JSON. 

API Kurir saat ini bersifat **publik** (tidak memerlukan token otentikasi) dan dapat langsung diakses pada alamat basis berikut.

* **Base URL Lokal**: `http://127.0.0.1:8000/api`
* **Header Default**:
  ```http
  Accept: application/json
  Content-Type: application/json
  ```

---

## Rangkuman Endpoint

| Metode | Endpoint | Deskripsi |
| :--- | :--- | :--- |
| **`GET`** | [/api/couriers](#1-listing-data-kurir) | Mengambil daftar kurir dengan pagination (dilengkapi pencarian, filter, dan sorting). |
| **`POST`** | [/api/couriers](#2-pendaftaran-kurir-baru) | Membuat/mendaftarkan data kurir baru ke dalam sistem. |
| **`GET`** | [/api/couriers/{id}](#3-detail-data-kurir) | Mengambil informasi detail kurir berdasarkan ID spesifik. |
| **`PUT/PATCH`** | [/api/couriers/{id}](#4-pembaruan-data-kurir) | Memperbarui sebagian atau seluruh data kurir berdasarkan ID. |
| **`DELETE`** | [/api/couriers/{id}](#5-penghapusan-data-kurir) | Menghapus data kurir secara permanen dari sistem. |

---

## 1. Listing Data Kurir

Mengambil daftar kurir yang tersimpan di sistem. Dilengkapi dengan filter pencarian pintar, penyaringan level, sorting, dan paginasi terstruktur.

* **URL**: `/api/couriers`
* **Metode**: `GET`
* **Parameter Kueri (Query Parameters)**:

| Parameter | Tipe | Nilai Bawaan | Deskripsi | Contoh |
| :--- | :---: | :---: | :--- | :--- |
| **`search`** | `string` | - | Pencarian samar (*fuzzy search*) berdasarkan kata kunci pada kolom nama kurir. | `?search=Budi+Agung` |
| **`level`** | `string` | - | Menyaring kurir berdasarkan tingkat level (pisahkan dengan koma untuk multi-level). | `?level=2,3` |
| **`sort`** | `string` | `name` | Mengurutkan hasil secara menaik (*ascending*). Nilai yang didukung: `name`, `level`, `joined_at`, `created_at`. | `?sort=level` |
| **`per_page`** | `integer`| `15` | Membatasi jumlah data kurir yang ditampilkan dalam satu halaman. | `?per_page=10` |

### Contoh Request
```http
GET http://127.0.0.1:8000/api/couriers?search=Budi&level=2,3&sort=level&per_page=15
Accept: application/json
```

### Contoh Respons Sukses (200 OK)
```json
{
  "data": [
    {
      "id": 1,
      "name": "Budiono Hadi Agung",
      "email": "budiono.hadi@example.com",
      "phone_number": "+6281234567890",
      "vehicle_type": "Motorcycle",
      "vehicle_plate": "B 1234 ABC",
      "level": 3,
      "is_active": true,
      "joined_at": "2026-05-27T13:41:07.000000Z",
      "created_at": "2026-05-27T13:41:07.000000Z",
      "updated_at": "2026-05-27T13:41:07.000000Z"
    }
  ],
  "links": {
    "first": "http://127.0.0.1:8000/api/couriers?page=1",
    "last": "http://127.0.0.1:8000/api/couriers?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "links": [
      {
        "url": null,
        "label": "&laquo; Previous",
        "active": false
      },
      {
        "url": "http://127.0.0.1:8000/api/couriers?page=1",
        "label": "1",
        "active": true
      },
      {
        "url": null,
        "label": "Next &raquo;",
        "active": false
      }
    ],
    "path": "http://127.0.0.1:8000/api/couriers",
    "per_page": 15,
    "to": 1,
    "total": 1
  }
}
```

---

## 2. Pendaftaran Kurir Baru

Mendaftarkan kurir baru ke dalam sistem basis data. Seluruh kolom wajib disertakan dan akan divalidasi secara ketat.

* **URL**: `/api/couriers`
* **Metode**: `POST`
* **Aturan Validasi Payload**:

| Bidang (*Field*) | Tipe | Status | Batasan (*Constraints*) |
| :--- | :---: | :---: | :--- |
| **`name`** | `string` | Wajib | Panjang maksimal 255 karakter. |
| **`email`** | `string` | Wajib | Format email valid, panjang maksimal 255 karakter, **harus unik** di tabel `couriers`. |
| **`phone_number`** | `string` | Wajib | Panjang maksimal 20 karakter, **harus unik** di tabel `couriers`. |
| **`vehicle_type`** | `string` | Wajib | Jenis kendaraan, panjang maksimal 50 karakter (contoh: `Motorcycle`, `Car`). |
| **`vehicle_plate`** | `string` | Wajib | Nomor plat kendaraan, panjang maksimal 20 karakter, **harus unik** di tabel `couriers`. |
| **`level`** | `integer`| Wajib | Nilai minimum `1`, maksimum `5`. |

### Contoh Request Body
```json
{
  "name": "Gunawan Hardianto",
  "email": "gunawan.hardi@example.com",
  "phone_number": "+6287711223344",
  "vehicle_type": "Car",
  "vehicle_plate": "B 9999 XYZ",
  "level": 2
}
```

### Contoh Respons Sukses (201 Created)
```json
{
  "data": {
    "id": 2,
    "name": "Gunawan Hardianto",
    "email": "gunawan.hardi@example.com",
    "phone_number": "+6287711223344",
    "vehicle_type": "Car",
    "vehicle_plate": "B 9999 XYZ",
    "level": 2,
    "is_active": true,
    "joined_at": "2026-05-28T02:08:00.000000Z",
    "created_at": "2026-05-28T02:08:00.000000Z",
    "updated_at": "2026-05-28T02:08:00.000000Z"
  }
}
```

### Contoh Respons Gagal Validasi (422 Unprocessable Entity)
*Respons ini dikembalikan apabila kolom yang dikirimkan tidak lengkap atau melanggar aturan keunikan (duplikat email/plat nomor).*
```json
{
  "message": "The email has already been taken. (and 2 more errors)",
  "errors": {
    "email": [
      "The email has already been taken."
    ],
    "phone_number": [
      "The phone number has already been taken."
    ],
    "vehicle_plate": [
      "The vehicle plate has already been taken."
    ]
  }
}
```

---

## 3. Detail Data Kurir

Mengambil rincian profil satu kurir tertentu berdasarkan ID uniknya.

* **URL**: `/api/couriers/{id}`
* **Metode**: `GET`

### Contoh Request
```http
GET http://127.0.0.1:8000/api/couriers/1
Accept: application/json
```

### Contoh Respons Sukses (200 OK)
```json
{
  "data": {
    "id": 1,
    "name": "Budiono Hadi Agung",
    "email": "budiono.hadi@example.com",
    "phone_number": "+6281234567890",
    "vehicle_type": "Motorcycle",
    "vehicle_plate": "B 1234 ABC",
    "level": 3,
    "is_active": true,
    "joined_at": "2026-05-27T13:41:07.000000Z",
    "created_at": "2026-05-27T13:41:07.000000Z",
    "updated_at": "2026-05-27T13:41:07.000000Z"
  }
}
```

### Contoh Respons Tidak Ditemukan (404 Not Found)
*Mengembalikan error jika ID kurir tidak terdaftar di sistem.*
```json
{
  "message": "Record not found."
}
```

---

## 4. Pembaruan Data Kurir

Memperbarui informasi kurir terdaftar. Mendukung metode pembaruan penuh (`PUT`) maupun pembaruan sebagian/parsial (`PATCH`). 

Setiap bidang bersifat opsional untuk dikirimkan (`sometimes`), namun apabila dikirimkan harus mematuhi aturan validasi tipe dan panjang data. Validasi keunikan (`unique`) akan mengecualikan ID kurir yang bersangkutan sehingga tidak akan memicu error "data duplikat" dengan dirinya sendiri.

* **URL**: `/api/couriers/{id}`
* **Metode**: `PUT` atau `PATCH`

### Contoh Request Body (PATCH untuk memperbarui sebagian)
```json
{
  "name": "Budiono Hadi Agung Perkasa",
  "level": 4
}
```

### Contoh Respons Sukses (200 OK)
```json
{
  "data": {
    "id": 1,
    "name": "Budiono Hadi Agung Perkasa",
    "email": "budiono.hadi@example.com",
    "phone_number": "+6281234567890",
    "vehicle_type": "Motorcycle",
    "vehicle_plate": "B 1234 ABC",
    "level": 4,
    "is_active": true,
    "joined_at": "2026-05-27T13:41:07.000000Z",
    "created_at": "2026-05-27T13:41:07.000000Z",
    "updated_at": "2026-05-28T02:08:15Z"
  }
}
```

---

## 5. Penghapusan Data Kurir

Menghapus rekaman data kurir secara permanen dari basis data sistem.

* **URL**: `/api/couriers/{id}`
* **Metode**: `DELETE`

### Contoh Request
```http
DELETE http://127.0.0.1:8000/api/couriers/1
Accept: application/json
```

### Contoh Respons Sukses (200 OK)
```json
{
  "message": "Courier deleted successfully"
}
```