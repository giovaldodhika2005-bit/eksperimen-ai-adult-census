# Eksperimen Klasifikasi & Evaluasi Fairness pada Dataset Adult Census Income

Repository ini berisi kode eksperimen, analisis eksplorasi data (EDA), serta evaluasi performa dan keadilan model (*fairness*) pada dataset **Adult Census Income** (`adult.csv`).

## Fokus Eksperimen
1. **Perbandingan Performa Klasifikasi** pada data tidak seimbang (75,92% `<=50K` vs 24,08% `>50K`) menggunakan metrik **Macro-F1**, **PR-AUC**, dan **ROC-AUC**.
2. **Analisis Dampak Penghapusan Atribut Sensitif (`sex` & `race`)** terhadap perubahan skor **Macro-F1** serta kesenjangan prediksi positif (**Demographic Parity Gap**).

## Metode
- **Baseline:** Naïve Bayes & Logistic Regression
- **Metode Utama:** Bayesian Network & Multi-Layer Perceptron (PyTorch)

## Struktur File
- `01_EDA_Adult_Census.ipynb`: Inspeksi kualitas data, distribusi kelas, korelasi fitur, dan deteksi variabel proksi (*Cramér's V*).
- `02_Eksperimen_Model_dan_Fairness.ipynb`: *Preprocessing*, pelatihan model, dan evaluasi metrik performa serta *demographic parity gap*.
- `laporan_progres_eksperimen.pdf`: Ringkasan progres EDA dan hasil awal eksperimen.
