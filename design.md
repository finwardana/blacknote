# Desain Antarmuka BlackNote

## Arah Produk

BlackNote adalah aplikasi pencatatan pribadi yang terasa tenang, cepat, dan fokus. Seluruh pengalaman dirancang untuk orientasi portrait 9:16 dan penggunaan satu tangan, dengan hierarki visual yang kuat, area sentuh lega, serta pola navigasi yang mengikuti kebiasaan aplikasi iOS modern.

## Screen List

| Layar | Konten utama | Fungsi |
|---|---|---|
| Beranda | Header BlackNote, pencarian, filter kategori, daftar kartu catatan, tombol tambah melayang | Melihat, mencari, membuka, dan menghapus catatan |
| Editor Catatan | Judul, isi catatan, toolbar lampiran, preview gambar, tombol simpan | Membuat atau mengedit catatan dan menambahkan gambar dari galeri |
| Detail Catatan | Judul, metadata waktu, isi, gambar, menu tindakan | Membaca catatan dan masuk ke mode edit |
| Favorit | Daftar catatan yang ditandai favorit | Akses cepat ke catatan penting |
| Pengaturan | Preferensi tema, statistik lokal, informasi aplikasi | Mengelola preferensi sederhana tanpa akun |

## Struktur Beranda

Beranda menggunakan latar hitam pekat `#090A0C`, header dengan judul besar “BlackNote” dan subjudul jumlah catatan. Kolom pencarian berbentuk kapsul memakai `#15171B`, border tipis `#292D35`, ikon pencarian, dan placeholder “Cari catatan”. Kartu catatan memakai permukaan `#15171B`, radius 18, padding 16, judul putih, cuplikan abu-abu, waktu kecil, serta aksen ungu elektrik `#A78BFA` untuk indikator kategori atau favorit.

Daftar memakai `FlatList` agar tetap ringan ketika catatan bertambah. Tombol tambah melayang berada di kanan bawah di atas tab bar, berukuran minimal 56 dp, berwarna `#A78BFA`, berisi ikon plus hitam, dan memberikan umpan balik skala ringan saat ditekan.

## Editor Catatan

Editor dibuka sebagai layar penuh. Tombol kembali berada di kiri atas, sedangkan tombol “Simpan” berada di kanan atas. Judul menggunakan ukuran 26–30 pt dan isi menggunakan ukuran 17 pt dengan line-height longgar. Toolbar bawah menyediakan tombol gambar, checklist sederhana, dan hapus lampiran. Ketika gambar dipilih, gambar ditampilkan sebagai preview dengan rasio terjaga, tombol hapus kecil, dan label aksesibilitas yang jelas.

## Key User Flows

1. Pengguna membuka Beranda, menekan tombol tambah, mengisi judul dan isi, menekan ikon gambar, memilih satu foto dari galeri, lalu menekan “Simpan”. Catatan baru muncul di bagian teratas daftar.
2. Pengguna mengetuk kartu catatan untuk membuka Detail Catatan, menekan “Edit”, mengubah isi atau mengganti gambar, lalu menyimpan perubahan.
3. Pengguna mengetuk kolom pencarian dan mengetik kata kunci. Daftar menyaring judul serta isi secara langsung dan menampilkan keadaan kosong bila tidak ada hasil.
4. Pengguna menekan lama atau membuka menu kartu untuk menghapus catatan. Aplikasi menampilkan konfirmasi sebelum penghapusan permanen.
5. Pengguna menekan ikon bintang pada kartu untuk memasukkan atau mengeluarkan catatan dari Favorit.

## Warna dan Tipografi

| Token | Nilai | Penggunaan |
|---|---|---|
| Background | `#090A0C` | Latar utama |
| Surface | `#15171B` | Kartu, input, panel |
| Surface elevated | `#1D2026` | Toolbar dan modal |
| Foreground | `#F5F7FA` | Teks utama |
| Muted | `#8B929E` | Metadata dan placeholder |
| Border | `#292D35` | Pemisah dan outline |
| Primary | `#A78BFA` | Tombol utama dan aksen |
| Danger | `#FB7185` | Aksi hapus |

Tipografi menggunakan sistem font native agar hasil Android tetap tajam dan cepat. Judul memakai bobot semibold, isi memakai regular, dan metadata memakai ukuran kecil dengan kontras yang tetap terbaca.

## Prinsip Aksesibilitas

Semua tombol interaktif memiliki area sentuh sekurang-kurangnya 44–48 dp, ikon tidak menjadi satu-satunya penanda tindakan, input memiliki label aksesibilitas, dan kontras teks terhadap latar dijaga tinggi. Fungsi utama tidak bergantung pada gesture tersembunyi.
