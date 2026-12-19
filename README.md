# Analisis Frekuensi Kategori Wisata

Proyek tugas besar Analisis Kompleksitas Algoritma. Aplikasi web sederhana ini menghitung kemunculan kata kunci kategori wisata pada teks deskripsi, lalu membandingkan implementasi **Naive String Matching iteratif dan rekursif**.

## Anggota kelompok

- Mikhael Yusak — 108072500105
- Alan — isi NIM sebelum pengumpulan

## Menjalankan aplikasi

Buka `app_wisata.html` langsung di browser modern. Aplikasi tidak memerlukan server atau dependensi tambahan. Untuk benchmark, pilih algoritma, skenario, kata kunci dan ukuran input, lalu tekan **Jalankan benchmark**. Tombol **Hitung frekuensi** menjalankan penghitungan untuk satu ukuran input.

## Data

Aplikasi menyediakan 24 deskripsi contoh agar dapat langsung dicoba. Untuk memuat data sendiri, pilih berkas CSV yang memiliki header `Description`; nilai pada kolom itu akan digabung menjadi korpus teks. Dataset Indonesia Tourism Destination yang dirujuk laporan tidak disertakan di repo ini, jadi pengguna perlu menyediakan berkas CSV sendiri.

Jika ukuran input melebihi panjang korpus, teks diulang sampai mencapai ukuran yang diminta. Skenario worst-case menggunakan teks sintetis berisi karakter `a` dan pola `a…ab`.

## Algoritma dan pengukuran

Kedua implementasi memeriksa pola pada setiap posisi yang mungkin, sehingga kompleksitas waktu terburuknya **O(n·m)** untuk teks sepanjang `n` dan pola sepanjang `m`. Implementasi iteratif menggunakan ruang tambahan O(1); rekursif membagi rentang posisi dan memakai stack O(log n + m).

Benchmark yang dijalankan dari halaman web mengukur waktu di browser pengguna. Karena itu angka waktunya dapat berbeda antarperangkat. Tabel dan grafik dalam laporan adalah hasil eksperimen yang dijelaskan terpisah di laporan; gunakan keduanya untuk mengamati tren, bukan menyamakan waktu absolut lintas lingkungan. Jumlah perbandingan karakter disediakan sebagai ukuran operasi yang tidak bergantung pada kecepatan perangkat.

Pencocokan saat ini berbasis substring, sehingga kemunculan yang saling tumpang tindih dihitung dan batas kata tidak diperiksa.

## Laporan

Laporan tugas besar: [Laporan_Tugas_Besar_AKA_final.docx](Laporan_Tugas_Besar_AKA_final.docx). Isi NIM anggota kedua pada laporan dan README sebelum pengumpulan.
