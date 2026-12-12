# Aplikasi Penggaris Digital (Streamlit)

Aplikasi demo yang memakai alur pengolahan citra yang sama dengan notebook final (konfigurasi Ablasi 2).

## Menjalankan
    pip install -r requirements.txt
    streamlit run app.py

Buka http://localhost:8501.

## Isi
- `pipeline.py` : pengolahan citra (disalin dari notebook)
- `app.py`      : tampilan aplikasi

## Memastikan sama dengan notebook
Buka tab "Banyak foto", pilih 30 foto dari `../data/images` dan `../data/ground_truth.csv`.
Dengan konfigurasi bawaan dan diameter 24,10 mm, notebook mencatat 27/30 terdeteksi, MAE 10,49 mm, MAPE 8,45%.

## Batasan
- Koin dan benda harus berada di satu bidang datar, difoto tegak lurus. Benda tebal menimbulkan galat perspektif.
- Parameter dalam satuan piksel, sehingga resolusi foto yang jauh berbeda dari data uji bisa mengubah hasil.
- "Koreksi manual" hanya untuk demo; jangan dimasukkan ke angka akurasi otomatis.
