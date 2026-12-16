# Review Paper dan GitHub: Prediksi Prestasi Akademik Mahasiswa Menggunakan Machine Learning sebagai Implementasi Smart Education 

**Nama:** Bella Umamah 
**NPM:** 1052600067  
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## 1. Permasalahan

Penelitian ini mendukung Smart Education karena data akademik digunakan untuk membantu dosen dan institusi pendidikan mengenali mahasiswa yang berisiko mendapatkan nilai rendah lebih awal, sehingga dapat diberikan pendampingan.

**Jenis data:** teks dan number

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

**Notebook yang dicoba:** Hasil Perhitungan Random Forest akurasi tertinggi di Google Colab.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/04784c64-1291-435f-9b87-19d8ec4bd319" />

Contoh jika error:
> Muncul Starting RandomizedSearchCV... this will be much faster.
Fitting 3 folds for each of 20 candidates, totalling 60 fits pada sel Non-Linear SVR sehingga saya screenshoot hasil akurasi random forest dari github 

## 9. Sumber

1. Yağcı, M. (2022). Educational data mining: Prediction of students’ academic performance using machine learning algorithms. Smart Learning Environments, 9, Article 11. https://doi.org/10.1186/s40561-022-00192-z
2. Repositori Student Performance Prediction Dataset: [https://github.com/spMohanty/PlantVillage-Dataset](https://github.com/YoussefMAllam/Student-Performance-Prediction/blob/main/Term_Project_Dataset_20K.csv)
