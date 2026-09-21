    AMATI (Automated Modeling & Analysis for Tabular Intelligence)

    Understand Your Data

### Mekanisme project pada video

Project tersebut sebenarnya lebih luas daripada automated data analysis biasa:

1. Pengguna mengunggah dataset .csv atau .xlsx.
2. Sistem menampilkan preview dan profil dataset.
3. Pengguna memilih target column.
4. Sistem menentukan jenis masalah, seperti klasifikasi atau regresi.
5. Pipeline menjalankan:
    * analisis data;
    * visualisasi;
    * preprocessing;
    * pelatihan beberapa model;
    * perbandingan model;
    * pemilihan dan tuning;
    * evaluasi akhir.
6. Model, scaler, encoder, metadata, dan artefak lain disimpan.
7. Sistem menghasilkan kode Python untuk melakukan inference.
8. AI membuat narasi yang menjelaskan hasil setiap tahap.

Jadi, kategorinya lebih tepat disebut:

    Agentic Tabular Intelligence and AutoML Platform

bukan hanya automated EDA atau automated reporting. Secara umum, automated analytics memang mencakup preparation, analysis, modeling, insight, dan delivery/reporting secara end-to-end.
Nama formal untuk dokumen pre-project dapat ditulis:

    AMATI: An Agentic Platform for Automated Modeling, Analysis, and Reporting of Tabular Data

Sedangkan versi branding pada aplikasi:

    AMATI
    Understand Your Data
    From raw tables to reliable insights and predictive models.

Hal yang perlu diperbaiki dari demo

Saya menemukan indikasi masalah penting dalam pipeline videonya. Kolom Acidity, yang terlihat berisi angka, justru dikenali sebagai categorical dengan sekitar 4.000 kategori lalu diproses menggunakan label encoding. Kolom A_id juga dikenali sebagai identifier, tetapi tampaknya masih diteruskan ke proses modeling.

Artinya, demo tersebut mampu mengotomatisasi pipeline, tetapi belum cukup kuat dalam memahami struktur dan makna data. Di sinilah AMATI dapat memiliki pembeda nyata:

1. mendeteksi ID, index, dan kolom yang tidak layak menjadi feature;
2. mengenali kolom numerik yang rusak karena satu atau dua nilai nonnumerik;
3. mendeteksi data leakage;
4. memberi preview perubahan sebelum preprocessing dijalankan;
5. memisahkan mode Analyze Data dan Build Predictive Model;
6. menjelaskan alasan pemilihan preprocessing dan model;
7. menyediakan SHAP/feature importance;
8. membuat laporan PDF/Excel yang dapat diaudit;
9. menyimpan riwayat eksperimen dan konfigurasi;
10. menyediakan inference API, bukan hanya file kode Python.

Alur AMATI nantinya dapat dibuat seperti ini:

    Upload → Validate → Understand → Prepare → Analyze → Model → Explain → Report → Deploy