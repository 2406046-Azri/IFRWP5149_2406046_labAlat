# Jobsheet Review: Praktikum Pertemuan 5 
**Materi:** Skenario Use Case: Dari Diagram ke Langkah Kegiatan

### **1. Tujuan Praktikum**
* Menyusun tabel skenario *use case* dengan struktur lengkap (Nama, Aktor, Tujuan, Deskripsi, Kegiatan, Respon sistem, Skenario Normal, Skenario Alternative, dan Skenario Akhir) tanpa *field* kosong[cite: 53].
* Menuliskan langkah skenario secara berurutan, dengan batasan satu aksi per langkah dan pemisahan yang jelas antara aksi aktor dan respons sistem[cite: 53].
* Memetakan relasi *include* menjadi langkah wajib pada "Skenario Normal" dan relasi *extend* menjadi cabang bersyarat pada "Skenario Alternative"[cite: 53].
* Menerapkan pewarisan (*generalization*) pada penulisan skenario, baik untuk aktor maupun *use case*, guna menghindari penulisan langkah berulang[cite: 53].
* Menelaah 12 tabel skenario dari kasus laboratorium (berdasarkan diagram Pertemuan 4) dan menyusun 7 tabel skenario baru untuk Sistem Informasi Akademik (SIA)[cite: 53].

### **2. Dasar Teori**
* **Skenario vs Deskripsi:** Skenario *use case* adalah uraian langkah interaksi (menjawab *bagaimana* alur berjalan dari awal hingga selesai), yang jauh lebih terperinci dibanding *use case description* karena memecah alur menjadi langkah-langkah yang bisa diuji satu per satu[cite: 54].
* **Kaidah Penomoran:** Penomoran langkah pada "Skenario Alternative" wajib berlanjut (meneruskan angka) dari "Skenario Normal" dan merujuk ke nomor langkah awal cabang, agar alurnya tidak ambigu[cite: 55, 56].
* **Pemetaan Relasi:** 
  * *Include* tidak disalin ulang langkahnya, melainkan dirujuk pada Skenario Normal[cite: 56].
  * *Extend* ditulis sebagai cabang bersyarat (*condition* dan *extension point*) pada Skenario Alternatif[cite: 56].
  * *Collaboration* dan *Realization* tidak dibuatkan tabel kegiatan sendiri, melainkan hanya disebut di dalam keterangan rujukan[cite: 57].

### **3. Hasil Praktikum**
* **Dokumentasi Telaah Kasus:** Terbuatnya lembar dokumen analisis (`P05_<NIM>_LAB_skenario_v01.md`) yang berisi *checklist* pencocokan dan penelusuran singkat atas 12 tabel skenario kasus Laboratorium terhadap diagram acuan[cite: 60, 61, 74].
* **Pembuatan Skenario Baru:** Disusunnya 7 tabel skenario untuk Sistem Informasi Akademik (SIA) dalam berkas `P05_<NIM>_SIA_skenario_v01.drawio`, yang melingkupi fungsi-fungsi seperti Input Nilai Mata Kuliah, Lihat KHS, dan Kelola Data Mahasiswa[cite: 70, 71, 74].
* **Integritas Diagram:** Diagram Pertemuan 4 (`.drawio`) dipertahankan secara utuh tanpa ada perubahan (hanya dijadikan acuan konseptual)[cite: 60, 72].

### **4. Analisis**
* **Ketepatan Validasi Relasi:** Praktikum ini memastikan bahwa setiap garis relasi dari diagram konseptual benar-benar dapat diterjemahkan ke dalam interaksi langkah. Kesalahan menempatkan relasi *include* di jalur alternatif, misalnya, akan langsung disorot sebagai anomali desain[cite: 56, 59].
* **Efisiensi Pewarisan (Generalization):** Penggunaan *generalization* terbukti mempercepat pembuatan spesifikasi. Contohnya, skenario pengelolaan data hanya perlu memuat langkah dasarnya (UC Umum), sementara fungsi turunan (Tambah, Ubah, Hapus) hanya menuliskan tabel singkat berisi perilaku pembedanya saja[cite: 57, 71].
* **Kejelasan Pengujian (Testing):** Dengan aturan "satu aksi satu langkah", tabel yang dihasilkan sangat ideal untuk dijadikan pedoman skenario pengujian (*test case*) bagi pengembang perangkat lunak, menghindari kebingungan yang sering timbul dari langkah yang menggabungkan banyak aksi[cite: 55, 59].

### **5. Kesimpulan**
Pertemuan 5 berfungsi menjembatani desain konseptual (*use case diagram*) dengan alur interaksi operasional melalui penyusunan skenario kegiatan[cite: 54]. Mahasiswa berhasil dinyatakan kompeten jika mampu mengubah setiap bentuk relasi UML (seperti *include*, *extend*, dan *generalization*) ke dalam dokumentasi tekstual dua arah (Aktor - Sistem) yang sistematis, runtut, dan selaras penuh dengan diagram acuan sebelumnya[cite: 53, 59, 73].