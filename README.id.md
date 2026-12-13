[English](README.md) | **Bahasa Indonesia**

# Makanan Maknyus

Makanan Maknyus adalah sistem pemesanan makanan berbasis web untuk restoran atau warung yang menyajikan masakan Indonesia. Pelanggan mendaftar, masuk, menelusuri menu, mengisi keranjang, melakukan checkout dengan memilih metode pembayaran dan jasa antar, serta melihat atau membatalkan pesanannya. Area admin yang terpisah memungkinkan staf mengelola menu, pesanan beserta status pengirimannya, dan pengguna terdaftar.

Proyek ini dibuat sebagai proyek mata kuliah di universitas, berupa aplikasi PHP klasik dengan halaman yang dirender di server di atas basis data MySQL: setiap halaman adalah berkas PHP yang membaca atau menulis ke basis data, dengan tampilan berbasis Bootstrap dan sedikit JavaScript untuk keranjang belanja.

## Tampilan

<p align="center">
  <img src="docs/screenshots/makanan-maknyus-1.webp" width="100%" alt="Makanan Maknyus" />
</p>
<p align="center">
  <img src="docs/screenshots/makanan-maknyus-2.webp" width="49%" alt="Makanan Maknyus" />
  <img src="docs/screenshots/makanan-maknyus-3.webp" width="49%" alt="Makanan Maknyus" />
</p>

## Fitur

### Sisi pelanggan

- Pendaftaran dengan pemeriksaan kolom kosong, kecocokan kata sandi, panjang kata sandi minimal 6, panjang nomor telepon minimal 10, email yang valid, serta email, nomor telepon, dan nama pengguna yang unik.
- Login dan logout dengan sesi PHP. Pengunjung yang belum masuk diarahkan ke halaman login ketika membuka halaman yang memerlukan akun.
- Halaman beranda dengan menu rekomendasi, dan halaman menu yang menampilkan semua hidangan beserta nama, deskripsi, harga, dan foto.
- Keranjang belanja pada tab di samping halaman menu. Keranjang disimpan di peramban (`localStorage`) sampai checkout.
- Checkout (`pemesanan.php`) dengan ringkasan pesanan, metode pembayaran (QRIS atau bayar di tempat), dan jasa antar yang diambil dari basis data (Gojek, Grab, Uber, Shopee Antar, TokoDelivery pada data contoh). Saat pesanan dibuat, program menyimpan pesanan, item-itemnya, dan catatan pengiriman.
- Halaman "My Orders" yang menampilkan pesanan pengguna, dengan opsi menghapus pesanan.

### Sisi admin (`admin/`)

- Login admin yang terpisah.
- Dasbor dengan jumlah hidangan, pengguna, dan pesanan, total pendapatan dari pesanan yang sudah terkirim, serta jumlah pengiriman yang sedang dalam perjalanan, sudah terkirim, atau dibatalkan.
- Pengelolaan menu: daftar, tambah (dengan unggah gambar), ubah, dan hapus hidangan.
- Pengelolaan pesanan: daftar pesanan, lihat detail pesanan, ubah status pengiriman (on the way, delivered, cancelled), dan hapus pesanan.
- Pengelolaan pengguna: daftar, ubah, dan hapus pengguna terdaftar.

## Teknologi

- PHP dengan `mysqli` (halaman dirender di server dan sesi)
- MySQL (skema dan data contoh di `Database/tubesbasdatfix.sql`)
- HTML, CSS (Bootstrap, Font Awesome, pustaka animasi), dan JavaScript (logika keranjang)
- Area admin memakai templat dasbor dengan jQuery dan pustaka grafik

## Basis data

Berkas SQL membuat tabel berikut: `users`, `admin`, `makanan` (hidangan), `orders`, `order_item`, `delivery`, dan `jasaantar` (jasa antar). Berkas ini juga mengisi 16 hidangan contoh, daftar jasa antar, satu pengguna contoh, dan satu akun admin. Kata sandi disimpan sebagai hash MD5, yang dapat diterima untuk demo mata kuliah tetapi sebaiknya diganti dengan `password_hash()` sebelum dipakai secara nyata.

## Struktur proyek

```
index.php                 halaman beranda
menu.php                  menu dan keranjang
pemesanan.php             checkout
orderan.php               pesanan milik pengguna
hapusorder.php            menghapus pesanan
login.php, registration.php, logout.php
Koneksi/koneksi.php       pengaturan koneksi basis data
Database/                 dump SQL (skema dan data contoh)
admin/                    halaman admin (dasbor, menu, pesanan, pengguna)
css/, js/, images/        gaya, skrip, foto hidangan, dan ikon
docs/screenshots/         tangkapan layar untuk README ini
```

## Memulai

### Prasyarat

Lingkungan PHP dan MySQL seperti XAMPP, Laragon, atau instalasi PHP dengan server MySQL.

### Pengaturan

1. Kloning repositori ke folder server web (untuk XAMPP, `htdocs`).
2. Buat basis data MySQL dan impor `Database/tubesbasdatfix.sql` ke dalamnya (phpMyAdmin atau baris perintah `mysql`).
3. Buka `Koneksi/koneksi.php` dan sesuaikan nama server, pengguna, kata sandi, dan nama basis data dengan basis data Anda. Berkas ini membawa nama basis data `tugascc` beserta penggunanya, sehingga buat keduanya atau ubah nilainya.
4. Jalankan Apache dan MySQL, lalu buka `http://localhost/<nama-folder>/` di peramban. Area admin berada di `http://localhost/<nama-folder>/admin/`.

## Konteks

Proyek mata kuliah di universitas (aplikasi web berbasis basis data). Dump SQL dibuat pada Januari 2025.
