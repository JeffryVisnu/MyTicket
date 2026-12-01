# 🎫 MyTicket API

REST API untuk aplikasi pemesanan tiket, dibuat dengan **Laravel 8** dan **Laravel Sanctum**. Terdapat dua peran pengguna, yaitu **admin** dan **user**, masing-masing dengan token dan hak akses sendiri.

> 📦 Proyek sekolah (2022), repo ini diarsipkan.

## ✨ Fitur

**Admin**
- Register, login, logout, kelola profil akun
- CRUD tiket dan kategori tiket
- Melihat data pembayaran
- Melihat pesanan yang sudah/belum dibayar
- Melihat daftar admin dan user

**User**
- Register, login, logout, kelola profil akun
- Membuat dan mengelola pesanan tiket
- Melakukan pembayaran dan melihat riwayat pembayaran

## 🛠️ Teknologi

- Laravel 8 (PHP 7.3+/8.0)
- Laravel Sanctum (token + *abilities* per peran)
- MySQL

## 🚀 Menjalankan Secara Lokal

```bash
composer install
cp .env.example .env
php artisan key:generate
# atur koneksi database di .env
php artisan migrate
php artisan serve
```

## 📡 Endpoint Utama (`/api`)

| Method | Endpoint | Akses |
|---|---|---|
| POST | `/admin/register`, `/admin/login` | Publik |
| POST | `/user/register`, `/user/login` | Publik |
| POST / PUT / DELETE | `/tiket`, `/tiket/{id}` | Admin |
| POST / PUT / DELETE | `/kategori` | Admin |
| GET | `/pembayarans`, `/pembayaran/{id}` | Admin |
| GET | `/pesanan/status/1`, `/pesanan/status/0` | Admin |
| GET | `/admins`, `/users` | Admin |
| GET / POST / PUT / DELETE | `/pesanan` | User |
| POST | `/pembayaran` | User |
| GET | `/pembayaran/user` | User |
