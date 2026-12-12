# Penggaris Digital

Tugas Besar **Pengolahan Citra Digital (IF25-40410)** · Program Studi Teknik Informatika, Institut Teknologi Sumatera · 2026

Mengukur panjang benda kecil dari **satu foto** dengan **koin Rp1.000 sebagai objek acuan skala**. Seluruh tahap memakai
pengolahan citra klasik (OpenCV) yang bisa dijelaskan langkah demi langkah, tanpa machine learning atau deep learning.
Kontribusi tiap tahap diukur lewat eksperimen ablasi, lalu hasilnya dibungkus menjadi aplikasi Streamlit.

![Tampilan aplikasi Penggaris Digital](assets/app-streamlit.png)

## Cara kerja

1. **Pra-proses.** Grayscale, CLAHE (clipLimit 2,0; tile 8×8), lalu Gaussian blur 9×9.
2. **Segmentasi.** Adaptive thresholding Gaussian (binary inverse, blockSize 101, C = 11), tanpa morfologi.
3. **Deteksi kontur.** `findContours` (RETR_EXTERNAL). Koin dipilih dari kontur yang cukup bulat (circularity dan fill ratio);
   benda adalah kontur terbesar selain koin.
4. **Kalibrasi dan pengukuran.** Skala mm/piksel = diameter koin (24,1 mm) / diameter koin (piksel). Panjang benda = sisi
   terpanjang `minAreaRect` × skala.

## Hasil evaluasi

Data primer: 30 benda, 1 foto per benda, ground truth dari penggaris. Metrik dihitung pada foto yang berhasil dideteksi.

| Skenario | Terdeteksi | MAE (mm) | MAPE (%) | MAE 17 foto (mm) | MAPE 17 foto (%) |
|---|---|---|---|---|---|
| Metode Utama Awal | 25/30 | 25,71 | 45,91 | 8,31 | 7,20 |
| Ablasi 1: tanpa CLAHE | 21/30 | 28,70 | 24,20 | 32,96 | 27,51 |
| **Ablasi 2: tanpa morfologi (final)** | **27/30** | **10,49** | **8,45** | 9,41 | 6,69 |
| Ablasi 3: Otsu | 25/30 | 17,95 | 24,18 | 12,79 | 18,26 |
| Ablasi 4: bounding rect | 25/30 | 25,79 | 46,04 | 8,36 | 7,27 |

"17 foto" adalah evaluasi berpasangan pada foto yang berhasil di semua skenario.

- CLAHE adalah tahap yang paling berkontribusi; adaptive thresholding lebih baik daripada Otsu.
- Mematikan morfologi menaikkan deteksi dan menghilangkan dua kesalahan ekstrem, tetapi tidak jelas memperbaiki ketelitian rata-rata.
- Target proposal (MAE ≤ 3 mm, MAPE ≤ 5%) **belum tercapai** secara keseluruhan. Tanpa dua kesalahan terbesar (sisir dan sikat baju), MAE ≈ 5,0 mm dan MAPE ≈ 4,7%.

**Limitasi:** konfigurasi dipilih dan dievaluasi pada 30 foto yang sama (tanpa data uji terpisah), baseline proposal belum
dijalankan sebagai satu skenario, tidak ada koreksi perspektif, dan kondisi pemotretan tidak dicatat. Pembahasan lengkap ada di
[laporan akhir](docs/laporan/Laporan%20Akhir%20PCD%20RA-Kelompok%20PCX.pdf).

## Struktur repo

| Folder | Isi |
|---|---|
| `app/` | Aplikasi Streamlit (`app.py`, `pipeline.py`) |
| `notebooks/` | Notebook eksperimen: final (pipeline, ablasi, evaluasi) dan baseline awal |
| `data/` | 30 foto primer dan `ground_truth.csv` |
| `results/` | Tabel hasil ablasi (CSV) dan contoh gambar beranotasi |
| `docs/` | Proposal, laporan akhir, slide presentasi, catatan progres, panduan tugas |
| `assets/` | Gambar untuk README |

## Menjalankan secara lokal

```bash
cd app
pip install -r requirements.txt
streamlit run app.py        # http://localhost:8501
```

Notebook dijalankan di Google Colab atau Jupyter dengan Python 3 + OpenCV, NumPy, pandas, matplotlib.
Sesuaikan path data ke folder `data/` bila dijalankan dari repo ini.

## Kelompok PCX · Kelas RA

| NIM | Nama | Peran |
|---|---|---|
| 123140083 | Romualdus Hary Prabowo | Project Lead |
| 123140099 | Nabila Yuliana | Data Engineer & Annotator |
| 123140029 | Juliani Leony P M Manalu | Computer Vision Engineer |
| 123140108 | Arsa Salsabila | Evaluation & QA Analyst |
| 123140095 | Memory Simanjuntak | Application Engineer |

Dosen pengampu: Andika Setiawan, S.Kom., M.Cs.
