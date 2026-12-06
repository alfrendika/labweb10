# Lab10Web - PHP OOP dan Framework Modular

Praktikum 10 Pemrograman Web: konsep OOP pada PHP (class, object, visibility), class library (`Form`, `Database`), serta aplikasi modular dengan front controller, routing whitelist, template, dan URL rewrite (`.htaccess`). Studi kasus akhir: aplikasi CRUD **Artikel** dan **Kategori**.

## Fitur

- Latihan class & object: `Mobil`, `Mahasiswa`, `Produk`.
- Class `Form` dinamis: text, password, textarea, select, radio, checkbox, date; mendukung `required`, nilai default, pengisian ulang input, pesan error per field, dan token CSRF.
- Class `Database` (MySQLi) memakai *prepared statement* pada semua operasi yang menerima input.
- Front controller `index.php` dengan routing **whitelist** dan halaman 404.
- Template bersama (`header`, `sidebar`, `footer`).
- CRUD Artikel (judul, kategori, status, tag, isi) dan CRUD Kategori.
- Validasi sisi server, escaping HTML pada semua output, hapus data via POST + token CSRF.

## Kebutuhan Perangkat

- PHP 8.0+ dengan ekstensi `mysqli` dan `mbstring`
- Apache dengan `mod_rewrite` aktif dan `AllowOverride All` (XAMPP / Laragon)
- MySQL / MariaDB
- Browser dan Visual Studio Code

## Instalasi

1. Salin folder project ke docroot web server, misalnya `C:\xampp\htdocs\lab10_php_oop`.
2. Jalankan Apache dan MySQL.
3. Import database (lihat bagian berikut).
4. Buka `http://localhost/lab10_php_oop/`.

## Konfigurasi Database

1. Buka phpMyAdmin (atau klien MySQL) dan jalankan isi file `database.sql`. File ini membuat database `latihan_oop` beserta tabel `users`, `kategori`, `artikel`, dan beberapa kategori awal.
2. Sesuaikan kredensial pada `config.php`:

```php
$config = [
    "host"     => "localhost",
    "username" => "root",
    "password" => "",
    "db_name"  => "latihan_oop"
];
define("BASE_URL", "/lab10_php_oop");
```

3. Jika nama folder project berbeda, ubah juga `BASE_URL` di `config.php` dan `RewriteBase` di `.htaccess`.

> Jangan mengunggah kredensial database produksi ke repository publik.

## Struktur Folder

```
lab10_php_oop/
├── .htaccess
├── config.php
├── database.sql
├── index.php                  # front controller + router
├── mobil.php                  # class Mobil (bagian 2.2)
├── latihan1_mahasiswa.php     # Latihan 1
├── latihan_produk.php         # Latihan pengayaan A
├── form_input.php             # penggunaan class Form (Latihan 2)
├── terima.php                 # penerima POST Latihan 2
├── tes_koneksi.php            # uji class Database (Latihan 3)
├── tambah_user.php            # integrasi Form + Database (bagian 6)
├── class/
│   ├── Form.php
│   └── Database.php
├── module/
│   ├── artikel/  (index, tambah, ubah, hapus, _form)
│   └── kategori/ (index, tambah, ubah, hapus)
└── template/
    ├── header.php
    ├── sidebar.php
    └── footer.php
```

## Daftar Route

| URL | File | Keterangan |
|-----|------|------------|
| `/lab10_php_oop/` | `module/artikel/index.php` | Halaman awal (default) |
| `/lab10_php_oop/artikel/index` | `module/artikel/index.php` | Daftar artikel |
| `/lab10_php_oop/artikel/tambah` | `module/artikel/tambah.php` | Form tambah artikel |
| `/lab10_php_oop/artikel/ubah?id=N` | `module/artikel/ubah.php` | Form ubah artikel |
| `/lab10_php_oop/artikel/hapus` | `module/artikel/hapus.php` | Hapus artikel (POST + CSRF) |
| `/lab10_php_oop/kategori/index` | `module/kategori/index.php` | Daftar kategori |
| `/lab10_php_oop/kategori/tambah` | `module/kategori/tambah.php` | Form tambah kategori |
| `/lab10_php_oop/kategori/ubah?id=N` | `module/kategori/ubah.php` | Form ubah kategori |
| `/lab10_php_oop/kategori/hapus` | `module/kategori/hapus.php` | Hapus kategori (POST + CSRF) |
| route lain | - | Menampilkan **404** |

Route hanya yang terdaftar pada array `$routes` di `index.php` (whitelist), sehingga path file tidak pernah dibentuk langsung dari input URL.

## Langkah Pengujian

1. **Latihan OOP**: buka `mobil.php`, `latihan1_mahasiswa.php`, `latihan_produk.php`; pastikan tiap object independen.
2. **Form**: buka `form_input.php`, isi semua jenis input (termasuk beberapa checkbox), kirim, dan periksa data pada `terima.php`.
3. **Database**: buka `tes_koneksi.php`; harus tampil "Koneksi database berhasil." dan data uji (dengan tanda kutip) tersimpan sebagai teks biasa.
4. **Integrasi**: buka `tambah_user.php`, coba email tidak valid lalu email valid.
5. **Routing**: buka `/artikel/index`, `/artikel/tambah`, `/artikel/ubah?id=1`, `/kategori/index`.
6. **404**: buka `/lab10_php_oop/admin/rahasia`; harus tampil halaman 404.
7. **CRUD**: tambah kategori, tambah artikel (coba judul kosong dan pastikan input tidak hilang), ubah, lalu hapus. Uji juga input berisi tanda kutip dan karakter khusus seperti `' " < > &`.

## Screenshot

Simpan di folder `screenshots/` lalu tautkan di sini:

- [ ] Class Mobil (`mobil.php`)
- [ ] Class Form (`class/Form.php`) dan penggunaannya (`form_input.php`)
- [ ] Koneksi Database (`tes_koneksi.php`)
- [ ] Struktur direktori
- [ ] Template (header, sidebar, footer)
- [ ] Routing (daftar artikel, tambah, ubah, 404)
- [ ] Hasil pengujian CRUD

