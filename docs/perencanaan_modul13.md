# PERENCANAAN PRAKTIK APLIKASI TERINTEGRASI
## Praktikum Pemrograman Web - Pertemuan 13



Nama        : Sasta Tania Putri

NIM         : 2401020066

Mata Kuliah : Praktikum Pemrograman Web (INF11197)

Semester    : V

Repository  : https://github.com/SastaTaniaPutri/Praktikum\_Web\_2401020066



## 1. KASUS DAN KEBUTUHAN PENGGUNA



A. Deskripsi Kasus



Aplikasi yang dirancang adalah aplikasi katalog buku

laboratorium berbasis Laravel. Aplikasi digunakan oleh

petugas laboratorium sebagai admin untuk mengelola

data buku, sedangkan mahasiswa sebagai pembaca dapat

melihat, mencari, dan memfilter buku berdasarkan

judul maupun kategori.



Aplikasi dikembangkan dengan melanjutkan hasil

Praktikum 12, sehingga fitur login, dua peran pengguna,

dan CRUD buku tetap digunakan.



B. Analisis Kebutuhan Pengguna



1\. Admin (Petugas Laboratorium)



Masalah:

Daftar buku sulit ditelusuri ketika jumlah buku

semakin banyak.



Kebutuhan:

\- Melihat daftar buku.

\- Mencari buku berdasarkan judul.

\- Memfilter buku berdasarkan kategori.

\- Menambah data buku.

\- Mengubah data buku.

\- Menghapus data buku.



2\. Pembaca (Mahasiswa)



Masalah:

Mahasiswa membutuhkan cara yang lebih mudah untuk

menemukan buku berdasarkan judul atau kategori.



Kebutuhan:

\- Melihat daftar buku.

\- Mencari buku berdasarkan judul.

\- Memfilter buku berdasarkan kategori.

\- Tidak dapat menambah buku.

\- Tidak dapat mengubah buku.

\- Tidak dapat menghapus buku.



C. Matriks Kebutuhan dan Hak Akses



| Fitur | Admin | Pembaca |

|---|---|---|

| Login | Ya | Ya |

| Logout | Ya | Ya |

| Melihat daftar buku | Ya | Ya |

| Mencari buku | Ya | Ya |

| Filter kategori | Ya | Ya |

| Tambah buku | Ya | Tidak |

| Ubah buku | Ya | Tidak |

| Hapus buku | Ya | Tidak |



D. Batasan Sistem



1\. Aplikasi merupakan pengembangan dari Modul 12.

2\. Pengguna terdiri dari admin dan pembaca.

3\. Admin memiliki hak pengelolaan data buku.

4\. Pembaca hanya memiliki hak melihat dan mencari buku.

5\. Pencarian dilakukan berdasarkan judul buku.

6\. Filter dilakukan berdasarkan kategori.

7\. Tidak menambahkan fitur peminjaman buku.

8\. Tampilan menggunakan HTML tanpa CSS.





## 2. SKEMA DATABASE DAN RELASI



A. Entitas dan Atribut



1\. Tabel users



Atribut:

\- id: Primary Key.

\- name: Nama pengguna.

\- email: Email pengguna dan bersifat unik.

\- password: Password yang disimpan dalam bentuk hash.

\- role: Peran pengguna, yaitu admin atau pembaca.



Aturan:

Setiap pengguna memiliki satu peran. Admin dapat

mengelola buku, sedangkan pembaca hanya dapat

melihat dan mencari buku.



2\. Tabel kategoris



Atribut:

\- id: Primary Key.

\- nama: Nama kategori dan bersifat unik.



Aturan:

Satu kategori dapat memiliki banyak buku.



3\. Tabel bukus



Atribut:

\- id: Primary Key.

\- kode: Kode buku dan bersifat unik.

\- judul: Judul buku.

\- kategori\_id: Foreign Key yang mengacu pada

&#x20; kategoris.id.



Aturan:

Setiap buku harus memiliki satu kategori yang tersedia

pada tabel kategoris.



B. Hubungan Antar Tabel



1\. users digunakan untuk menyimpan identitas dan

&#x20;  peran pengguna aplikasi.

2\. kategoris memiliki relasi one-to-many dengan bukus.

3\. bukus memiliki relasi belongs-to dengan kategoris.

4\. Kolom kategori\_id pada bukus menjadi Foreign Key

&#x20;  yang mengacu pada id di kategoris.



C. Skema Relasi



users

\- id (PK)

\- name

\- email (UNIQUE)

\- password

\- role



kategoris

\- id (PK)

\- nama (UNIQUE)



bukus

\- id (PK)

\- kode (UNIQUE)

\- judul

\- kategori\_id (FK -> kategoris.id)

D. Rancangan Alur MVC



1\. Pembaca atau admin membuka halaman daftar buku

&#x20;  melalui GET /buku.



2\. Pengguna memasukkan kata kunci pencarian melalui

&#x20;  parameter cari pada URL, misalnya:

