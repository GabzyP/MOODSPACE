# 🎭 MoodSpace

**MoodSpace** adalah platform streaming berbasis web yang digerakkan oleh emosi yang terinspirasi dari film *Inside Out 2*. Pengguna memilih salah satu dari 9 karakter emosi, lalu platform menyajikan musik, video, dan quotes yang sesuai dengan suasana hati mereka.

Versi ini merupakan peningkatan signifikan dari versi statis sebelumnya, versi ini dibangun penuh sebagai aplikasi **full-stack dinamis** dengan PHP, MySQL, dan Cloudinary, lengkap dengan sistem autentikasi, interaksi sosial, dan manajemen konten.

---

## 🛠️ Tech Stack

| Layer | Teknologi |
|---|---|
| Backend | PHP 8.2, MySQL |
| Frontend | HTML5, CSS3, JavaScript |
| Media Storage | Cloudinary |
| Font | Sora |
| Icons | Font Awesome 6.4 |
| UI Extras | Alpine.js, Tippy.js, Animate.css |
| Dependency Manager | Composer |

---

## 📂 Struktur Repositori

```text
Project-Pemrograman-Web-Mood-Space/
│
├── assets/
│   ├── logo.png                  # Logo MoodSpace
│   ├── mood/                     # Icon 9 karakter emosi (PNG)
│   └── uploads/                  # Avatar pengguna (di-gitignore)
│
├── index.php                     # Halaman utama — mood selector + konten (video/musik/quotes)
├── login.php                     # Halaman login
├── register.php                  # Halaman registrasi
├── logout.php                    # Handler logout sesi
├── profile.php                   # Halaman profil pengguna & kreator
├── profile_media_modals.php      # Komponen modal video & quote untuk profil
├── messages.php                  # Halaman pesan langsung (DM) antar pengguna
├── upload_konten.php             # Form upload konten (khusus kreator)
│
├── api_action.php                # API: like, favorite, follow (toggle)
├── api_follows.php               # API: daftar following/followers
├── api_komentar.php              # API: GET & POST komentar konten
├── api_messages.php              # API: kirim & terima pesan langsung
├── api_search.php                # API: pencarian pengguna live
│
├── koneksi.php                   # Koneksi database MySQLi
├── cloudinary.config.php         # Konfigurasi Cloudinary (di-gitignore)
├── moodspace_db.sql              # Dump database lengkap (schema + data awal)
│
├── style.css                     # Stylesheet utama (dark glassmorphism)
├── script.js                     # JavaScript utama
│
├── composer.json                 # Dependensi PHP (Cloudinary SDK)
└── .gitignore                    # File/folder yang dikecualikan dari repo
```

---

## 🗄️ Skema Database (`moodspace_db`)

| Tabel | Fungsi |
|---|---|
| `users` | Data akun: email, password, role (creator/user), bio, avatar |
| `konten_mood` | Konten (video, musik, quote): mood, judul, file_url, cover_url, Cloudinary public_id |
| `likes` | Relasi like pengguna ↔ konten |
| `favorites` | Relasi favorit pengguna ↔ konten |
| `follows` | Relasi follow antar pengguna |
| `komentar` | Komentar pada konten |
| `messages` | Pesan langsung antar pengguna |

---

## ✨ Fitur Utama

### 🎨 Mood-Driven Platform
- Pilih dari **9 emosi Inside Out 2**: Joy, Sadness, Anger, Disgust, Fear, Anxiety, Ennui, Embarrassment, Envy
- Setiap mood mengubah warna tema UI secara dinamis via CSS variable `--mood-color`
- Tagline unik muncul untuk setiap mood

### 📺 Konten Berdasarkan Mood
- **Tab Video** — Pemutar video dengan modal fullscreen, navigasi next/prev, dan panel komentar slide-in yang bisa di-expand
- **Tab Musik** — Music player dengan cover album, info kreator, durasi, dan panel komentar
- **Tab Quotes** — Galeri masonry dengan slide-in detail panel dan sistem komentar

