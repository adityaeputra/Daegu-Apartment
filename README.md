# Daegu-Apartment

## **Latar Belakang**
Perkembangan kota besar menyebabkan kebutuhan akan hunian meningkat secara signifikan. Apartemen menjadi salah satu solusi utama karena keterbatasan lahan dan tingginya aktivitas ekonomi. Namun, penentuan harga jual apartemen tidaklah sederhana. Harga dipengaruhi oleh banyak faktor, baik internal (luas unit, tahun bangunan, fasilitas dalam apartemen) maupun eksternal (jarak ke stasiun subway, jumlah fasilitas publik di sekitar, jumlah sekolah/universitas, dsb).

Ketidakmampuan dalam menentukan harga yang sesuai dapat merugikan pihak penjual maupun pembeli. Jika harga terlalu tinggi, apartemen sulit terjual. Jika terlalu rendah, penjual kehilangan potensi keuntungan. Oleh karena itu, dibutuhkan suatu pendekatan berbasis data untuk membantu memprediksi harga jual apartemen dengan lebih akurat.

--- 

## **Permasalahan**

1. Fitur apa saja yang paling berpengaruh dalam menentukan harga apartemen?
2. Seberapa akurat model machine learning dalam memprediksi harga jual apartemen dibandingkan dengan harga sebenarnya di pasar?

--- 

## **Tujuan**

1. Membangun model prediksi harga apartemen berbasis machine learning dengan target variabel SalePrice.
2. Menyediakan insight yang dapat membantu pemilik, investor, maupun agen properti dalam menentukan harga jual apartemen secara lebih objektif.

---

## **Pendekatan Analisis**

1. Data Understanding & Preprocessing
    - Analisis deskriptif dataset (distribusi, missing values, outliers).

    - Encoding categorical data seperti Hallway Type dan SubwayStation.

    - Scaling fitur numerik seperti Size(sqft) atau YearBuilt.

2. Exploratory Data Analysis (EDA)
    - Korelasi antara setiap fitur dengan SalePrice.
    - Visualisasi sebaran harga berdasarkan faktor tertentu (misalnya harga vs jarak ke subway).

3. Modeling
    - Linear Regression
    - K-Nearest Neighbors Regressor (KNN)
    - Decision Tree Regressor
    - Support Vector Regressor (SVR)
    - Random Forest Regressor
    - AdaBoost Regressor
    - Gradient Boosting Regressor
    - Voting Regressor
    - Stacking Regressor
    - Extreme Gradient Boosting (XGBoost Regressor)

  ---
  
## **Metrik Evaluasi**

Karena ini kasus regresi, metrik yang relevan:

- **MAPE (Mean Absolute Percentage Error)**: mengukur rata-rata kesalahan dalam bentuk persentase terhadap nilai aktual, sehingga lebih mudah diinterpretasikan dalam konteks bisnis.

- **MAE (Mean Absolute Error)**: seberapa rata-rata besar kesalahan prediksi harga.

- **RMSE (Root Mean Squared Error)**: menghitung kesalahan dengan penalti lebih besar untuk error yang tinggi.

---

# **Data Understanding & Cleaning**

- Dataset merupakan data harga jual apartemen di kota Daegu, Korea Selatan.

- Setiap baris data merepresentasikan informasi terkait karakteristik sebuah unit apartemen dan faktor lingkungan di sekitarnya.

**Attributes Information**

