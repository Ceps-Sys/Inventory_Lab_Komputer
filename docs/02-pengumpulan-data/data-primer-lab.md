# Laporan Pengumpulan Data Primer & Observasi Lab Komputer

**Kelompok:** Kelompok-1 (Cepi Handani & Laisa Alainal Arzaqi)  
**Aplikasi:** Inventory dan Management Lab Komputer (Laravel)  
**Tanggal Pengumpulan:** Senin, 30 November 2026  
**Narasumber / Koordinator Lab:** Cepi Handani  

---

## 1. Hasil Observasi Inventaris Fisik Lab Komputer

Berdasarkan pengecekan langsung di ruang Lab Komputer SMK MVP ARS International, berikut rincian aset utama yang tersedia:

| No | Nama Aset / Barang | Jumlah | Lokasi / Penempatan | Keterangan |
| :--- | :--- | :---: | :--- | :--- |
| 1 | Set PC Client (Siswa) | 30 Set | Area Praktik Lab | Digunakan untuk kegiatan praktikum siswa |
| 2 | Set PC Server / Operator | 1 Set | Bagian Depan Lab | Khusus operasional & pengelolaan lab |
| 3 | Unit AC (Pendingin Ruangan) | 3 Unit | 2 Unit Depan, 1 Unit Belakang | Fasilitas penunjang ruang lab |
| 4 | Proyektor | 1 Unit | Area Depan Lab | Media presentasi & pembelajaran |
| 5 | Perangkat Pendukung (Kabel HDMI, dll.) | - | Ruang Server / ICT | Detail menyusul pada lampiran dokumentasi foto |

*(Catatan: Soft file data spesifikasi detail per unit PC sebelumnya hilang, sehingga pendataan ulang spesifikasi teknis masing-masing unit dilakukan bersamaan dengan dokumentasi foto).*

---

## 2. Alur / Prosedur Sistem Berjalan (Peminjaman Perangkat)

Saat ini, pengelolaan peminjaman perangkat penunjang pembelajaran (seperti proyektor, kabel HDMI, dan perangkat terkait) dibagi berdasarkan jurusan peminjam:

1. **Jurusan RPL & TKJ:**
   * Proses pengajuan dan pengambilan barang dilakukan langsung melalui **Tim ICT di Ruang Server**.
2. **Jurusan Selain RPL & TKJ (Non-TIK):**
   * Proses pengajuan dan peminjaman barang diarahkan melalui **Ruangan Kurikulum**.

---

## 3. Identifikasi Kebutuhan Sistem Usulan (Untuk Aplikasi Laravel)

Dari kondisi lapangan di atas, aplikasi yang akan dibangun perlu mengakomodasi:
* **Manajemen Aset Terpusat:** Pendataan detail 30 unit PC siswa, 1 PC server, fasilitas ruangan (AC, proyektor), serta status kondisi masing-masing perangkat (Baik / Rusak Ringan / Rusak Berat / Perbaikan).
* **Multi-Role & Alur Peminjaman:** Pemisahan pencatatan peminjaman berdasarkan kategori peminjam (Jurusan RPL/TKJ vs Non-RPL/TKJ) dan petugas penanggung jawab (ICT / Kurikulum / Koordinator Lab).
* **Riwayat Maintenance & Pelaporan Kerusakan:** Pencatatan histori perbaikan agar spesifikasi dan kondisi perangkat selalu terdokumentasi secara digital dan tidak rawan hilang.