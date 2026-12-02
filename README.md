# Classification-Mental-Health-TFIDF
Faiz Daffa Huda (2401024140181) Responsi Praktikum Matematika Komputasi 3

Proyek klasifikasi teks status kesehatan mental (**Responsi Praktikum Matematika Komputasi 3**) menggunakan representasi fitur **TF-IDF** dan model klasifikasi *supervised learning* menggunakan tiga metode (*Logistic Regression*, *Decision Tree*, dan *Random Forest*).

## Ringkasan Dataset & Pipeline
- **Dataset:** `mental_health_combined_test.csv` (992 data bersih, seimbang 248 sampel per kelas: `Anxiety`, `Depression`, `Normal`, `Suicidal`).
- **Tahapan:**
  1. *Data preprocessing* (penghapusan *missing value* & duplikat, *lowercasing*, penghapusan URL, karakter non-alfabet, dan perapihan spasi).
  2. *Visualisasi data* (distribusi jumlah sampel per kelas dan sebaran panjang kata antar kelas).
  3. *Pembagian data* (`80%` *training* = 793 data, `20%` *testing* = 199 data dengan `stratify`) dan vektorisasi `TfidfVectorizer`.
  4. *Klasifikasi & evaluasi* menggunakan *Accuracy*, *Precision*, *Recall*, dan *F1-Score* (*weighted*).

## Hasil Evaluasi Model
| Metode | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Logistic Regression** | **0.6382** | **0.6436** | **0.6382** | **0.6403** |
| **Random Forest (Gini)** | 0.6281 | 0.6317 | 0.6281 | 0.6262 |
| **Decision Tree (Gini)** | 0.5176 | 0.5326 | 0.5176 | 0.5217 |

**Ringkasan Analisis:** **Logistic Regression** mencatat performa terbaik pada data uji, diikuti oleh **Random Forest** yang lebih stabil dibanding **Decision Tree** tunggal pada fitur teks yang *sparse*. Kelas `Normal` cenderung lebih singkat dan lebih mudah dikenali, sementara kekeliruan terbanyak terjadi antara `Depression` dan `Suicidal`.

## Cara Menjalankan
1. Buka file *notebook* (`.ipynb`) di **Google Colab** atau lingkungan Jupyter/VS Code.
2. Pastikan file `mental_health_combined_test.csv` berada di direktori kerja yang sama (atau di-upload ke `/content/` di Google Colab).
3. Jalankan seluruh sel secara berurutan dari awal hingga akhir.