| **Attribute** | **Data Type** | **Description** |
| --- | --- | --- |
| HallwayType | Object | Tipe koridor/hallway apartemen |
| TimeToSubway | Object | Waktu tempuh (menit) ke stasiun subway terdekat |
| SubwayStation | Object | Nama stasiun subway terdekat |
| N_FacilitiesNearBy(ETC) | Float | Jumlah fasilitas umum lain di sekitar apartemen |
| N_FacilitiesNearBy(PublicOffice) | Float | Jumlah fasilitas kantor pemerintahan di sekitar apartemen |
| N_SchoolNearBy(University) | Float | Jumlah universitas di sekitar apartemen |
| N_Parkinglot(Basement) | Float | Jumlah kapasitas parkir basement |
| YearBuilt | Integer | Tahun bangunan apartemen dibangun |
| N_FacilitiesInApt | Integer | Jumlah fasilitas yang tersedia di dalam kompleks apartemen |
| Size(sqft) | Integer | Luas unit apartemen dalam satuan kaki persegi |
| SalePrice | Integer | Harga jual apartemen (dalam Won) |

--- 

# Exploratory Data Analysis: Distribusi dan Outlier

<img width="1616" height="838" alt="image" src="https://github.com/user-attachments/assets/4a33bc9a-1d1d-4fc2-9d00-0a2a95830268" />

<img width="704" height="453" alt="image" src="https://github.com/user-attachments/assets/439ac87e-4191-422f-a400-07f68ad5b37f" />

- Sebagian besar fitur numerik menunjukkan sebaran data yang cukup lebar, menandakan adanya variasi signifikan antar apartemen.
- Fitur Size(sqft) memiliki beberapa outlier di sisi atas, yang menunjukkan adanya apartemen dengan ukuran jauh lebih besar dibanding rata-rata.
- Meskipun terdapat outlier, data tersebut masih dapat merepresentasikan variasi alami di pasar apartemen (misalnya apartemen premium atau luas).
- Tidak ditemukan anomali ekstrem yang perlu dihapus pada tahap ini, namun fitur dengan outlier tinggi dapat dipertimbangkan untuk normalisasi atau transformasi log pada tahap modeling.

---

# Benchmarking Model: Analisis Hasil Evaluasi

<img width="209" height="170" alt="image" src="https://github.com/user-attachments/assets/5d0f30a5-5123-42bd-86a2-104e852ef6c0" />

**Summary Hasil Benchmarking 10 model**

- Berdasarkan nilai rata rata MAPE, XGBoost & Decision Tree adalah 2 model terbaik.
- Selanjutnya, akan dilakukan tuning pada 2 benchmark model terbaik, yaitu XGBoost dan Decision Tree.

--- 

# Tuning 2 Model Terbaik: XGBoost & Decision Tree

**Parameter Terbaik Setelah Tuning**

- XGBoost
  - n_estimators: 300
  - max_leaves: 5
  - max_depth: 5


- Decision Tree
  - criterion: absolute_error
  - max_depth: 7

**Perbandingan Hasil Evaluasi Setelah Tuning**

<img width="185" height="43" alt="image" src="https://github.com/user-attachments/assets/fd0176b6-cadc-4bce-8c9a-846ca3ed5576" />

- Berdasarkan nilai MAPE, model Decision Tree menunjukkan hasil sedikit lebih baik dibanding XGBoost.
- Namun, berdasarkan MAE dan RMSE, model XGBoost memiliki performa prediksi yang lebih stabil dan akurat secara keseluruhan.
- Dengan demikian, XGBoost direkomendasikan sebagai model terbaik untuk prediksi harga apartemen karena menghasilkan error absolut dan root mean square yang lebih kecil setelah tuning.


--- 

# Conclusion

1. Berdasarkan hasil evaluasi model setelah dilakukan tuning terhadap dua algoritma (**Decision Tree Regressor** dan **XGBoost Regressor**) diperoleh hasil sebagai berikut:

    - Model **Decision Tree** memiliki nilai **MAPE (Mean Absolute Percentage Error)** yang lebih rendah (18.62%) dibandingkan XGBoost (19.46%), menunjukkan performa yang lebih baik dalam hal akurasi relatif terhadap nilai aktual.

    - Namun, model **XGBoost** menghasilkan nilai **MAE (Mean Absolute Error) dan RMSE (Root Mean Squared Error)** yang lebih kecil dibandingkan Decision Tree, yang berarti model XGBoost memiliki kesalahan prediksi absolut dan kesalahan besar (outlier) yang lebih rendah.

