Pada praktikum kali ini kita akan mulai memasuki materi awal pada pembelajaran framework Laravel. Kita akan mulai belajar tentang Routing di Laravel dengan berbagai macam jenisnya. Kemudian kita akan belajar tentang bundling asset pada Laravel. Kegiatan ini dilakukan agar mahasiswa dapat menerapkan konsep routing dan manajemen asset pada framework Laravel.

<img width="743" alt="Screen Shot 2023-07-26 at 08 31 00" src="https://github.com/purnamaanaking/pf/assets/1115211/c646ac28-0e1b-4d78-9f15-b0f30171a984">


## 1. Generate Laravel Project dan Laravel UI

* Buat project laravel baru via composer

```bash
  composer create-project laravel/laravel your-project-name
```

* Masuk ke dalam folder project laravel yang baru saja dibuat, kemudian install package Laravel UI.

```bash
  composer require laravel/ui
```

* Generate scaffolding untuk project Laravel berbasis CSS framework Bootstrap.

```bash
  php artisan ui bootstrap
```

* Jalankan script di bawah ini untuk compile scafolding Bootstrap yang barusan di-setup.

```bash
  npm install
```

* Jalankan script di bawah ini untuk mengaktifkan local development server Laravel sehingga aplikasi web dapat diakses melalui browser.

```bash
  php artisan serve
```


## 2. Bunding Asset dengan Vite

* Download dan install NodeJS terbaru via [https://nodejs.org/en/download/](https://nodejs.org/en/download/)
* Periksa hasil instalasi Anda. Ketik script ini di prompt perintah Anda:
```bash
  node -v
```
```bash
  npm -v
```
* Install semua dependencies yang dibutuhkan untuk Bundling Asset dengan Vite, dengan mengetikkan perintah:
* Terapkan fitur `Refreshing on Save` dengan memeriksa file konfigurasi file vite pada `vite.config.js` dan sesuaikan seperti gambar di bawah ini.
* Terapkan fitur `Processing Static Assets With Vite` dengan buka file `/resources/js/app.js` lalu sesuaikan kode program seperti di bawah ini. Vite akan merujuk pada path direktori yang kita definiskan untuk mengambil aset gambar/image yang kita butuhkan nantinya.
* Buat folder pada `/resources` dengan nama `images`. Letakkan aset gambar/image yang akan kita gunakan pada website kita pada folder tersebut.
* Buka file `View` bernama `welcome.blade.php`. Hapus seluruh kode program yang ada. Kemudian, letakkan dan arahkan file css dan javascript yang telah didefinisikan di atas, pada file view (blade) menggunakan Blade Directive `@vite()`. Panggil asset gambar/image dengan pendekatan Vite seperti di bawah ini.
* Jalankan Vite.
   * Untuk mode `development` (jalankan ini saja jika sedang development):
   * Atau untuk mode `production` (ketika akan deploy ke server):
* Pastikan `Vite Connected` melalui `Tab Console` seperti di bawah ini.
* Jika sudah berhasil maka ketika kita mengubah kode program pada file css, blade, ataupun javascript, maka browser akan melakukan `reload secara otomatis`.


## 3. Install Bootstrap dan Bootstrap Icons Terbaru pada Project Laravel

## 4. Praktik Laravel Routing

### 4.1. Praktik Basic Routing

### 4.2. Praktik View Route

### 4.3. Praktik Controller Route

### 4.4. Praktik Redirect Route

### 4.5. Praktik Route Parameter (Required Parameter)

### 4.6. Praktik Route Parameter (Optional Parameter)

### 4.7. Praktik Route With Regular Expression Constraints

### 4.8. Praktik Named Route

### 4.9. Praktik Route Priority

### 4.10. Praktik Fallback Routes

### 4.11. Praktik Route Groups (Route Prefixes & Route Name Prefixes)

### 4.12. Praktik View Route List

### 4.13. Praktik Route Caching

## 5. Tugas