### 👤 Sistem Autentikasi
- Register & login berbasis email/password
- Password di-hash dengan `bcrypt` (`password_hash`)
- Proteksi sesi PHP — semua halaman utama membutuhkan login

### 🧑‍🎤 Profil & Peran Pengguna
- Dua role: **creator** (bisa upload & tampil di profil konten) dan **user** biasa
- Halaman profil menampilkan: avatar, bio, following/followers count, badge role
- Tab profil: **Konten** (untuk kreator), **Favorit**, dan **Disukai**
- Edit profil (username, display name, bio, foto avatar)
- Modal following/followers dengan list pengguna yang bisa diklik

### 📤 Upload Konten (Kreator)
- Upload **video** (YouTube Video ID), **musik** (file audio + cover image), atau **quote** (gambar)
- File diunggah ke **Cloudinary** via PHP SDK
- Validasi tipe file, ukuran, dan mood sebelum disimpan

### ❤️ Interaksi Sosial
- **Like** & **Favorite** konten (toggle, real-time via AJAX)
- **Follow/Unfollow** pengguna (toggle langsung dari card konten atau halaman profil)
- **Komentar** pada setiap konten (video, musik, quotes) load & kirim via AJAX (`api_komentar.php`)
- **Pesan Langsung (DM)** — chat real-time-like antar pengguna (`messages.php`)

### 🔍 Pencarian Pengguna
- Live search di navbar — ketik nama/username, dropdown muncul otomatis
- Hasil menampilkan avatar, display name, username, dan badge role

### 📱 Sidebar & Navigasi
- Sidebar slide-in (hamburger menu) untuk navigasi mood & tab
- Navbar responsif dengan avatar profil dan ikon notifikasi pesan
- Tooltip interaktif via Tippy.js

---

## 🚀 Cara Menjalankan (Lokal)

### Persyaratan
- PHP 8.2+
- MariaDB / MySQL
- Composer
- Web server lokal: **XAMPP** / **Laragon** / **WAMP**
- Akun [Cloudinary](https://cloudinary.com) (untuk upload media)

### Langkah Instalasi

**1. Clone repositori**
```bash
git clone https://github.com/GabzyP/Project-Pemrograman-Web-Mood-Space.git
cd Project-Pemrograman-Web-Mood-Space
```

**2. Install dependensi PHP**
```bash
composer install
```

**3. Import database**

Buka phpMyAdmin (atau MySQL CLI), buat database bernama `moodspace_db`, lalu import:
```bash
mysql -u root -p moodspace_db < moodspace_db.sql
```

**4. Buat file konfigurasi Cloudinary**

Buat file `cloudinary.config.php` di root proyek (file ini di-gitignore):
```php
<?php
require 'vendor/autoload.php';

\Cloudinary\Configuration\Configuration::instance([
    'cloud' => [
        'cloud_name' => 'YOUR_CLOUD_NAME',
        'api_key'    => 'YOUR_API_KEY',
        'api_secret' => 'YOUR_API_SECRET',
    ],
    'url' => ['secure' => true]
]);
```

**5. Sesuaikan koneksi database**

Edit `koneksi.php` jika konfigurasi MySQL lokal kamu berbeda:
```php
$host = "localhost";
$user = "root";
$pass = "";
$db   = "moodspace_db";
```

**6. Jalankan aplikasi**

Letakkan folder proyek di direktori `htdocs` (XAMPP) atau `www` (Laragon), lalu akses:
```
http://localhost/Project-Pemrograman-Web-Mood-Space/
```

---

## 👥 Anggota Kelompok

| Nama | Username | NIM |
|---|---|---|
| Gabriel Glenn Peter Pardede | gabuzy | 241712041 |
| Rahma Zulaikha Lubis | rahma | 241712005 |
| Kezia Arneta Patricia Manurung | kezia | 241712035 |
| Adeptri Sagala| adeptri | 241712024 |
| Ruth Angelia Sihombing| angel | 241712012 |

---

**MoodSpace *Feel it. Stream it.*** 🎭
