Pada praktikum kali ini kita akan mulai mempelajari tentang salah satu framework CSS yaitu Bootstrap. Penerapan fitur bootstrap diberikan dan dikemas dalam bentuk studi kasus tertentu. Kegiatan ini dilakukan agar mahasiswa mampu membangun website sederhana dengan mendayagunakan fitur-fitur bootstrap yang ada.

Studi kasus yang diberikan adalah membuat atau meng-cloning website bootstrap menggunakan framework bootstrap. Hasil akhir yang diinginkan adalah sebuah tampilan website seperti di bawah ini.

<img width="505" alt="Screen Shot 2023-07-09 at 16 48 25" src="https://github.com/purnamaanaking/pf/assets/1115211/18aa1521-6da0-47d8-9f2c-15e3e046b3b2">

## Install dan Jalankan Visual Studio Code

* Download Visual Studio Code pada link berikut: https://code.visualstudio.com/download
* Jalankan Visual Studio Code

<img width="503" alt="Screen Shot 2023-07-09 at 16 49 15" src="https://github.com/purnamaanaking/pf/assets/1115211/d9a767b6-b7d9-414f-b3f0-0a4fcdcc524f">

## Struktur Direktori

* Buat struktur direktori project sesuai dengan gambar di bawah ini.

* <img width="151" alt="Screen Shot 2023-07-09 at 16 50 01" src="https://github.com/purnamaanaking/pf/assets/1115211/a6fdc0e3-c62d-4964-a81b-97d0956f8984">

## Struktur Dasar HTML dengan Bootstrap via CDN

* Buka file `index.html`, kemudian terapkan kode struktur dasar HTML di bawah ini.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bootstrap Clone</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha2/dist/css/bootstrap.min.css">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.6.0/font/bootstrap-icons.css">
    <link rel="stylesheet" href="assets/css/style.css">
</head>
<body>
    
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

## Navbar Section

* Praktekkan kode HTML di bawah ini pada file `index.html` yang telah dibuat. Letakkan di dalam block tag `<body>`.



