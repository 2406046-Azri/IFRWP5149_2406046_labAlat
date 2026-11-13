# Jobsheet Review: Praktikum Pertemuan 1

## 1. Tujuan Praktikum
* Mahasiswa dapat menyiapkan *workspace* dan struktur proyek yang tertib.
* Mahasiswa mampu menggunakan fitur dasar kakas pemodelan UML (seperti membuat kanvas, menempatkan elemen, dan menghubungkannya).
* Mahasiswa dapat menyimpan dan menyerahkan berkas sumber diagram yang dapat dibuka dan disunting kembali.
* Mahasiswa mampu mendokumentasikan pekerjaan melalui pengisian *logbook* dan pembuatan *template metadata*.

## 2. Dasar Teori
* **UML dan Kakas Pemodelan:** UML merupakan bahasa pemodelan, sedangkan aplikasi seperti draw.io, Visual Paradigm, atau StarUML adalah kakas (*tools*) yang digunakan untuk menggambar atau mengelola model. Kemampuan mengoperasikan kakas tidak sama dengan kemampuan membenarkan isi model sistem.
* **Format Berkas:** Kesetaraan bukti capaian mengharuskan penyimpanan berkas sumber dalam format asli kakas (misalnya `.drawio`). Berkas gambar hasil ekspor (seperti PNG atau SVG) hanya berguna untuk peninjauan dan tidak boleh menjadi satu-satunya berkas yang dikumpulkan.
* **Konteks Kasus:** Studi kasus yang digunakan adalah "Sistem Informasi Peminjaman dan Pengembalian Peralatan Laboratorium Kampus". Latihan difokuskan pada skenario orientasi dasar (S-ORI-01) tanpa memaksakan aturan bisnis atau basis data yang kompleks.

## 3. Hasil Praktikum
* **Struktur *Workspace*:** Terciptanya folder induk proyek (pola: `IFRWP5149_<NIM>_LabAlat`) beserta subfolder sistematis seperti `00_administrasi`, `01_skenario`, `02_template`, `03_latihan_tools`, `04_model_analisis`, `05_model_desain`, dan `06_laporan`.
* **Dokumen Administratif:** Terbuatnya berkas kelengkapan proyek seperti `README.md`, *logbook*, catatan skenario, laporan singkat, dan *template metadata* kosong.
* **Artefak Diagram:** Terbuatnya diagram aktivitas latihan sederhana yang berisi tepat empat elemen: *node* awal $\rightarrow$ aktivitas "Buka daftar peralatan" $\rightarrow$ aktivitas "Lihat informasi ketersediaan" $\rightarrow$ *node* akhir aktivitas.
* **Berkas Penyimpanan:** Tersimpannya diagram ke dalam berkas sumber (contoh: `P01_<NIM>_latihan_activity_v01.drawio`) dan berkas ekspor gambar (`.png`) dengan penamaan serta penomoran versi yang konsisten.

## 4. Analisis
* **Pemisahan Direktori:** Folder model analisis dan desain dibiarkan kosong pada tahap ini agar artefak latihan (*tools*) tidak dianggap sebagai dokumen analisis kebutuhan yang telah divalidasi.
* **Status Diagram:** Diagram aktivitas yang dibuat berstatus "latihan/belum divalidasi" karena elemen dan alur yang digambar semata-mata digunakan untuk menguji operasional editor diagram (penambahan elemen, konektor, dan label), bukan untuk menetapkan spesifikasi sistem yang sebenarnya.
* **Validasi Keberhasilan:** Temuan paling krusial dalam sesi ini adalah memastikan berkas sumber dapat ditutup dan dibuka kembali untuk disunting. Gambar ekspor yang terlihat baik akan dianggap gagal memenuhi sasaran pertemuan jika berkas sumbernya rusak atau tidak dapat diedit ulang.
* **Konsistensi Versi:** Aturan penamaan berkas dengan akhiran versi (seperti `_v01`) diwajibkan untuk mencatat perubahan; nomor versi pada berkas sumber harus selalu sama dengan nomor versi pada berkas ekspornya.

## 5. Kesimpulan
Praktikum Pertemuan 1 difokuskan pada kedisiplinan administratif dan pengenalan teknis perangkat lunak pemodelan, bukan pada analisis bisnis. Mahasiswa dinyatakan berhasil apabila mampu membentuk struktur direktori proyek yang benar, menggunakan fitur dasar kakas UML untuk menggambar diagram alur sederhana, serta menyimpan artefak tersebut ke dalam *file resource* yang valid, dapat diedit kembali, dan didokumentasikan dengan baik.