Secara keseluruhan, kedua model memiliki performa yang relatif sebanding, dengan keunggulan Decision Tree pada stabilitas persentase error (MAPE), sedangkan XGBoost unggul pada akurasi absolut (MAE & RMSE).


---

2. Limitasi Model

Model memiliki keterbatasan dalam menangani variasi kategori dan rentang nilai numerik pada data.

Beberapa variabel kategorikal seperti:
- SubwayStation memiliki 8 kategori unik
- N_FacilitiesNearBy(PublicOffice) juga memiliki 8 kategori
- serta N_SchoolNearBy(University) memiliki 6 kategori


Selain itu, pada variabel numerik seperti:
- N_Parkinglot(Basement) (rentang nilai dari 0 hingga 1321)
- Size(sqf) (rentang 135 hingga 2337)

Variabel waktu seperti YearBuilt juga memiliki 16 nilai unik dengan rentang 1978–2015, yang dapat membatasi kemampuan model dalam memahami tren temporal jangka panjang.



---



3. Dampak Model Terhadap Akurasi dan Efisiensi Penentuan Harga

- **Kondisi Sebelum Ada Model (Manual / Intuisi)**

Sebelum adanya model, harga apartemen umumnya diperkirakan secara manual berdasarkan intuisi agent, appraisal, atau patokan umum di pasar.

Tanpa bantuan model, tingkat error bisa sangat tinggi, berkisar ±30–40%.

Contohnya, jika harga apartemen seharusnya ₩500 juta, estimasi manual bisa meleset sekitar ₩150–200 juta.

Akibatnya:

Overpricing → Apartemen lama terjual, mengganggu cashflow dan meningkatkan biaya operasional.

Underpricing → Apartemen cepat terjual, tapi developer atau agent kehilangan potensi profit besar.



- **Kondisi Setelah Ada Model (MAPE 19%)**

Model hasil pengujian menunjukkan MAPE sekitar 19%, artinya rata-rata error prediksi hanya 19% dari harga sebenarnya.

Jika harga apartemen senilai ₩500 juta, rata-rata kesalahan prediksi hanya sekitar ₩95 juta.

Dibandingkan prediksi manual (error 35% atau sekitar ₩175 juta), selisih error berkurang sekitar ₩80 juta per unit.

Artinya:

Developer dapat menentukan harga lebih akurat, mengurangi risiko kehilangan margin keuntungan.

Buyer bisa mendapatkan harga yang lebih fair dan transparan.

Perputaran penjualan meningkat, karena harga lebih sesuai dengan kondisi pasar aktual.

- **Contoh Kuantifikasi Profit/Loss**

Misal:

Developer menjual 200 unit apartemen per tahun, dengan harga rata-rata ₩500 juta/unit.

    - Sebelum ada model: 
    Error ±35% → potensi kesalahan harga rata-rata ₩175 juta/unit.
    Total potensi loss: ₩35 miliar/tahun (200 × 175 juta).

    - Setelah pakai model (MAPE 19%):
    Error turun jadi ₩95 juta/unit → total potensi loss hanya ₩19 miliar/tahun (200 × 95 juta).

Benefit dari model:
Efisiensi potensi kerugian hingga ₩16 miliar per tahun, sekaligus mempercepat penjualan dan meningkatkan margin keuntungan.


--- 

# Recommendation
Jika tujuan utama proyek adalah meminimalkan kesalahan relatif terhadap harga sebenarnya (misalnya untuk keperluan estimasi harga properti agar tidak jauh dari nilai pasar), maka Decision Tree Regressor dapat dipilih sebagai model akhir.

Namun, jika prioritas utama adalah meningkatkan presisi absolut dan mengurangi pengaruh outlier, maka XGBoost Regressor lebih disarankan untuk digunakan.
