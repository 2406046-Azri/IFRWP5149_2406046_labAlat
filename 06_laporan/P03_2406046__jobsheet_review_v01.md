# Jobsheet Review: Praktikum Pertemuan 3
**Topik: Use Case Diagram dan Use Case Description**

## 1. Tujuan Praktikum
* Mahasiswa mampu menuliskan batas sistem, aktor, kebutuhan, aturan bisnis, dan asumsi dari skenario yang diberikan.
* Mahasiswa mampu menentukan *use case* berdasarkan tujuan aktor, bukan sekadar nama tombol atau langkah teknis.
* Mahasiswa mampu membuat *Use Case Diagram* yang konsisten dengan daftar kebutuhan serta hubungan antara aktor dan fungsi.
* Mahasiswa mampu menyusun *Use Case Description* yang meliputi pemicu, prasyarat, alur utama, alur alternatif/pengecualian, dan pascakondisi.
* Mahasiswa mampu menunjukkan keterlacakan (*traceability*) antara *use case* dengan kebutuhan dasar sistem.
* Mahasiswa dapat memperbaiki model berdasarkan ulasan (*review*) dan mendokumentasikan perubahannya pada versi berkas berikutnya.

## 2. Dasar Teori
* **Use Case Diagram:** Merupakan pemodelan visual untuk menggambarkan fungsionalitas sistem (perilaku/kegiatan) dan interaksi antara sistem dengan dunia luar (aktor). Komponen utamanya adalah **Aktor** (orang/sistem yang berinteraksi) dan **Use Case** (fungsionalitas dengan penamaan kata kerja + objek).
* **Batas Sistem (*System Boundary*):** Kotak pembatas yang memisahkan antara bagian dalam (sistem yang memuat *use case*) dengan bagian luar (aktor yang berinteraksi dengan sistem).
* **Relasi Antar Elemen:**
  * **Association:** Penghubung yang menunjukkan interaksi langsung antara aktor dan *use case*.
  * **`<<include>>`:** Menyatakan bahwa perilaku suatu *use case* tambahan (yang dituju) merupakan bagian tak terpisahkan dari *use case* dasar (penyerta).
  * **`<<extend>>`:** Menambahkan perilaku tambahan bersyarat pada *extension point* tertentu. *Use case* dasar tetap dapat berjalan secara mandiri dan sukses meskipun *use case* tambahan ini tidak dieksekusi.
* **Use Case Description:** Dokumentasi tekstual dalam bentuk tabel yang merinci interaksi spesifik dalam sebuah *use case*, yang mencakup identitas, aktor utama/pendukung, prasyarat, pemicu, alur langkah, hingga pascakondisi.

## 3. Hasil Praktikum
* **Pembaruan Workspace:** Mahasiswa telah memperbarui struktur *folder* proyek `IFRWP5149_<NIM>_LabAlat` dengan menambahkan subdirektori untuk `P03` beserta format laporan `P03_<NIM>_logbook_v01.md`.
* **Studi Kasus 1 (Terbimbing - Sistem Laboratorium):**
  * Terbentuknya dokumen kebutuhan dan skenario untuk sistem Peminjaman Alat Laboratorium.
  * Terbuatnya diagram *use case* yang mendemonstrasikan hubungan asosiasi, *include* ("Periksa ketersediaan"), dan *extend* ("Cetak bukti pengajuan") yang disimpan dalam berkas sumber `P03_<NIM>_LAB_usecase_v01.drawio` beserta ekspor gambarnya.
* **Studi Kasus 2 (Tugas - Sistem Informasi Akademik/SIA):**
  * Terbentuknya skenario pengajuan KRS mahasiswa beserta dokumen `SIA_kebutuhan`.
  * Terselesaikannya penentuan relasi *include* ("Validasi KRS") dan *extend* ("Unduh bukti").
  * Tersusunnya *Use Case Description* mendetail untuk aktivitas seperti "Ajukan KRS", "Validasi KRS", dan "Proses Keputusan KRS".
  * Terbuatnya *Use Case Diagram* baru untuk SIA dan disimpan pada direktori yang tepat (`P03_<NIM>_SIA_usecase_v01.drawio`).

## 4. Analisis
* **Ketepatan Relasi `<<include>>` vs `<<extend>>`:** 
  Pada kasus Laboratorium dan SIA, relasi `<<include>>` digunakan secara tepat untuk fungsi validasi (seperti "Periksa ketersediaan" dan "Validasi KRS") karena tahapan ini wajib dilalui agar proses pengajuan bermakna. Sebaliknya, relasi `<<extend>>` digunakan untuk pencetakan/pengunduhan bukti karena pengajuan tetap dinyatakan berhasil (tersimpan) meskipun pengguna tidak memilih mencetak bukti (fungsi opsional pada *extension point*).
* **Penamaan Use Case:** Penggunaan format "Kata Kerja + Objek" (contoh: "Ajukan peminjaman", "Kelola data peralatan") lebih merepresentasikan fungsionalitas bisnis dibandingkan hanya menuliskan nama data ("KRS" atau "Peminjaman").
* **Konsistensi Dokumentasi:** *Use Case Description* berfungsi vital untuk menangani skenario alternatif (misalnya ketika validasi gagal). Diagram hanya menampilkan gambaran umum hubungan operasional, sedangkan rincian percabangan logika, kegagalan, dan prasyarat terbukti dapat ditangani dengan baik menggunakan deskripsi skenario (alur alternatif/pengecualian).

## 5. Kesimpulan
Praktikum Pertemuan 3 berfokus pada peralihan dari pemahaman teknis perangkat ke analisis kebutuhan fungsional sistem. Mahasiswa tidak hanya dituntut untuk mampu menggambar simbol UML, tetapi juga harus mampu menganalisis logika sistem yang tepat, khususnya dalam membedakan keharusan suatu aksi (include) dengan opsi tambahan (extend). Keselarasan antara Diagram visual dan Deskripsi tabular merupakan bukti bahwa model yang dirancang dapat dilacak (*traceable*) langsung pada kebutuhan bisnis yang didefinisikan di awal.