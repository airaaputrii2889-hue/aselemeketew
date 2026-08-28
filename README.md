# 🎮 Game Tebak Angka

Sebuah game interaktif HTML5 untuk menebak angka rahasia dengan fitur-fitur menarik!

## 📋 Cara Bermain

1. **Mulai Game**: Game dimulai otomatis saat halaman dibuka
2. **Tebak Angka**: Masukkan angka yang Anda pikirkan di kolom input
3. **Ikuti Petunjuk**: Saya akan memberi tahu apakah angka Anda lebih tinggi atau lebih rendah
4. **Menang**: Tebak dengan benar sebelum percobaan habis!

## 🎯 Fitur Utama

### 3 Tingkat Kesulitan
- **Mudah**: Angka 1-50, 10 percobaan
- **Sedang**: Angka 1-100, 10 percobaan (default)
- **Sulit**: Angka 1-200, 15 percobaan

### Sistem Petunjuk Dinamis
- 🔥 **Sangat Dekat**: Jika selisih ≤ 5 angka
- 🌙 **Cukup Dekat**: Jika selisih ≤ 15 angka
- ❄️ **Masih Jauh**: Jika selisih ≤ 30 angka
- 🥶 **Sangat Jauh**: Jika selisih > 30 angka

### Sistem Penilaian
- Skor dihitung berdasarkan jumlah percobaan, waktu, dan tingkat kesulitan
- Semakin cepat dan sedikit percobaan = skor lebih tinggi
- Tingkat kesulitan yang lebih tinggi memberikan multiplier skor lebih besar

### Fitur Tambahan
- ✅ Validasi input otomatis
- 🔍 Deteksi angka duplikat
- 📊 Riwayat angka yang sudah ditebak
- ⏱️ Pencatat waktu
- 📱 Responsive design (mobile-friendly)
- 🎨 UI yang menarik dengan animasi

## 🚀 Cara Menggunakan

1. Buka file `index.html` di browser Anda
2. Pilih tingkat kesulitan (opsional, default: Sedang)
3. Masukkan angka yang Anda tebak
4. Tekan tombol "Tebak" atau Enter
5. Ikuti petunjuk sampai Anda menang atau kalah
6. Klik "Main Lagi" untuk permainan baru

## 📁 Struktur File

```
game-tebak-angka/
├── index.html      # File HTML utama
├── style.css       # Styling dan layout
├── script.js       # Logika game
└── README.md       # Dokumentasi
```

## 🛠️ Teknologi yang Digunakan

- **HTML5**: Struktur halaman
- **CSS3**: Styling dengan gradient dan animasi
- **JavaScript**: Logika game dan interaksi

## 💡 Tips Bermain

1. **Gunakan Binary Search**: Mulai dari angka tengah range untuk efisiensi maksimal
2. **Perhatikan Petunjuk**: Petunjuk warna dan emoji membantu Anda menentukan posisi angka
3. **Catat Angka**: Riwayat angka ditampilkan untuk membantu strategi Anda
4. **Challenge Diri**: Coba level kesulitan yang lebih tinggi untuk skor lebih besar

## 🎓 Pembelajaran

Game ini mendemonstrasikan konsep-konsep pemrograman:
- DOM Manipulation
- Event Handling
- Conditional Logic
- Random Number Generation
- Function Composition
- CSS Animations
- Responsive Design

## 📝 Lisensi

Bebas digunakan dan dimodifikasi untuk keperluan pribadi maupun komersial.

---

**Selamat Bermain! 🎮** 
Berapa skor tertinggi yang bisa Anda capai?
