
# Prediksi Suhu (Time Series) Menggunakan LSTM - Jena Climate Dataset

Proyek ini bertujuan untuk membangun model pembelajaran mendalam (Deep Learning) menggunakan arsitektur **LSTM** untuk memprediksi suhu udara berdasarkan data historis. Proyek ini menggunakan dataset iklim dari Jena, Jerman.

## 🛠️ Deskripsi Proyek

Model ini dilatih untuk mengenali pola urutan waktu (time series) pada data suhu. Beberapa fitur utama dalam proyek ini meliputi:

-   **Dataset**: Menggunakan data dari `jena_climate_2009_2016.csv`.
    
-   **Pre-processing**: Pembersihan data (cek nilai null) dan pembagian dataset menjadi data latih (80%) dan data uji (20%) dengan metode _non-shuffle_ untuk menjaga urutan waktu.
    
-   **Windowing**: Transformasi data menjadi format _windowed dataset_ untuk pelatihan model LSTM.
    

## 🏗️ Arsitektur Model

Model dibangun menggunakan **TensorFlow/Keras** dengan struktur sebagai berikut:

1.  **2 Lapis LSTM**: Masing-masing dengan 60 unit untuk menangkap ketergantungan temporal.
    
2.  **Dense Layers**: Lapisan _fully connected_ dengan aktivasi ReLU (30 dan 10 unit).
    
3.  **Output Layer**: 1 unit untuk prediksi nilai suhu.
    
4.  **Optimizer**: Stochastic Gradient Descent (SGD) dengan _learning rate_ 1.0000e-04.
    
5.  **Loss Function**: Huber Loss, yang lebih robust terhadap outlier.
    

## 📈 Performa & Fitur Khusus

-   **Threshold MAE**: Proyek ini menghitung ambang batas Mean Absolute Error (MAE) sebesar 10% dari skala data (max - min) untuk memastikan akurasi model.
    
-   **Custom Callback**: Menggunakan `StopCallback` untuk menghentikan pelatihan secara otomatis jika nilai MAE dan Validation MAE sudah berada di bawah ambang batas yang ditentukan (dalam kode ini disetel pada nilai < 3.755).
    

## 🚀 Cara Menjalankan

1.  Pastikan Anda memiliki file dataset `jena_climate_2009_2016.csv`.
    
2.  Instal library yang diperlukan:
    
    Bash
    
    ```
    pip install pandas numpy matplotlib tensorflow scikit-learn
    
    ```
    
3.  Jalankan notebook `proyek_2_Abdillah.ipynb` atau script python `proyek_2_abdillah.py`.
    

## 📊 Visualisasi

Setelah pelatihan selesai, script akan menghasilkan grafik:

-   Visualisasi data suhu asli.
    
-   Grafik pergerakan **MAE** dan **Loss** selama proses _training_ dan _validation_.
