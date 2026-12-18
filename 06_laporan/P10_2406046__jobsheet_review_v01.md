# Jobsheet Praktikum Pertemuan 10: Deployment Diagram SIA

Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149) · Institut Teknologi Garut, S1 Teknik Informatika · NIM 2406046

## A. Tujuan

Menyusun satu deployment diagram Sistem Informasi Akademik (SIA) dari komponen Pertemuan 9 milik sendiri, dengan penempatan artifact pada node dan alasan tertulis untuk setiap keputusan desain (Indikator 10.1 dan 10.2). Tidak ada komponen, interface, atau fungsi baru: yang ditambahkan hanya node, artifact, dan penempatannya.

## B. Sumber dan cakupan tugas

Sumber komponen adalah component diagram SIA Pertemuan 9 (`P09_2406046_SIA_component_v01.drawio`) yang tidak diubah. Komponennya ada tiga: Antarmuka Hasil Studi (dari objek antarmuka :Sistem Hasil Studi, sequence Pertemuan 7), Pengelola Nilai (class Nilai Mata Kuliah, package Akademik), dan Pengelola Mahasiswa (class Mahasiswa, package Akademik). Interface yang menghubungkannya adalah Layanan Nilai (`inputNilai(nilai: int)`, `publikasikan()`) dan Layanan Mahasiswa (`tambah()`, `ubah()`, `hapus()`).

| Unsur wajib (Tabel 10.3) | Pemenuhan pada diagram |
|---|---|
| Node wajib | Perangkat Pengguna (`<<device>>`) sebagai node pemakai dan Server Aplikasi sebagai node penyedia layanan. Server Basis Data hanya sebagai contoh keputusan desain. |
| Artifact wajib | Satu artifact untuk setiap komponen P9, masing-masing dengan `<<manifest>>` ke komponennya. |
| Relasi wajib | `<<deploy>>` dari setiap artifact ke node penampungnya, dan communication path antar node dengan label generik. |
| Larangan | KHS tidak digambar sebagai artifact. Kalender Akademik tidak digambar sebagai artifact atau node. Nama server, protokol, dan produk basis data tidak ditulis seolah-olah ditetapkan dokumen. |

## C. Penamaan node (keputusan desain)

Nama semua node adalah keputusan desain karena dokumen tidak menetapkan nama server atau perangkat. Urutan kiri ke kanan mengikuti arah dependensi komponen P9: pemakai, penyedia layanan, lalu contoh penyimpanan.

| Node | Stereotype | Alasan |
|---|---|---|
| Perangkat Pengguna | `<<device>>` | Antarmuka Hasil Studi adalah titik masuk pemakai pada sequence P7, sehingga artifact-nya ditempatkan pada perangkat pemakai. |
| Server Aplikasi | node | Pengelola Nilai dan Pengelola Mahasiswa menyediakan Layanan Nilai dan Layanan Mahasiswa, sehingga dijalankan pada node penyedia layanan. |
| Lingkungan Eksekusi Aplikasi | `<<executionEnvironment>>` | Lingkungan perangkat lunak generik di dalam Server Aplikasi yang menjalankan kedua artifact layanan, tanpa nama produk karangan. |
| Server Basis Data | node (contoh) | Dokumen tidak menetapkan penyimpanan persisten, sehingga node ini hanya contoh keputusan desain dan tidak wajib. |

## D. Pemetaan komponen ke artifact dan node

Manifestation satu berbanding satu: setiap artifact mewujudkan tepat satu komponen P9. Nama artifact mengikuti nama interface yang disediakan komponennya, tanpa ekstensi berkas dan tanpa nama produk (keputusan desain).

| Komponen P9 | Artifact | Node penampung | Alasan penempatan |
|---|---|---|---|
| Antarmuka Hasil Studi | Antarmuka Hasil Studi | Perangkat Pengguna | Komponen antarmuka adalah titik masuk pemakai, sehingga artifact-nya berada pada perangkat pemakai. Nama perangkat tidak ditetapkan dokumen. |
| Pengelola Nilai | Layanan Nilai | Server Aplikasi, di dalam Lingkungan Eksekusi Aplikasi | Menyediakan Layanan Nilai untuk komponen antarmuka, sehingga dijalankan pada node penyedia layanan, bukan pada perangkat pemakai. |
| Pengelola Mahasiswa | Layanan Mahasiswa | Server Aplikasi, di dalam Lingkungan Eksekusi Aplikasi | Menyediakan Layanan Mahasiswa untuk Pengelola Nilai. Keduanya ditempatkan pada server aplikasi yang sama pada contoh ini. |
| (tidak ada komponen) | Basis Data SIA (contoh keputusan desain) | Server Basis Data | Tidak memanifestasikan komponen P9; hanya contoh keputusan desain dan tidak wajib digambar. |

## E. Deployment relation dan communication path

- Panah `<<deploy>>` digambar dari keempat artifact ke batas node yang menampungnya, agar penempatan eksplisit dan bukan hanya tersirat dari containment.
- Panah `<<manifest>>` digambar dari tiga artifact (Antarmuka Hasil Studi, Layanan Nilai, Layanan Mahasiswa) ke komponen P9 di bawahnya.
- Jalur komunikasi Perangkat Pengguna ke Server Aplikasi: Antarmuka Hasil Studi bergantung pada Layanan Nilai (dependency P9), sehingga perangkat pemakai harus dapat bertukar pesan dengan server aplikasi. Label generik karena protokol tidak ditetapkan dokumen.
- Jalur komunikasi Server Aplikasi ke Server Basis Data hanya ada karena node basis data digambar sebagai contoh keputusan desain. Bila node itu tidak digambar, jalur ini juga tidak digambar.

## F. Hasil pemeriksaan checklist

| Butir checklist | Hasil |
|---|---|
| Setiap artifact tertelusur ke komponen P9 dengan `<<manifest>>`, kecuali artifact basis data contoh | Terpenuhi |
| Setiap artifact ditempatkan pada node dengan `<<deploy>>` dan alasan tertulis | Terpenuhi (bagian D) |
| Node, device, dan execution environment bernotasi benar dan ditandai keputusan desain | Terpenuhi (bagian C) |
| Nama artifact tanpa ekstensi berkas dan tanpa nama produk | Terpenuhi |
| Communication path mengikuti arah dependensi komponen P9 dengan label generik | Terpenuhi |
| Topologi konsisten dengan komponen P9 SIA sendiri, bukan salinan contoh LAB | Terpenuhi |
| Node dan artifact basis data ditandai contoh keputusan desain | Terpenuhi |
| KHS bukan artifact; Kalender Akademik bukan artifact atau node | Terpenuhi |
| Nama berkas dan folder sesuai pola P10, ekspor PNG menyertai .drawio | Terpenuhi |

Catatan: KHS bukan artifact, karena KHS adalah dokumen keluaran hasil baca atas data Mahasiswa dan Nilai Mata Kuliah. Kalender Akademik tetap keputusan terbuka seperti pada pertemuan sebelumnya.

## G. Berkas hasil

Folder `04_model_analisis/P10/SIA/`: `P10_2406046_SIA_deployment_v01.drawio` dan `P10_2406046_SIA_deployment_v01.png`.

## H. Catatan revisi mandiri

(Isi sendiri: apa yang diubah dan mengapa setelah memeriksa diagram dengan checklist.)