```html
<!-- Navbar -->
<nav class="navbar fixed-top navbar-expand-lg bg-purple" data-bs-theme="dark">
    <!-- Container -->
    <div class="container py-2 px-4">
        <!-- Navbar Brand -->
        <a href="#" class="navbar-brand mb-0 h1">
            <img class="img-fluid" src="assets/images/logo-white.svg" alt="logo" style="width: 40px;">
        </a>
        
        <!-- Navbar Toggler -->
        <button type="button" class="navbar-toggler" data-bs-toggle="offcanvas" data-bs-target="#offcanvasNavbar">
            <span class="navbar-toggler-icon"></span>
        </button>
        
        <!-- Offcanvas -->
        <div class="offcanvas offcanvas-end bg-purple" id="offcanvasNavbar">
            <!-- Offcanvas Header -->
            <div class="offcanvas-header pb-0 px-4">
                <h5 class="offcanvas-title text-white" id="offcanvasNavbarLabel">Bootstrap</h5>
                <button type="button" class="btn-close" data-bs-dismiss="offcanvas" aria-label="Close"></button>
            </div>

            <!-- Offcanvas Body -->
            <div class="offcanvas-body pt-0 px-4">
                <hr class="d-md-none text-white-50"> <!-- Horizontal Line -->

                <!-- Top Menu -->
                <ul class="navbar-nav flex-row flex-wrap">
                    <li class="nav-item col-6 col-md-auto"><a href="#" class="nav-link active">Docs</a></li>
                    <li class="nav-item col-6 col-md-auto"><a href="#" class="nav-link">Examples</a></li>
                    <li class="nav-item col-6 col-md-auto"><a href="#" class="nav-link">Icons</a></li>
                    <li class="nav-item col-6 col-md-auto"><a href="#" class="nav-link">Themes</a></li>
                    <li class="nav-item col-6 col-md-auto"><a href="#" class="nav-link">Blog</a></li>
                </ul>

                <hr class="d-md-none text-white-50"> <!-- Horizontal Line -->
                
                <!-- Sosial Media  -->
                <ul class="navbar-nav flex-row flex-wrap ms-md-auto">
                    <li class="nav-item col-6 col-md-auto">
                        <a href="#" class="nav-link active">
                            <i class="bi-github"></i><small class="ms-2 d-md-none">Github</small>
                        </a>
                    </li>
                    <li class="nav-item col-6 col-md-auto">
                        <a href="#" class="nav-link active">
                            <i class="bi-twitter"></i><small class="ms-2 d-md-none">Twitter</small>
                        </a>
                    </li>
                    <li class="nav-item col-6 col-md-auto">
                        <a href="#" class="nav-link active">
                            <i class="bi-slack"></i><small class="ms-2 d-md-none">Slack</small>
                        </a>
                    </li>
                    <li class="nav-item col-12 col-lg-auto">
                        <div class="vr d-none d-lg-flex h-100 mx-lg-2 text-white"></div>
                        <hr class="d-lg-none my-2 text-white-50">
                    </li>
                    <li class="nav-item">
                        <!-- Dropdown -->
                        <div class="dropdown" data-bs-theme="light">
                            <button type="button" class="btn nav-link text-white dropdown-toggle" data-bs-toggle="dropdown" aria-expanded="false">
                                <span class="d-lg-none">Bootstrap</span> v5.3
                            </button>
                            <ul class="dropdown-menu dropdown-menu-end">
                                <li><h6 class="dropdown-header">v5 releases</h6></li>
                                <li><button class="dropdown-item active bg-purple" type="button"><small>Latest (5.3.x) <i class="bi-check"></i></small></button></li>
                                <li><button class="dropdown-item" type="button"><small>v5.2.3</small></button></li>
                                <li><button class="dropdown-item" type="button"><small>v5.1.3</small></button></li>
                                <li><button class="dropdown-item" type="button"><small>v5.0.2</small></button></li>
                                <li><hr class="dropdown-divider"></li>
                                <li><h6 class="dropdown-header">Previous releases</h6></li>
                                <li><button class="dropdown-item" type="button"><small>v4.6.x</small></button></li>
                                <li><button class="dropdown-item" type="button"><small>v3.4.1</small></button></li>
                                <li><button class="dropdown-item" type="button"><small>v2.3.2</small></button></li>
                                <li><hr class="dropdown-divider"></li>
                                <li><button class="dropdown-item" type="button"><small>All versions</small></button></li>
                            </ul>
                        </div>
                    </li>
                    <li class="nav-item col-12 col-lg-auto">
                        <div class="vr d-none d-lg-flex h-100 mx-lg-2 text-white"></div>
                        <hr class="d-lg-none my-2 text-white-50">
                    </li>
                    <li class="nav-item">
                        <!-- Dropdown -->
                        <div class="dropdown" data-bs-theme="light">
                            <button type="button" class="btn nav-link text-white dropdown-toggle" data-bs-toggle="dropdown" aria-expanded="false">
                                <i class="bi-brightness-high-fill"></i><span class="d-lg-none">Toggle theme</span>
                            </button>
                            <ul class="dropdown-menu dropdown-menu-end">
                                <li><button class="dropdown-item active bg-purple" type="button"><small><i class="bi-brightness-high-fill me-2"></i>Light</small></button></li>
                                <li><button class="dropdown-item" type="button"><small><i class="bi-moon-stars-fill me-2"></i>Dark</small></button></li>
                                <li><button class="dropdown-item" type="button"><small><i class="bi-circle-half me-2"></i>Auto</small></button></li>
                            </ul>
                        </div>
                    </li>
                </ul>
            </div>
        </div>
    </div>
</nav>
```

## Main Section

* Praktekkan kode HTML di bawah ini pada file `index.html` yang telah dibuat. Letakkan di dalam block tag `<body>`.

## Bootstrap Icons Section

* Praktekkan kode HTML di bawah ini pada file `index.html` yang telah dibuat. Letakkan di dalam block tag `<body>`.

## Bootstrap Themes Section

* Praktekkan kode HTML di bawah ini pada file `index.html` yang telah dibuat. Letakkan di dalam block tag `<body>`.

## Footer Section

* Praktekkan kode HTML di bawah ini pada file `index.html` yang telah dibuat. Letakkan di dalam block tag `<body>`.

## File CSS

* Praktekkan kode CSS di bawah ini pada file `style.css` yang telah dibuat.

## Tugas

1. Praktekkan seluruh poin praktikum yang ada di atas secara `INDIVIDU`.
2. Implementasikan Bootstrap pada sebuah project web statis sederhana.
* * Bisa berupa web personal, company profile, atau cloning website yang sudah ada sebelumnya.
* * Minimal 1 halaman web.
* * Dilakukan secara `INDIVIDU`.
3. Dokumentasikan hasil praktikum dan soal no.2 tersebut `(screenshot kode program, output pada browser, penjelasan kode program yang ditulis)` dalam bentuk Laporan Praktikum.
4. Kumpulkan Laporan Praktikum `(.pdf)` dan file HTML yang telah dibuat di dalam praktikum + tugas praktikum (no. 2) via E-Learning dalam format `.zip` paling lambat sebelum jadwal praktikum minggu depan.
