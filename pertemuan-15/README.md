# pertemuan-15
# P15 - Laporan Lanjutan, Pencetakan, dan Penguatan Arsitektur MVC

## A. Validasi Baseline P14

| Komponen | Hasil Pemeriksaan | Status |
| :--- | :--- | :--- |
| Sumber artefak P14 | Folder dan berkas hasil praktikum P14 lengkap serta dapat diakses. | Sesuai |
| Workspace dan konfigurasi | Konfigurasi proyek dan environment lokal sudah diatur dengan benar. | Sesuai |
| Struktur aplikasi dan MVC | Pemisahan folder Model, View, dan Controller sudah rapi sesuai pola MVC. | Sesuai |
| Koneksi basis data | Koneksi aplikasi ke database berhasil tanpa pesan error. | Sesuai |
| Route Laporan Sewa | Routing untuk halaman Laporan Sewa terdaftar dan mengarah ke controller yang tepat. | Sesuai |
| Controller Laporan Sewa | Controller mampu menangani request dan mengirimkan data ke view dengan benar. | Sesuai |
| Model pengolahan laporan | Query pengambilan dan pengolahan data laporan berjalan sesuai kebutuhan. | Sesuai |
| View Laporan Sewa | Halaman Laporan Sewa tampil dengan baik dan menampilkan data yang akurat. | Sesuai |
| Fitur P1–P14 | Seluruh fitur dasar dari pertemuan 1 sampai 14 masih berfungsi normal. | Sesuai |
| Pengujian kondisi awal | Aplikasi telah dijalankan dan diuji secara lokal tanpa kendala teknis. | Sesuai |

**Temuan dan perbaikan:**

- Tidak ada

**Status Baseline P14:** Siap Digunakan

**Catatan:**

- Seluruh komponen baseline P14 telah tervalidasi dan siap digunakan sebagai dasar pengembangan materi P15.

B. Analisis Kebutuhan Laporan Lanjutan dan Pencetakan
### B.1. Kebutuhan Laporan Lanjutan
Pengembangan P15 melanjutkan fitur Laporan Sewa P14 dengan
mempertahankan penyaringan berdasarkan periode.
Informasi yang disajikan meliputi:
1. Periode laporan.
2. Rincian transaksi penyewaan.
3. Jumlah transaksi.
4. Total pembayaran sewa.
5. Total denda.
### B.2. Kebutuhan Keluaran Cetak
Keluaran cetak dikembangkan dengan ketentuan:
1. Menggunakan parameter periode yang sama dengan laporan pada layar.
2. Menampilkan rincian dan rekapitulasi laporan.
3. Menggunakan CSS @media print.
4. Menggunakan JavaScript window.print().
5. Menyembunyikan elemen antarmuka yang tidak diperlukan.
6. Mempertahankan pengendalian akses admin.
### B.3. Pemetaan Kebutuhan ke Komponen MVC
| Komponen | Tanggung Jawab |
| ---------- | ----------------------------------------------------- |
| Model | Mengambil dan mengolah data Laporan Sewa. |
| Controller | Mengelola akses, parameter, data, dan alur penyajian. |
| View | Menampilkan laporan dan keluaran siap cetak. |
### B.4. Komponen yang Digunakan
| Komponen | File/Method | Rencana Penggunaan
|
| ---------- | ------------------------------------------ | ----------------------------------------
------ |
| Model | Dasbor_model::getLaporanTransaksi() | Digunakan kembali.
|
| Controller | Laporan_controller::sewa() | Dipertahankan dan disesuaikan jika
diperlukan. |
| Controller | Laporan_controller::cetakSewa() | Menangani keluaran cetak.
|
| Controller | Laporan_controller::ambilDataLaporanSewa() | Menyiapkan data laporan dan
rekapitulasi. |
| View | admin/laporan_sewa.php | Menampilkan laporan dan tombol cetak.
|
| View | admin/laporan_sewa_cetak.php | Menampilkan keluaran siap cetak.
|
| Route | admin/laporan/sewa/cetak | Mengakses method keluaran cetak.
|
### B.5. Ketentuan Pengembangan
- Menggunakan kembali Model laporan P14.
- Mempertahankan fitur P1–P14 yang masih digunakan.
- Menggunakan parameter dan kriteria laporan yang konsisten.
- Mempertahankan pengendalian akses admin.
- Tidak menambahkan fitur laporan lain di luar ruang lingkup P15.
- Tidak mengubah struktur basis data tanpa kebutuhan yang terbukti.
**Catatan:** Implementasi dan hasil pengujian akan dicatat pada
bagian berikutnya sesuai tahapan pengembangan P15.


