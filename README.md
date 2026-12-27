# PMdec21 - Daftar Pahlawan (RecyclerView)

Nama  : Reysa Nailah
NPM   : 2409020236
Prodi : Teknologi Informasi

## Deskripsi
Aplikasi Android sederhana yang saya buat dengan Kotlin di Android Studio. Aplikasi ini menampilkan daftar 9 pahlawan nasional dalam bentuk kartu yang bisa di-scroll. Setiap kartu berisi foto, nama, dan deskripsi singkat pahlawan. Kalau salah satu kartu diklik, muncul pesan "Kamu memilih ..." di layar.

## Hasil
![Tampilan aplikasi](PM21dec.jpeg)

## File Utama
- `Hero.kt` : data class untuk menyimpan nama, deskripsi, dan foto
- `ListHeroAdapter.kt` : adapter untuk menampilkan setiap kartu di RecyclerView
- `MainActivity.kt` : menyiapkan data dan menampilkan daftar
- `activity_main.xml` : layout halaman utama (RecyclerView)
- `item_row_hero.xml` : layout satu kartu pahlawan
- `strings.xml` : data nama dan deskripsi pahlawan

## Cara Menjalankan
1. Buka project di Android Studio.
2. Sambungkan HP Android (USB debugging aktif) atau pakai emulator.
3. Klik tombol run (segitiga hijau).
