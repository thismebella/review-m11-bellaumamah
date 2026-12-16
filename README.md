# Review Paper dan GitHub: Prediksi Prestasi Akademik Mahasiswa Menggunakan Machine Learning sebagai Implementasi Smart Education 

**Nama:** Bella Umamah 
**NPM:** 1052600067  
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## 1. Permasalahan

Penelitian ini mendukung Smart Education karena data akademik digunakan untuk membantu dosen dan institusi pendidikan mengenali mahasiswa yang berisiko mendapatkan nilai rendah lebih awal, sehingga dapat diberikan pendampingan.

**Jenis data:** teks

## 2. Referensi

| | |
|---|---|
| **Judul paper** | Educational data mining: prediction of students’ academic performance using machine learning algorithms |
| **Penulis & tahun** | Mustafa Yağcı (2022) |
| **Jurnal / konferensi** | Smart Learning Environments (2022) |
| **DOI / link paper** | https://link.springer.com/article/10.1186/s40561-022-00192-z |
| **Repositori GitHub** | https://github.com/YoussefMAllam/Student-Performance-Prediction |

## 3. Metode

Kinerja beberapa algoritma Machine Learning, yaitu Random Forest, Nearest Neighbour, Support Vector Machine (SVM), Logistic Regression, Naïve Bayes, dan K-Nearest Neighbour (KNN), dihitung dan dibandingkan untuk memprediksi nilai ujian akhir mahasiswa.

## 4. Alur Proses

1. **Data:** Dataset yang digunakan terdiri dari nilai akademik 1.854 mahasiswa yang mengikuti mata kuliah Bahasa Turki I di salah satu universitas negeri di Turki pada semester ganjil tahun akademik 2019–2020.
2. **Pra-pemrosesan:** Data akademik dari 1.854 mahasiswa disiapkan dengan menggunakan tiga parameter, yaitu nilai ujian tengah semester (UTS), jurusan, dan fakultas. Data tersebut digunakan sebagai variabel masukan untuk proses prediksi nilai ujian akhir.
3. **Pemodelan:** Menggunakan enam algoritma Machine Learning (Random Forest, Nearest Neighbour, SVM, Logistic Regression, Naïve Bayes, dan KNN) untuk memprediksi nilai ujian akhir mahasiswa.
4. **Evaluasi:** Metode	Akurasi Random Forest	74,6%; Neural Network	74,6%; SVM	73,5%; Logistic Regression	71,7%; Naïve Bayes	71,3%
KNN	69,9%; Kesimpulan: Metode dengan akurasi tertinggi adalah Random Forest dan Neural Network, masing-masing sebesar 74,6%.

## 5. Kelebihan

1. Membandingkan enam algoritma Machine Learning sehingga dapat diketahui metode yang lebih baik.
2. Menggunakan data nyata dari 1.854 mahasiswa.
3. Menggunakan variabel yang sederhana, yaitu nilai ujian tengah semester, jurusan, dan fakultas.
4. Dapat membantu mendeteksi mahasiswa yang berisiko gagal lebih awal.
5. Hasil penelitian dapat mendukung pengambilan keputusan dalam bidang pendidikan (Smart Education).

## 6. Keterbatasan

1. Data hanya berasal dari satu universitas di Turki.
2. Variabel yang digunakan masih terbatas pada nilai UTS, jurusan, dan fakultas.
3. Akurasi prediksi hanya sekitar 70–75%, sehingga hasil prediksi belum sepenuhnya akurat.
4. Hasil penelitian belum tentu berlaku untuk semua universitas.

## 7. Insight

Machine Learning dapat membantu memprediksi prestasi mahasiswa berdasarkan data akademik. Dengan prediksi tersebut, dosen dapat lebih awal mengidentifikasi mahasiswa yang berisiko gagal dan memberikan bimbingan atau pendampingan.

## 8. Uji Coba di Google Colab

**Notebook yang dicoba:** Hasil Perhitungan Gradient Boosting akurasi tertinggi di Google Colab setelah peneliti melakukan pengembangan dibandingkan metode random forest

https://colab.research.google.com/drive/1GWwRqMHKt6wrIQ30YTVniCeC2yPUltSh#scrollTo=_rlhZEMRkc5K&fullscreenOutput=true 

Before SMOTE:
 pass_fail
1    14439
0     1081
Name: count, dtype: int64

After SMOTE:
 pass_fail
1    14439
0    14439
Name: count, dtype: int64

========== Logistic Regression ==========
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ee550430-18ac-471a-9b26-f10778440be3" />
Accuracy : 0.8842783505154639
Precision: 0.990077519379845
Recall   : 0.8844875346260388
F1-score : 0.9343087051938551

========== KNN ==========
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ed61cad9-111b-4e3c-b0ae-d0bba16335ec" />
Accuracy : 0.4229381443298969
Precision: 0.9906943450250537
Recall   : 0.38337950138504157
F1-score : 0.5528260435390453

========== SVM ==========
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6bbc227e-20d4-4a9d-b1fb-8bc60e4b6140" />
Accuracy : 0.9337628865979382
Precision: 0.9715893108298171
Recall   : 0.9567867036011081
F1-score : 0.9641311933007676

========== Naive Bayes ==========
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ed7448c6-1d24-461d-8213-8cbaee798a69" />
Accuracy : 0.9115979381443299
Precision: 0.971973418087258
Recall   : 0.9318559556786704
F1-score : 0.9514920096167444

========== Decision Tree ==========
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/416a73cc-d7ef-46dd-8e1c-b5cff3de66a6" />
Accuracy : 0.8855670103092783
Precision: 0.9604421175101804
Recall   : 0.9146814404432133
F1-score : 0.9370034052213394

========== Random Forest ==========
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5698fe2a-9df9-4977-869b-fc55ab8e775d" />
Accuracy : 0.9355670103092784
Precision: 0.9545454545454546
Recall   : 0.9772853185595568
F1-score : 0.9657815494114427

========== Gradient Boosting ==========
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7a10332f-afb9-4d7e-8f5e-5d7d0e158119" />
Accuracy : 0.9360824742268041
Precision: 0.9698155394074902
Recall   : 0.961218836565097
F1-score : 0.9654980523094046
                       Feature  Importance
20               midterm_score    0.053273
19              quiz_avg_score    0.028943
18  assignment_submission_rate    0.023866
17     lecture_attendance_rate    0.023582
36           num_prerequisites    0.001727
4               family_support    0.001314
16     academic_warnings_count    0.000902
13      prior_semester_credits    0.000773
9            high_school_grade    0.000747
32          exam_anxiety_level    0.000490


RandomizedSearchCV: Mencari kombinasi parameter terbaik untuk model Machine Learning :
> Proses Starting RandomizedSearchCV... this will be much faster.
Fitting 3 folds for each of 20 candidates, totalling 60 fits pada sel Non-Linear SVR yang membutuhkan waktu gradle cukup lama, hal ini ternyata ada perbedaan jumlah dataset pada jurnal yaitu 1.854 sedangkan saat ini data yang telah di upload oleh penulis sebanyak 20.000 dataset

## 9. Sumber

1. Yağcı, M. (2022). Educational data mining: Prediction of students’ academic performance using machine learning algorithms. Smart Learning Environments, 9, Article 11. https://doi.org/10.1186/s40561-022-00192-z
2. Repositori Student Performance Prediction Dataset: [https://github.com/spMohanty/PlantVillage-Dataset](https://github.com/YoussefMAllam/Student-Performance-Prediction/blob/main/Term_Project_Dataset_20K.csv)
