# Pert13 - API Perpustakaan (Laravel)

## 1. Nama - NPM
Karel Abimanyu - 4525210031

## 2. Kelas
A

## 3. Panduan Instalasi
Kebutuhan: PHP 8.3+, Composer, MySQL (XAMPP), Git.

```bash
git clone https://github.com/karelabmny/prak-pbo-a-Karel-250031.git
cd prak-pbo-a-Karel-250031/Pert13/perpustakaan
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

Buat tabel dan data awal (perintah ini menghapus semua tabel di database tersebut):

```bash
php artisan migrate:fresh --seed
```

## 4. Panduan Running Laravel
```bash
php artisan serve
```
Base URL API: `http://127.0.0.1:8000/api`. Gunakan header `Accept: application/json`.

Menjalankan test:
```bash
php artisan test
```

## 5. Screenshot Route (`routes/api.php`)
![routes/api.php](screenshoot/api-php.png)

![php artisan route:list --path=api](screenshoot/route-list.png)

## 6. Percobaan Hasil API per Route

### 6.1 Buku

#### POST `/api/buku/create`
![POST /api/buku/create](screenshoot/buku.create.png)

#### GET `/api/buku/get`
![GET /api/buku/get](screenshoot/buku.get.png)

#### PATCH `/api/buku/update/{id}`
![PATCH /api/buku/update/{id}](screenshoot/buku.update.png)

#### DELETE `/api/buku/delete/{id}`
![DELETE /api/buku/delete/{id}](screenshoot/buku.delete.png)

### 6.2 Anggota

#### POST `/api/anggota/create`
![POST /api/anggota/create](screenshoot/anggota.create.png)

#### GET `/api/anggota/get`
![GET /api/anggota/get](screenshoot/anggota.get.png)

#### PATCH `/api/anggota/update/{id}`
![PATCH /api/anggota/update/{id}](screenshoot/anggota.update.png)

#### DELETE `/api/anggota/delete/{id}`
![DELETE /api/anggota/delete/{id}](screenshoot/anggota.delete.png)

### 6.3 Peminjaman Buku

#### POST `/api/pinjam-buku/create`
![POST /api/pinjam-buku/create](screenshoot/pinjam-buku.create.png)

#### GET `/api/pinjam-buku/get`
![GET /api/pinjam-buku/get](screenshoot/pinjam-buku.get.png)

#### PATCH `/api/pinjam-buku/update/{id}`
![PATCH /api/pinjam-buku/update/{id}](screenshoot/pinjam-buku.update.png)

#### DELETE `/api/pinjam-buku/delete/{id}`
![DELETE /api/pinjam-buku/delete/{id}](screenshoot/pinjam-buku.delete.png)
