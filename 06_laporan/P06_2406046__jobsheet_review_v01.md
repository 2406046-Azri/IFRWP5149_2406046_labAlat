# Jobsheet Review: Praktikum Pertemuan 6
**Materi:** Activity Diagram: Dari Skenario ke Alur Aktivitas

### **1. Tujuan Praktikum**
* Menyusun alur utama *activity diagram* dari Skenario Normal dengan urutan *action* yang tepat, diawali satu *initial node* dan diakhiri minimal satu *activity final node* tanpa alur terputus[cite: 75].
* Mengonversi Skenario Alternative menjadi cabang *decision* dengan penulisan syarat (*guard*) yang lengkap, lalu mengembalikan alur ke jalur utama melalui *merge*[cite: 75].
* Menerapkan pasangan *fork* dan *join* untuk menggabungkan dua proses yang berjalan secara paralel sebelum alur dilanjutkan[cite: 75].
* Mengelompokkan setiap *action* ke dalam *swimlane* yang sesuai dengan aktornya, sehingga tanggung jawab setiap pelaku terlihat jelas[cite: 75].
* Menjaga keterlacakan diagram dengan memastikan setiap *action* bersumber langsung dari tabel skenario Pertemuan 5[cite: 75].

### **2. Dasar Teori**
* **Pengertian:** *Activity diagram* adalah diagram UML yang memodelkan alur kegiatan, termasuk urutan *action*, percabangan keputusan, proses paralel, dan pembagian tanggung jawab pelakunya[cite: 75].
* **Unsur Diagram:** Kosakata gambar yang digunakan mencakup *Initial node*, *Action*, *Control flow*, *Decision*, *Merge*, *Fork*, *Join*, *Activity final node*, dan *Swimlane*[cite: 76, 77]. 
* **Aturan Pemetaan Skenario:** 
  * Langkah *include* menjadi *action* wajib pada alur utama diagram[cite: 78].
  * Langkah *extend* diubah menjadi cabang *decision* tersendiri[cite: 78].
  * *Action* aktor diletakkan pada *swimlane* aktor, sedangkan respons sistem wajib diletakkan pada *swimlane* Sistem, bukan pada aktor manusia[cite: 78].
  * *Collaboration* tidak digambar pada *activity diagram* karena bukan merupakan urutan kegiatan[cite: 78].

### **3. Hasil Praktikum**
* **Diagram Kasus Laboratorium (LAB):** Terwujudnya 7 *activity diagram* untuk 7 *use case* utama, yaitu Lihat Ketersediaan Peralatan, Kelola Data Peralatan, Peminjaman, Cetak Bukti, Keputusan, Pengembalian, dan Laporan[cite: 79, 96]. 
* **Penerapan Unsur Baru:** Disisipkannya kebutuhan proses baru berupa *action* "Periksa kelengkapan aksesori peralatan" pada *Activity* Pengembalian, yang secara khusus ditambahkan untuk melatih penggunaan *fork* dan *join*[cite: 81, 95].
* **Diagram Kasus Akademik (SIA):** Disusunnya *activity diagram* mandiri untuk alur "Input Nilai Mata Kuliah sampai Lihat KHS" menggunakan 4 *swimlane* (Dosen, Sistem, Admin Akademik, Mahasiswa), yang dilengkapi percabangan *decision* kelengkapan nilai serta proses paralel penerbitan KHS[cite: 94].

### **4. Analisis**
* **Keterlacakan (*Traceability*):** Praktikum ini sangat menekankan bahwa *activity diagram* tidak dibuat langsung dari *use case diagram*, melainkan diturunkan dari tabel skenario[cite: 75, 76]. Setiap nama *action* harus sama dengan bunyi langkah sumbernya pada skenario[cite: 78, 95].
* **Efisiensi Penggambaran:** *Use case* yang bukan fungsi utama (seperti *include* LAB-UC04 dan LAB-UC12) tidak dibuatkan *activity diagram* tersendiri, melainkan langsung disisipkan sebagai *action* di dalam *activity* induknya[cite: 79, 96]. Demikian pula, fungsi pengelolaan (Tambah, Ubah, Hapus data) digabungkan ke dalam satu diagram sebagai cabang varian[cite: 83, 96].
* **Validasi Desain:** Penggunaan pasangan *fork/join* diawasi ketat agar proses paralel disatukan oleh *join* yang mewajibkan sistem menunggu proses lain selesai, bukan disatukan oleh *merge*[cite: 78, 95]. 

### **5. Kesimpulan**
Pertemuan 6 melatih mahasiswa untuk memvisualisasikan spesifikasi tekstual (tabel skenario) menjadi alur grafis (*activity diagram*) yang utuh dan logis[cite: 75, 76]. Dengan mematuhi standar pemetaan UML secara ketat, diagram yang dihasilkan tidak hanya menunjukkan urutan langkah, tetapi juga kejelasan alur percabangan, proses paralel, serta tanggung jawab sistem dan aktor tanpa mengubah dokumen analisis yang sudah ada sebelumnya[cite: 75, 78, 89].