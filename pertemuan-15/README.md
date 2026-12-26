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

C. Pengolahan Data Laporan untuk Keluaran Cetak
### C.1. Model yang Digunakan
Model pengolahan laporan menggunakan berkas:
`application/models/Dasbor_model.php`
Method yang digunakan:
`getLaporanTransaksi($tanggalMulai, $tanggalSelesai)`
Method tersebut digunakan kembali untuk memperoleh data laporan Sewa berdasarkan periode transaksi.
### C.2. Teknik Pengolahan Data
Pengolahan data laporan menerapkan:
1. MySQLi untuk koneksi dan interaksi dengan basis data.
2. Prepared statement untuk pemrosesan parameter periode.
3. INNER JOIN untuk menghubungkan transaksi dengan data penyewa.
4. Subquery untuk menghitung jumlah kendaraan, pembayaran valid, dan denda.
5. COUNT() dan SUM() untuk penghitungan data.
6. Filtering berdasarkan tanggal mulai transaksi.
### C.3. Hasil Pemeriksaan
- Periode yang diperiksa: [isi periode pengujian].
- Kondisi data: [data tersedia/tidak tersedia].
- Kesesuaian data transaksi: [isi hasil pemeriksaan].
- Kesesuaian jumlah kendaraan: [isi hasil pemeriksaan].
- Kesesuaian pembayaran dan denda: [isi hasil pemeriksaan].
- Temuan atau perbaikan: [isi jika ada].
### C.4. Kesimpulan
Model laporan Sewa [dapat/belum dapat] digunakan kembali untuk menyediakan data pada halaman laporan
dan keluaran cetak.

## D. Pengembangan Controller Laporan dan Keluaran Cetak
### D.1. Berkas dan Method
Berkas yang dikembangkan:
`application/controllers/Laporan_controller.php`
Method yang digunakan:
- `sewa()` untuk menampilkan halaman laporan.
- `cetakSewa()` untuk menampilkan keluaran siap cetak.
- `ambilDataLaporanSewa()` untuk menyiapkan filter, data, dan rekapitulasi.
- `validasiTanggal()` untuk memvalidasi parameter tanggal.
- `wajibMetode()` untuk membatasi metode HTTP.
### D.2. Pengendalian Permintaan
Controller menerapkan:
- Pemeriksaan hak akses admin.
- Pembatasan metode HTTP GET.
- Validasi format dan validitas tanggal.
- Pemeriksaan urutan tanggal mulai dan tanggal selesai.
- Penanganan kesalahan pengambilan data laporan.
### D.3. Pengolahan dan Penyajian Data
Data laporan diperoleh melalui:
`Dasbor_model::getLaporanTransaksi()`
Rekapitulasi yang disiapkan Controller meliputi:
- Total pembayaran sewa.
- Total denda.
Data yang sama digunakan untuk halaman laporan dan keluaran cetak.
### D.4. Hasil Pengujian
- Halaman Laporan Sewa: [berhasil/perlu perbaikan].
- Filter periode: [berhasil/perlu perbaikan].
- Validasi tanggal: [berhasil/perlu perbaikan].
- Periode tanpa transaksi: [berhasil/perlu perbaikan].
- Pengendalian akses halaman laporan: [berhasil/perlu perbaikan].
- Kesesuaian data dan rekapitulasi: [berhasil/perlu perbaikan].
Pengujian route dan keluaran cetak dilanjutkan pada Bagian E dan F.
Temuan atau perbaikan:
[Isi berdasarkan hasil pengujian.]
### D.5. Kesimpulan
Controller telah [berhasil/belum berhasil] mengelola permintaan laporan dan keluaran cetak dengan
menggunakan sumber data serta parameter periode yang sama.

### E.3. Pemeriksaan Route dan Navigasi

Pemeriksaan dilakukan untuk memastikan route laporan telah diarahkan ke Controller yang sesuai dan navigasi P15 telah terintegrasi dengan struktur menu aplikasi.

| No. | Aspek Pemeriksaan | Hasil Aktual | Status |
| :--- | :--- | :--- | :--- |
| 1 | Pemetaan route laporan | Route `admin/laporan/sewa` telah diarahkan ke `Laporan_controller/sewa`. | Sesuai |
| 2 | Pemanggilan method `sewa()` | Akses URL laporan berhasil mencapai proses pada method `sewa()` tanpa error routing. | Sesuai |
| 3 | Tautan menu Laporan | Menu Laporan sudah terhubung ke route `admin/laporan/sewa`. | Sesuai |
| 4 | Tautan menu Dasbor Analitik | Menu Dasbor Analitik sudah mengarah ke route dashboard dengan benar. | Sesuai |
| 5 | Keberlanjutan route dan menu P1–P14 | Seluruh route dan menu administrasi dari P1–P14 tetap ada dan berfungsi normal. | Sesuai |
| 6 | Pengendalian akses admin | Akses ke halaman admin tetap terlindungi oleh mekanisme autentikasi aplikasi. | Sesuai |

**Catatan temuan dan perbaikan:**

- Tidak ada kendala; seluruh pemetaan route dan tautan navigasi sudah terintegrasi dengan baik.

## F. Pengembangan View Laporan dan Keluaran Cetak
### F.1. Perubahan View Laporan
Berkas yang diperbarui:
`application/views/admin/laporan_sewa.php`
Perubahan:
- Menambahkan tombol Cetak Laporan.
- Meneruskan parameter tanggal mulai dan tanggal selesai ke route cetak.
- Membuka keluaran cetak pada tab baru.
### F.2. View Keluaran Cetak
Berkas baru:
`application/views/admin/laporan_sewa_cetak.php`
Informasi yang disajikan:
- Judul dan periode laporan.
- Total pembayaran sewa valid.
- Total denda.
- Jumlah transaksi.
- Rincian transaksi penyewaan.
Teknik pencetakan:
- CSS @page untuk ukuran dan orientasi kertas.
- CSS @media print untuk mengatur elemen yang dicetak.
- window.print() untuk membuka fasilitas pencetakan browser.
### F.3. Hasil Pengujian
- Tombol Cetak Laporan: [berhasil/perlu perbaikan].
- Penerusan parameter periode: [berhasil/perlu perbaikan].
- Kesesuaian rekapitulasi: [berhasil/perlu perbaikan].
- Kesesuaian rincian transaksi: [berhasil/perlu perbaikan].
- Penanganan data kosong: [berhasil/perlu perbaikan].
- Tampilan pratinjau cetak: [berhasil/perlu perbaikan].
- Penyimpanan PDF: [berhasil/perlu perbaikan].
- Pengendalian akses route cetak: [berhasil/perlu perbaikan].
Temuan atau perbaikan:
[Isi berdasarkan hasil pengujian.]
### F.4. Kesimpulan
View laporan dan keluaran cetak telah [berhasil/belum berhasil] menyajikan data berdasarkan periode
yang dipilih dengan rekapitulasi dan rincian transaksi yang konsisten.