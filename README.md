# 📱 Digital Village Mobile App

Aplikasi **Digital Village Mobile App** merupakan aplikasi berbasis **Flutter** yang dikembangkan untuk memberikan akses layanan dan informasi desa secara **mobile** kepada masyarakat.

Aplikasi ini terintegrasi dengan **backend Laravel Digital Village** melalui API sehingga pengguna dapat mengakses berbagai informasi desa secara langsung dari perangkat smartphone. Dengan adanya aplikasi ini, masyarakat dapat memperoleh informasi desa, berita terbaru, serta berbagai layanan desa dengan lebih mudah dan cepat.

Project ini dikembangkan sebagai bagian dari **pengembangan sistem Digital Village berbasis mobile** serta sebagai latihan dalam membangun aplikasi **cross-platform menggunakan Flutter** yang terhubung dengan **REST API Laravel**.

---

# 🚀 Features

Beberapa fitur utama dalam aplikasi ini antara lain:

### 🏡 Informasi Desa
Menampilkan informasi mengenai profil desa seperti sejarah desa, visi misi, dan struktur organisasi.

### 📰 Berita Desa
Masyarakat dapat membaca berita terbaru mengenai kegiatan dan informasi desa yang diambil dari backend Laravel.

### 📢 Pengumuman Desa
Menampilkan berbagai pengumuman penting dari pemerintah desa kepada masyarakat.

### 📷 Galeri Desa
Menampilkan dokumentasi kegiatan desa dalam bentuk gambar.

### 🔗 Integrasi API Laravel
Aplikasi mengambil data secara langsung dari **API backend Laravel Digital Village**.

### 📱 Cross Platform Mobile App
Aplikasi dapat berjalan pada berbagai perangkat **Android maupun iOS** menggunakan Flutter.

---

# 🛠 Tech Stack

Teknologi yang digunakan dalam pengembangan aplikasi ini:

| Technology | Description |
|-----------|-------------|
| Flutter | Framework pengembangan aplikasi mobile |
| Dart | Bahasa pemrograman Flutter |
| Laravel API | Backend service untuk data desa |
| HTTP API | Komunikasi data antara mobile app dan server |
| Android Studio / VS Code | IDE pengembangan |

---

# 📂 Project Structure

Struktur folder utama pada project:

```
digital-village-flutter
│
├── lib
│   ├── models
│   ├── pages
│   ├── services
│   └── widgets
│
├── assets
│   ├── images
│   └── icons
│
├── android
├── ios
└── README.md
```

---

# ⚙️ Installation

Ikuti langkah berikut untuk menjalankan project secara lokal.

### 1. Clone repository

```
git clone https://github.com/username/digital-village-flutter.git
```

### 2. Masuk ke folder project

```
cd digital-village-flutter
```

### 3. Install dependency

```
flutter pub get
```

### 4. Jalankan aplikasi

```
flutter run
```

Pastikan perangkat **Android Emulator atau Smartphone** sudah terhubung.

### 5. Hubungkan dengan API Laravel

Pastikan backend **Laravel Digital Village API** sudah berjalan dan endpoint API telah disesuaikan pada file konfigurasi aplikasi.

---

# 📸 Application Preview

Tambahkan screenshot aplikasi pada folder `images`.

```
![Home Page](images/home.png)
![Berita Desa](images/berita.png)
![Detail Berita](images/detail-berita.png)
```

---

# 📡 API Integration

Aplikasi ini mengambil data dari backend Laravel melalui beberapa endpoint API.

Contoh endpoint:

### Get Village Information
```
GET /api/village
```

### Get News
```
GET /api/news
```

### Get Announcements
```
GET /api/announcements
```

---

# 🎯 Project Goals

Tujuan utama dari pengembangan aplikasi ini:

- Memberikan akses informasi desa melalui aplikasi mobile
- Mengintegrasikan aplikasi mobile dengan backend Laravel
- Mendukung digitalisasi layanan desa
- Mengembangkan keterampilan pengembangan aplikasi mobile menggunakan Flutter
- Membangun sistem informasi desa berbasis mobile

---
