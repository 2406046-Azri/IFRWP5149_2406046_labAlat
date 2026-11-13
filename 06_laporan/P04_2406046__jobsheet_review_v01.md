# Jobsheet Review: Praktikum Pertemuan 4 
**Materi:** Use Case Diagram Lanjutan (Generalization dan Collaboration)

### **1. Tujuan Praktikum**
* Mengidentifikasi aktor umum dan aktor khusus dari skenario, serta menyusun hierarki *generalization* aktor dengan arah panah yang benar[cite: 29].
* Menyusun *generalization use case* yang mencakup *use case* umum dan khusus, serta memahami pewarisan perilakunya[cite: 29].
* Menempatkan *collaboration* (elips garis putus-putus) dan menghubungkannya dengan relasi *realization* (garis putus-putus berujung segitiga kosong) menuju *use case*[cite: 29].
* Membuat *use case* diagram kumulatif untuk kasus laboratorium yang mempertahankan dan menggabungkan elemen Pertemuan 3 dengan elemen baru Pertemuan 4[cite: 29].
* Menyusun *use case description* baru untuk proses "Catat Pengembalian Peralatan" beserta keterlacakannya[cite: 29].

### **2. Dasar Teori**
* **Generalization Aktor:** Menyatakan hubungan umum-khusus antar peran (misalnya "Peminjam" sebagai aktor umum, "Mahasiswa" dan "Dosen" sebagai aktor khusus)[cite: 30]. Aktor khusus mewarisi seluruh asosiasi aktor umum terhadap *use case* tanpa perlu digambar ulang[cite: 30, 31].
* **Generalization Use Case:** Menunjukkan bahwa satu *use case* bersifat umum (contoh: Kelola Data Peralatan) dan memiliki bentuk-bentuk khusus (contoh: Tambah, Ubah, Hapus Data) yang mewarisi tujuan serta perilaku dasarnya dari *use case* umum tersebut[cite: 31, 32].
* **Collaboration & Realization:** *Collaboration* diwujudkan dalam bentuk elips garis putus-putus yang merepresentasikan bagaimana sekumpulan elemen bekerja sama menyediakan perilaku untuk *use case* tertentu[cite: 32, 33]. Keduanya dihubungkan dengan relasi *realization* yang arah panahnya selalu bermula dari *collaboration* menuju *use case* terkait[cite: 33].

### **3. Hasil Praktikum**
* **Struktur File dan Direktori:** Penggunaan *workspace* kumulatif (`IFRWP5149_<NIM>_LabAlat`) berlanjut dengan menambahkan subfolder untuk Pertemuan 4 (berisi `P04_LAB_kebutuhan_v01.md` dan `P04_<NIM>_LAB_usecase_v01.drawio`) tanpa menghapus, menimpa, atau merusak berkas asli dari Pertemuan 3[cite: 35, 36].
* **Diagram Kumulatif:** Terbentuknya visualisasi diagram gabungan yang memuat aktor baru (Peminjam dan Dosen) serta *use case* baru (seperti fungsi turunan kelola data dan pengembalian) di atas fondasi sistem dari sesi sebelumnya, lengkap dengan dua elemen *collaboration*[cite: 38, 39, 41].
* **Dokumentasi Deskriptif:** Terbuatnya *use case description* untuk "Catat Pengembalian Peralatan" (LAB-UC11) yang mencatat pemicu, alur utama, alur alternatif (seperti penanganan apabila kondisi barang rusak), prasyarat, dan pascakondisi dengan terperinci[cite: 41, 42, 43].

### **4. Analisis**
* **Prinsip Kumulatif:** Praktikum ini menyoroti bahwa pemodelan sistem di dunia nyata bersifat bertahap; model baru harus dibangun di atas arsitektur model sebelumnya[cite: 30]. Hal ini terbukti dari instruksi yang melarang mahasiswa menghapus relasi lama (*include* dan *extend* dari P3) demi menguji keterlacakan sistem yang utuh[cite: 30, 40].
* **Efisiensi Visual (Pewarisan):** Penggunaan *generalization* pada aktor terbukti mengurangi redundansi *association line* pada diagram[cite: 40]. Karena Mahasiswa dan Dosen mewarisi fungsi dari Peminjam, garis panah fungsional cukup ditarik satu kali dari aktor Peminjam ke *use case* yang bersangkutan[cite: 40].
* **Ketegasan Aturan Relasi:** Diagram menuntut ketelitian tinggi untuk tidak mencampuradukkan relasi operasional (*include* / *extend*) dengan relasi jenis (*generalization*) dan perwujudan (*realization*), di mana masing-masing relasi memiliki konvensi bentuk panah yang spesifik[cite: 32, 34].

### **5. Kesimpulan**
Pertemuan 4 berfokus pada pendalaman perancangan *use case diagram* menggunakan teknik pewarisan (*generalization*) dan representasi kolaborasi (*collaboration/realization*)[cite: 29, 34]. Praktikum ini menyimpulkan bahwa melalui pemodelan berorientasi objek yang kumulatif, penambahan spesifikasi proses sistem baru dapat dilakukan secara terstruktur tanpa harus mengorbankan atau mendesain ulang fondasi fungsional yang sudah tervalidasi sebelumnya[cite: 30, 50, 51].