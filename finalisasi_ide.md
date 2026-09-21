# AMATI (Automated Metadata-Aware Analytics for Tabular Insights) - Understand Your Data


Rekomendasi posisi project:

    Platform analisis otomatis berbasis metadata untuk membantu pegawai memahami, memeriksa, dan membuat laporan awal dari data tabular.

Versi ini lebih relevan karena data BPS sangat bergantung pada metadata: nama variabel, kode wilayah, kategori, satuan, periode, dan definisi indikator. Sistem tidak boleh menganggap semua angka sebagai nilai numerik—kode kecamatan, ID responden, atau kode KBLI bisa keliru diproses sebagai feature.

Scope yang saya rekomendasikan
| Prioritas | Fitur                                                                  |
| --------- | ---------------------------------------------------------------------- |
| Utama     | Upload `.csv` dan `.xlsx`                                              |
| Utama     | Preview, struktur, tipe data, dan statistik dataset                    |
| Utama     | Deteksi missing value, duplikasi, outlier, inkonsistensi, dan kolom ID |
| Utama     | Konfigurasi metadata: kategori, ukuran, satuan, periode, dan wilayah   |
| Utama     | Analisis deskriptif otomatis                                           |
| Utama     | Pembuatan tabel dan visualisasi yang sesuai                            |
| Utama     | Narasi insight berbasis hasil perhitungan                              |
| Utama     | Export laporan PDF/Excel                                               |
| Tambahan  | Perbandingan antarperiode atau wilayah                                 |
| Tambahan  | Tanya jawab terhadap dataset dengan bahasa alami                       |
| Lanjutan  | AutoML klasifikasi/regresi ketika pengguna memilih target              |


Saya akan memisahkan aplikasi menjadi dua mode:

1. Analyze Data -> Tidak memerlukan target column. Fokus pada kualitas data, statistik deskriptif, visualisasi, pola, dan laporan.

2. Build Model -> Pengguna memilih target column, kemudian sistem menjalankan preprocessing, model comparison, evaluation, dan explainability.

Dengan demikian, aplikasi tetap berguna untuk mayoritas data BPS yang belum tentu memiliki target prediksi.

Pembeda dari project video

Agar project Anda benar-benar memiliki kontribusi tersendiri:

1. metadata-aware, bukan hanya membaca tipe data secara teknis;
2. mendeteksi ID, kode wilayah, dan kategori numerik;
3. memberikan rekomendasi preprocessing untuk disetujui pengguna;
4. setiap insight disertai angka, tabel, atau grafik pendukung;
5. memiliki audit trail tentang transformasi yang dilakukan;
6. tersedia template laporan sesuai kebutuhan internal;
7. AutoML menjadi modul tambahan;
8. hasil sistem disebut draft analisis, bukan langsung dianggap statistik resmi.

Pendekatan human-in-the-loop penting: sistem memberi rekomendasi, tetapi pegawai tetap memvalidasi hasil sebelum laporan digunakan.

### Bentuk aplikasi

Untuk penggunaan BPS, saya lebih menyarankan desktop-first web application, bukan aplikasi Android native. Pengolahan CSV/XLSX, pemeriksaan tabel, visualisasi, dan penyusunan laporan jauh lebih nyaman melalui komputer. Tampilannya tetap bisa dibuat responsif untuk mobile.

Judul pre-project yang paling cocok:

    Pengembangan AMATI: Platform Analisis Otomatis Berbasis Metadata untuk Data Tabular dan Penyusunan Laporan Awal di BPS Kabupaten Banjar