&#x20;  /buku?cari=Laravel



3\. Request diterima oleh BukuController@index.



4\. Controller melakukan validasi parameter pencarian

&#x20;  dan kategori\_id.



5\. Model Buku mengambil data menggunakan Eloquent

&#x20;  serta relasi Kategori.



6\. Hasil pencarian dikirim ke halaman:

&#x20;  resources/views/buku/index.blade.php



7\. Halaman menampilkan buku yang sesuai dengan

&#x20;  kata kunci dan kategori.



8\. Hak akses tetap mengikuti peran pengguna:

&#x20;  admin dapat melihat fungsi pengelolaan buku,

&#x20;  sedangkan pembaca hanya dapat melihat daftar buku.



9\. Apabila pembaca mencoba membuka /buku/create,

&#x20;  middleware auth dan can:kelola-buku menolak

&#x20;  permintaan dengan HTTP 403.

E. Tabel Alur MVC



| Langkah | Komponen | Hasil |

|---|---|---|

| Pembaca memasukkan cari=Laravel | GET /buku | Request pencarian |

| Pemeriksaan input | BukuController@index | Query tervalidasi |

| Pengambilan data | Model Buku dan Kategori | Hanya BK002 ditemukan |

| Penampilan data | buku/index.blade.php | Tabel satu baris tanpa aksi |

| Pemeriksaan akses tulis | auth dan can:kelola-buku | Pembaca mendapat 403 |





## 3. WIREFRAME HALAMAN PENCARIAN BUKU



A. Rancangan Tampilan Pembaca



Halaman pembaca dirancang agar mahasiswa dapat

mencari buku berdasarkan judul dan memfilter buku

berdasarkan kategori tanpa memiliki akses untuk

mengubah data buku.



Wireframe:



+-----------------------------------------------+

|              RANCANGAN DAFTAR BUKU            |

+-----------------------------------------------+

| Masuk sebagai Pembaca Uji (pembaca)           |

|                                               |

| \[Keluar]                                      |

|                                               |

| Cari Judul                                    |

| \[Laravel\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_]             |

|                                               |

| Kategori                                      |

| \[Semua                         v]             |

|                                               |

| \[Terapkan]                                    |

|                                               |

| Daftar Buku                                   |

| +----------+----------------+---------------+ |

| | Kode     | Judul          | Kategori      | |

| +----------+----------------+---------------+ |

| | BK002    | Belajar Laravel| Pemrograman   | |

| +----------+----------------+---------------+ |

+-----------------------------------------------+



B. Rancangan Tampilan Admin



Tampilan admin menggunakan form pencarian dan

filter kategori yang sama dengan pembaca.



Perbedaannya, admin memiliki kolom Aksi yang

berisi tautan Ubah dan tombol Hapus. Admin juga

tetap memiliki tautan Tambah Buku.



C. Keterangan Wireframe



1\. Bagian identitas menampilkan nama dan peran

&#x20;  pengguna yang sedang login.

2\. Tombol Keluar digunakan untuk mengakhiri sesi.

3\. Kolom Cari Judul digunakan untuk memasukkan

&#x20;  kata kunci pencarian buku.

4\. Pilihan Kategori digunakan untuk memfilter

&#x20;  buku berdasarkan kategori.

5\. Tombol Terapkan digunakan untuk menjalankan

&#x20;  pencarian dan filter.

6\. Tabel menampilkan kode, judul, dan kategori buku.

7\. Admin memperoleh kolom Aksi, sedangkan pembaca

&#x20;  tidak memperoleh fungsi tambah, ubah, dan hapus.



D. Contoh Hasil Rancangan



Ketika pembaca memasukkan kata kunci Laravel,

aplikasi direncanakan menampilkan satu buku:



Kode     : BK002

Judul    : Belajar Laravel

Kategori : Pemrograman



Catatan:

Wireframe ini merupakan rancangan tampilan yang

akan diimplementasikan pada Modul 14, bukan

screenshot aplikasi yang telah dijalankan.





## 4. BACKLOG PRAKTIK MODUL 14



Backlog merupakan daftar pekerjaan yang akan

dilaksanakan pada Praktikum Pemrograman Web

Pertemuan 14. Pekerjaan dilakukan secara bertahap

agar setiap fitur dapat diuji.



| No. | Langkah Praktik | Bukti Selesai |

|---|---|---|

| 1 | Membuat validasi parameter cari maksimal 100 karakter dan kategori\_id harus sesuai data kategori. | Input tidak valid ditolak dan input benar diterima. |

| 2 | Mengembangkan BukuController@index menggunakan Eloquent untuk pencarian dan filter kategori. | Pencarian Laravel hanya menampilkan BK002. |

| 3 | Memperbarui Blade daftar buku dengan form pencarian dan filter kategori. | Admin melihat kolom Aksi, pembaca tidak. |

| 4 | Menguji CRUD admin, larangan akses pembaca, dan relasi kategori. | Hasil pengujian dan matriks hak akses tercatat. |

