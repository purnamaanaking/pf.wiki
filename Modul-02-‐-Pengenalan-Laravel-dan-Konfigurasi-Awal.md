Pada praktikum kali ini kita akan fokus melakukan instalasi dan setup seluruh kebutuhan untuk memulai belajar pemrograman php dengan framework Laravel. Mulai dari install XAMPP, Composer, sampai install sebuah project Laravel. Kegiatan ini dilakukan agar mahasiswa siap untuk belajar Laravel dengan komputer / laptop masing-masing.

## 1. Install dan Jalankan XAMPP

* Download `XAMPP` pada link berikut: https://www.apachefriends.org/download.html
* Jalankan installer
* Jalankan `XAMPP Control Panel`

  <img width="500" alt="Screen Shot 2023-07-12 at 11 16 55" src="https://github.com/purnamaanaking/pf/assets/1115211/b9152c48-a50a-44ac-8155-f257d9bd80bd">

* Jalankan `PHPMyAdmin` (MySQL Client) dengan mengakses URL pada browser: http://localhost/phpmyadmin

## 2. Install dan Jalankan Visual Studio Code

* Download `Visual Studio Code` pada link berikut: https://code.visualstudio.com/download
* Jalankan `Visual Studio Code`
* Install `Laravel Extension Pack`

  <img width="679" alt="Screen Shot 2023-07-12 at 11 18 30" src="https://github.com/purnamaanaking/pf/assets/1115211/bc0507e7-ae2a-4078-b0f9-63320768dd69">


## 3. Install dan Jalankan Composer

* Download `Composer` pada link berikut: https://getcomposer.org/download/ (bagian Windows Installer)
* Jalankan installer:
* Buka `Command Prompt` kemudian jalankan perintah composer untuk memastikan proses instalasi telah berhasil.

## 4. Install dan Jalankan Project Laravel (Via Composer)

* Jika komputer Anda sudah terinstal `PHP` dan `Composer`, Anda dapat membuat proyek Laravel baru dengan menggunakan Composer secara langsung.
* Setelah aplikasi dibuat, Anda dapat memulai `Local Development Server` Laravel menggunakan perintah `serve` dari Artisan CLI:

```bash
composer create-project laravel/laravel exampleApp
```

```bash 
cd exampleApp
```

```bash
php artisan serve
```

* Akses web laravel dengan URL http://localhost:800/ via browser. Hasilnya adalah sebagai berikut:

  <img width="682" alt="Screen Shot 2023-07-12 at 11 25 44" src="https://github.com/purnamaanaking/pf/assets/1115211/668e3712-66bf-4f89-b4ad-4725946d8b87">

## 5. Install dan Jalankan Project Laravel (Via Laravel Installer)

* Anda dapat menginstal `Laravel Installer` sebagai global Composer dependency.

```bash
composer global require laravel/installer
```

```bash
laravel new exampleApp
```

```bash
cd exampleApp
```

```bash
php artisan serve
``` 

* Pastikan untuk menempatkan direktori `/bin` Composer di seluruh sistem di `$PATH` Anda agar eksekusi laravel dapat ditemukan oleh sistem Anda. Direktori ini ada di lokasi yang berbeda berdasarkan sistem operasi Anda.

   <img width="629" alt="Screen Shot 2023-07-12 at 11 32 15" src="https://github.com/purnamaanaking/pf/assets/1115211/5272eb6c-a8ed-4af5-aae2-fd316effa3a2">


## 6. Tugas

1. Praktekkan seluruh poin praktikum yang ada di atas secara `INDIVIDU`.
2. Dokumentasikan hasil praktikum tersebut `(screenshot proses dan hasil instalasi)` dalam bentuk Laporan Praktikum.
3. Kumpulkan Laporan Praktikum yang telah dibuat di dalam praktikum via E-Learning dalam format `.pdf` paling lambat sebelum jadwal praktikum minggu depan.