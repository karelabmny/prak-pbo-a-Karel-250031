# API Perpustakaan (Laravel)

## 1. Nama - NPM
Karel Abimanyu - 4525210031

## 2. Kelas
A

## 3. Panduan Instalasi
Kebutuhan: PHP 8.3+, Composer, MySQL.

```bash
git clone URL_REPO
cd NAMA_REPO/pert13/perpustakaan
composer install
cp .env.example .env
php artisan key:generate
```

Buat database `perpustakaan` di MySQL, lalu atur `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=perpustakaan
DB_USERNAME=root
DB_PASSWORD=
```

```bash
php artisan migrate:fresh --seed
```

## 4. Panduan Running Laravel
```bash
php artisan serve
```
Base URL API: `http://127.0.0.1:8000/api`

## 5. Screenshot Route (`routes/api.php`)
![api.php](images/api-php.png)

![route list](images/route-list.png)

## 6. Percobaan Hasil API per Route
Header: `Accept: application/json`. Urutan di bawah dijalankan pada database yang baru di-seed.

### 6.1. POST `/api/buku/create`

Body (raw JSON):

```json
{
  "isbn": "978-602-0000-31-1",
  "nama_penulis": "Karel",
  "title": "Belajar Laravel",
  "jumlah_eksamplar": 5
}
```

Hasil: 201, buku baru dengan id 22

![POST /api/buku/create](images/buku-create.png)

### 6.2. GET `/api/buku/get`

Hasil: 200, buku baru ada di daftar

![GET /api/buku/get](images/buku-get.png)

### 6.3. PATCH `/api/buku/update/22`

Body (raw JSON):

```json
{
  "isbn": "978-602-0000-31-1",
  "nama_penulis": "Karel Abimanyu",
  "title": "Belajar Laravel Edisi 2",
  "jumlah_eksamplar": 8
}
```

Hasil: 200, judul, penulis, dan stok berubah

![PATCH /api/buku/update/22](images/buku-update.png)

### 6.4. DELETE `/api/buku/delete/22`

Hasil: 200, buku terhapus

![DELETE /api/buku/delete/22](images/buku-delete.png)

### 6.5. POST `/api/anggota/create`

Body (raw JSON):

```json
{
  "id_anggota": "AGT-0031",
  "nama_anggota": "Kaisar"
}
```

Hasil: 201, anggota baru dengan id 17

![POST /api/anggota/create](images/anggota-create.png)

### 6.6. GET `/api/anggota/get`

Hasil: 200, anggota baru ada di daftar

![GET /api/anggota/get](images/anggota-get.png)

### 6.7. PATCH `/api/anggota/update/17`

Body (raw JSON):

```json
{
  "id_anggota": "AGT-0031",
  "nama_anggota": "Karel Abimanyu"
}
```

Hasil: 200, nama berubah

![PATCH /api/anggota/update/17](images/anggota-update.png)

### 6.8. DELETE `/api/anggota/delete/17`

Hasil: 200, anggota terhapus

![DELETE /api/anggota/delete/17](images/anggota-delete.png)

### 6.9. POST `/api/pinjam-buku/create`

Body (raw JSON):

```json
{
  "id_anggota": 1,
  "id_buku": 1,
  "tanggal_pinjam": "2026-12-24"
}
```

Hasil: 201, stok Laskar Pelangi turun 10 ke 9

![POST /api/pinjam-buku/create](images/pinjam-create.png)

### 6.10. GET `/api/pinjam-buku/get`

Hasil: 200, data peminjaman beserta anggota dan buku

![GET /api/pinjam-buku/get](images/pinjam-get.png)

### 6.11. PATCH `/api/pinjam-buku/update/1`

Body (raw JSON):

```json
{
  "tanggal_pengembalian": "2026-12-31"
}
```

Hasil: 200, tanggal terisi dan stok kembali 10

![PATCH /api/pinjam-buku/update/1](images/pinjam-update.png)

### 6.12. DELETE `/api/pinjam-buku/delete/1`

Hasil: 200, data peminjaman terhapus

![DELETE /api/pinjam-buku/delete/1](images/pinjam-delete.png)