| 5 | Melakukan commit perubahan dan menyusun laporan praktikum. | Riwayat Git dan bukti pengujian tersedia. |



A. Rencana Pengerjaan



1\. Memeriksa kembali struktur Model Buku dan Kategori.

2\. Menambahkan validasi input pencarian dan filter.

3\. Mengembangkan query Eloquent untuk mencari judul buku.

4\. Mengembangkan filter berdasarkan kategori.

5\. Memperbarui halaman daftar buku menggunakan Blade.

6\. Memastikan hak akses admin dan pembaca tetap berjalan.

7\. Melakukan pengujian berdasarkan kriteria penerimaan.

8\. Mencatat perubahan menggunakan Git dan GitHub.



B. Rencana Repository



Repository yang digunakan tetap repository

Praktikum Web individu yang sudah digunakan pada

pertemuan sebelumnya.



Repository:

https://github.com/SastaTaniaPutri/Praktikum\_Web\_2401020066



Pada Modul 14 direncanakan membuat branch:



praktik/filter-buku



Perubahan yang direncanakan hanya mencakup

BukuController@index, halaman daftar buku, serta

pengujian dan dokumentasi.





## 5. KRITERIA PENERIMAAN



Kriteria penerimaan digunakan untuk menentukan

apakah fitur yang direncanakan telah berjalan

sesuai kebutuhan pengguna.



1\. Pengujian pencarian judul buku



Diberikan data buku BK001 dengan judul Dasar PHP

dan BK002 dengan judul Belajar Laravel.

Ketika pengguna memasukkan kata kunci Laravel,

maka hanya buku BK002 yang ditampilkan.



2\. Pengujian filter kategori



Diberikan kategori Pemrograman yang memiliki

buku BK001 dan BK002.

Ketika pengguna memilih kategori Pemrograman,

maka kedua buku tersebut ditampilkan sesuai

data contoh modul.



3\. Pengujian pencarian kosong



Ketika pengguna membuka halaman daftar buku tanpa

memasukkan kata kunci pencarian, maka aplikasi

menampilkan seluruh buku yang dapat diakses

sesuai filter kategori yang dipilih.



4\. Pengujian validasi pencarian



Ketika pengguna memasukkan kata kunci lebih dari

100 karakter, maka aplikasi menolak input tersebut

dan menampilkan pesan validasi.



5\. Pengujian kategori tidak valid



Ketika pengguna mengirim kategori\_id yang tidak

tersedia pada tabel kategoris, maka aplikasi

menolak input dan tidak menerapkan filter yang

tidak valid.



6\. Pengujian hak akses pembaca



Ketika pembaca membuka halaman daftar buku,

maka daftar buku dapat ditampilkan tanpa tombol

Tambah, Ubah, dan Hapus. Apabila pembaca mencoba

mengakses /buku/create secara langsung, aplikasi

memberikan respons HTTP 403.



7\. Pengujian hak akses admin



Ketika admin membuka halaman daftar buku,

maka admin dapat menggunakan pencarian,

filter kategori, serta tetap memiliki akses

untuk menambah, mengubah, dan menghapus buku.



B. Contoh Skenario Penerimaan



Diberikan:

Akun pembaca dan data buku BK001 serta BK002.



Ketika:

Pembaca membuka alamat:



GET /buku?cari=Laravel



Maka:

Aplikasi hanya menampilkan buku BK002

dengan judul Belajar Laravel.



Tampilan pembaca tidak menampilkan kolom Aksi

atau fungsi tambah, ubah, dan hapus.





## 6. CATATAN KONSULTASI DAN REVISI RANCANGAN



A. Catatan Konsultasi



Tanggal konsultasi:

Belum dilaksanakan pada saat penyusunan rancangan.



Pihak yang memberikan masukan:

Belum ada konsultasi yang tercatat.



Masukan:

Belum ada masukan dari dosen karena konsultasi

belum dilaksanakan.



Tindak lanjut:

Rancangan disiapkan untuk dikonsultasikan kepada

dosen pengampu. Apabila terdapat masukan, rancangan

akan diperbaiki sesuai hasil konsultasi.



B. Riwayat Revisi Rancangan



| Versi | Bagian | Perubahan | Alasan |

|---|---|---|---|

| 1 | Rancangan awal | Menentukan kebutuhan admin dan pembaca, fitur pencarian judul, serta filter kategori. | Menyesuaikan kebutuhan aplikasi katalog buku pada Modul 13. |

| 2 | Backlog dan kriteria penerimaan | Menambahkan batas validasi pencarian maksimal 100 karakter, pemeriksaan kategori\_id, dan skenario hasil pencarian Laravel yang menampilkan BK002. | Hasil pemeriksaan mandiri agar rancangan lebih terukur dan dapat diuji pada Modul 14. |



Catatan:

Revisi versi 2 merupakan hasil pemeriksaan mandiri

terhadap rancangan, bukan hasil konsultasi dosen.




