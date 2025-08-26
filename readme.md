# Laporan Proyek Machine Learning - Valentio Stanley Gunadi

## Domain Proyek

## Latar Belakang
Pada masa kini dan depan, dunia teknologi selalu berkembang tanpa halangan. Dengan adanya teknologi ini, pihak yang berperan menggunakan media sosial untuk menyebar berita terkait Video Game sehingga menciptakan industri Video Game. Game Developer termotivasi dalam mengembangkan Video Game baru untuk menerjun di Industri Video Game. Di Pasar atau Industri Video Game, Video Game terlalu banyak dijual sehingga beberapa pihak penerbit atau Game Developer belum dapat menentukan harga game sendiri karena banyak karakteristik Video Game yang dapat mempengaruhi pemasaran. Tidak hanya hal ini, orang harus berproses perkembangan diri untuk menjadi Game Developer yang mahir karena bersaing dengan Game Developer di Industri Video Game. Oleh karena itu, Data Analyst dan Machine Learning dimanfaatkan untuk mengidentifikasi tren Video Game sebelum mengembangkan Video Game lebih lanjut, dan memprediksi hasil harga penjualan Video Game berdasarkan karakteristik fitur tertentu. 

## Business Understanding

Bagian laporan ini mencakup:

### Problem Statements

Menjelaskan pernyataan masalah latar belakang:
- Bagaimana mengetahui harga Video Game yang ingin dijualkan pada negara Jepang dengan karakteristik fitur tertentu?
- Bagaimana Frekuensi Generasi Video Game yang telah dipublikasikan di pasar penjualan Video Game untuk menentukan Genre Video Game dalam pengembangan lebih lanjut?
- Dari data video game telah terdata, perusahaan perusahaan penerbit Video Game apa yang menjual sebuah Video Game berharga tinggi pada setiap negara?

### Goals

Menjelaskan tujuan dari pernyataan masalah:
- Mengembangkan algoritma model machine learning yang bertipe Regresi untuk memprediksi harga video game yang dijualkan berdasarkan fitur kategori, dan harga penjualan pada negara Jepang.
- Menganalisa data dan merancang visualisasi mengenai Frekuensi Genre Video Game yang dipublikasikan di pasar penjualannya untuk mengetahui genre Video Game yang layak untuk dikembangkan lebih lanjut oleh Game Developer maupun Reseller.
- Melakukan Exploratory Data Analyst terhadap data Video Game untuk menemukan hasil insight yang bermakna mengenai perusahaan penerbit Video Game yang menjual sebuah Video Game berharga tertinggi pada setiap negara.

### Solution statements
- Berdasarkan penulisan kode program yang mengenai metrik evaluasi, model machine learning terbaik akan digunakan pada berikutnya adalah Gradient Boosting Regression, yang memiliki nilai Mean Squared Error (MSE) berukuran 0.0658 menggunakan data train, dan berukuran 0.0644 menggunakan data test, dan juga pengukuran Mean Absolute Error (MAE) berukuran 0.0823 menggunakan data train, dan berukuran 0.0836 menggunakan data test, sehingga model tersebut mampu memprediksi harga berikut berdasarkan fitur kategori dan harga penjualan Video Game pada negara Jepang. Oleh karena itu, tujuan dari pernyataan masalah telah dicapaikan.
- Setelah melakukan menganalisa dan merancang visualisasi data berbentuk Frekuensi generasi video game yang dijualkan, Action dan Sports lebih banyak yang dijual dengan alasan preferensi peminat yang lebih tertarik dengan Video Game yang bergenerasi Action. Oleh karena itu, dapat membuat rencana untuk mengembangkan Video Game lebih lanjut sebelum menjual ke pasar. Hal ini telah mencapai tujuan dari pernyataan masalah.
![Count_Genre](images/image.png)
- Setelah melakukan exploratory data analyst terhadap data video game, perusahaan penerbit yang lebih menarik terhadap pembeli antara Nintendo dan Electronic Arts. Nama Perusahaan Penerbit menjadi salah satu bagian penjualan terbaik dari strategi pemasaran untuk menghasilkan pendapatan lebih baik. Maka dari itu, rekomendasi kita menjual Video Game melalui Perusahaan Penerbit yaitu Nintendo dan Electronic Arts. 

## Data Understanding
Pertama, kita perlu dataset untuk memenuhi tujuan dari latar belakang, datasetnya bernama VIDEO GAME SALES. Dataset ini dapat diperoleh dari Kaggle, Kunjungi tautan ini: https://www.kaggle.com/datasets/anandshaw2001/video-game-sales/data . Setelah memperoleh datasetnya, kita dapat memuat data  mencapai jumlah 16598 data dan 11 kolom lalu kemudian, kita dapat memahami seluruh variabel atau fitur pada datasetnya melalui data.info(). Sebagai contoh fiturnya:
- Rank: Peringkat Video Game (Type: Int)
- Name: Nama Video Game (Type: Object)
- Platform: Platform yang digunakan untuk bermain Video Game (Type: Object)
- Year_of_Release: Tahun rilis Video Game (Type: Float)
- Genre: Genre Video Game (Type: Object)
- Publisher: Nama Perusahaan/Lembaga Penerbit (Type: Object)
- NA_Sales: Penjualan Video Game di Amerika Utara (Type: Float)
- EU_Sales: Penjualan Video Game di Uni Eropa (Type: Float)
- JP_Sales: Penjualan Video Game di Jepang (Type: Float)
- Other_Sales: Penjualan Video Game di negara lain (Type: Float)
- Global_Sales: Penjualan Video Game di seluruh dunia (Type: Float)
Pada terhitung banyak jumlah non-null, beberapa kolom tertemukan bahwa jumlah data yang berbeda antara Year dan Publisher. Untuk sementara, kita menangani missing values agar dapat mengeksplorasi dataset dan menghitung secara matematika.

Kedua, kita dapat mengeksplorasi dataset, yakni:
a. merancang statistika dan histogram untuk mengamati perhitungan value.
- Beberapa fitur dapat dihitungkan secara histogram, dapat dilihat langsung di gambar bawah ini.
![Histogram](images/image-1.png)
b. mengkelompokkan kategori khusus tipe data objek (string, char, varchar, dan object terkait) dan numerik seperti (float, int, double, dan numerik terkait). Hal ini dilakukan untuk mempermudah membuat kode program khusus kelompok tertentu mengenai analisa data dan visualisasi seperti bawah ini:
- Visualisasi Data dirancangkan berbentuk Poligon yang menampilkan distribusi antara beberapa value yang sama. Hal ini untuk mengetahui seberapa uniknya value karena banyak kategori pada awal memuat datanya.
![distribution](images/image-8.png)
- Visualisasi Data dirancangkan berbentuk Matriks Korelasi yang menampilkan koefisien korelasi antara beberapa fitur numerik. Hal ini untuk mengetahui seberapa kuatnya hubungan antar fitur, dapat dinilai rentang dari -1 sampai 1
![korelasi-matrix](images/image-2.png)
- Dalam pengerjaan Exploratory Data Analyst, memperoleh hasil rancangan yang mencapai goal dari latar belakang (masalah), yaitu membuat visualisasi mengenai Frekuensi Genre Video Game dan Publisher yang menjual Video Game dengan harga tertinggi pada setiap region.
![Genre-Frequency](images/image-3.png)
![best-publisher-high-table](images/image-5.png)
![best-publisher](images/image-4.png)
Hasil visualisasi ini menjadi insight yang berguna untuk kebutuhan audiens/bisnis. 
1. Pertama, Gambar Genre Frequency artinya teridentifikasi bahwa tipe peminatan Video Game sedang bertren di pasar atau industri Video Game, dimana 5 Tren Tipe Video Game yang layak dalam pengembangannya yaitu, Action, Sports, Misc, Role-Playing, Shooter. Tren tersebut akan membantu Reseller atau Game Developer memahami dan membuat rencana sesuatu untuk mengembangkan Video Game lebih lanjut, sehingga telah mencapai tujuan dari problem pada latar belakang.
2. Kedua, Gambar Best Publisher artinya perusahaan penerbit terbaik dalam pemasaran penjualan Video Game dengan harga tertinggi. Harga-harga Video Game yang dijualkan oleh berbagai perusahaan penerbit. Berdasarkan hasil visualisasi, Nintendo dan Electronic Arts dinyatakan bahwa menjadi pemasaran terbaik dengan harga tertinggi pada negara-negara, yaitu North American, Europan, Japan, dan lain-lain. Hal ini akan membantu reseller yang ingin menerbitkan video game melalui lembaga atau perusahaan, sehingga telah mencapai tujuan dari problem pada latar belakang.

## Data Preparation

1. Pertama-tama, menangani missing values terlebih dahulu karena pada terhitung banyak jumlah non-null, beberapa kolom tertemukan bahwa jumlah data yang berbeda antara Year dan Publisher. Maka dari itu, kita dapat menangani missing values pada dataset agar lebih optimal. Mengisi values pada value yang kosong tidak direkomendasikan dengan alasan terlalu banyak value kategori terlihat unik pada setiap kolom dapat mengakibatkan model bisa jadi mengidentifikasi hasil prediksi yang salah karena identitas objeknya keliru. Identitas objeknya keliru yang disebabkan oleh pengisian hasil nilai sebelah terhitung menggunakan fillna, seharusnya berbeda karena setiap nama, year, fitur kategori, dan harga pada region juga berbeda akan mempengaruhi harga sebenarnya. Selain ini, memeriksa duplikasi dan mendapat hasil nol lalu menuju ke langkah berikutnya.

2. Kedua, memeriksa anomali pada data terlebih dahulu, yang difilter oleh fitur numerikal, yaitu memeriksa outlier untuk mengetahui nilai berbeda sangat jauh dan ternyata semua fitur juga lebih jauh berbeda, namun penanganan outlier tidak direkomendasikan karena nanti kita akan kehilangan informasi data padahal setiap nama game punya sifat berbeda maupun harga. Sementara itu, PCA juga diamati bahwa seberapa tingginya korelasi pada fitur, tingginya korelasi menunjukkan data yang berulang atau redudant, namun penanganan PCA tidak direkomendasikan karena kita juga kehilangan data padahal setiap nama game punya sifat berbeda maupun harga.
2. Encoding memiliki berbagai jenis encoding untuk mengubah kategori ke dalam bentuk numerik agar mempermudah pelatihan model karena model hanya bisa menerima data yang berisi numerik. Untuk dataset ini, frekuensi encoding lebih direkomendasikan untuk mengubah fitur-fitur kategori, yaitu Platform, Genre, dan Publisher. Namun, secara praktis, diperkenankan menggunakan LabelEncoder() mudah memahami dataset yang telah dibedahkan hanya untuk sementara.
3. Memilih fitur hubungan yaitu Platform, Genre, Year, Publisher untuk masuk ke dalam variabel X dan fitur target yaitu JP_Sales untuk masuk ke dalam variabel Y. Fitur tertentu ke dalam variabel X karena setiap karakteristik game dapat mempengaruhi harga sedangkan fitur target yang ditentukan karena fiturnya merupakan target harga pada negara jepang yang diinginkan sebelum menjual ke pasar. Setelah memilih data ke dalam fiturnya, membagi data fiturnya menjadi data train sebesar 80% dan data test sebesar 20%. Data Train digunakan untuk melatih model machine learning sehingga mendapat mampu. Sementara ini, data test digunakan untuk menguji pengetahuan model yang telah dilatih sebelumnya. Dalam serangkaian proses pengerjaan ini, total keseluruhan dataset 16.291, yang akan dibagi dengan 0.2 menjadi data train sejumlah 13032 dan data test sejumlah 3259, dengan fitur hubungan yakni Platform, Genre, Year, Publisher, dan fitur target adalah JP Sales.

## Modeling
- Memilih berbagai algoritma model machine learning yang cocok untuk memprediksi harga. Beberapa algoritma model machine learning tertentu yang digunakan adalah K-Nearest Neighbor Regression, Random Forest Regression, Decision Tree Regression, Boosting Regression, Linear Regression, Gradient Boosting Regression, Lasso Regression, Least Angle Regression, dan Neural Network Regression. Dalam proses pengerjaan ini, setiap model machine learning memiliki hyperparameter yang berbeda. 

Cara kerja algoritma dapat dijelaskan secara detail di bawah ini:
1. K-Neighbors Regressor
Algoritma KNN menggunakan ‘kesamaan fitur’ untuk memprediksi nilai dari setiap data yang baru, dimana nilai terdapat di dalam setiap data baru berdasarkan seberapa miripnya titik dalam pelatihan. KNN bekerja dengan membandingkan jarak satu sampel ke sampel pelatihan lain dengan memilih sejumlah k tetangga terdekat (dengan k adalah sebuah angka positif). Di dalam notebook, model ini mendapat parameter N sebagai k (tetangga), berisi 2 karena mendapat hasil mse cukup rendah ketika telah dieksekusikan secara signifikan.

2. Random Forest Regressor
Algoritma Random Forest merupakan sebagian gabungan dari algoritma decision tree versi bagging. Algoritma model prediksi yang terdiri dari beberapa model dan bekerja secara bersama-sama, yang disebut model ensemble (group) learning. Di sisi model ensemble dapat dibalikan, sekelompok model bekerjasama dalam menyelesaikan masalah akan memungkinkan tingkat keberhasilan lebih tinggi dibanding model bekerja sendiri. Model ini membuat keputusan pada setiap pohon akan sangat bervariasi dan menghasilkan hasil dengan cara memprediksi rata-rata seluruh pohon dalam model ensemble.

3. Boosting
Boosting merupakan teknik yang berada pada model akan dilatih secara berurutan atau proses iterasi. Dengan ini, model dapat memperbaiki kesalahan dari model pertama secara iterasi dan ditambahkan terus sampai mencapai jumlah maksimum model. Algoritma boosting terdiri dari dua metode yaitu Adaptive Boosting dan Gradient Boosting. Adaptive Boosting memiliki parameter learning rate dan random state. Sedangkan, Gradient Boosting juga mendapat parameter yang sama dengan parameter adaptive boosting dan tambahan yaitu, n estimator dan max depth. Secara algoritma, adaptive boosting menentukan bobot yang sama pada setiap data lalu kemudian titik data data akan disesuaikan dengan bobot tertentu pada setiap decision tree. Sementara ini, Gradient Boosting yang bekerja menambahkan dan mencampurkan model lama (dianggap lemah) untuk menjadi model baru yang lebih kuat secara iteratif.

4. Decision Tree
Decision Tree merupakan algoritma yang berbentuk struktur pohon, bentuknya digunakan untuk menemukan hasil pada subset paling akhir dan kecil secara rekursif. Subset akhir dan kecil dapat disebabkan oleh memecah atau membagi dataset menjadi subset seperti hierarki. Hasil subset akhir dan kecil dapat mewakili sebuah langkah yang menentukan keputusan yang tepat sehingga memandu pilihan terbaik. Di dalam notebook, algoritma ini menggunakan parameter max_depth untuk membatasi kedalaman maksimum pada subset yang sedang berjalan secara rekursif, dan sisanya tidak di set karena sudah disesuaikan maka jadi default.
https://scikit-learn.org/stable/auto_examples/tree/plot_tree_regression.html

5. Linear Regression 
Linear Regression merupakan sebuah model yang menunjukkan bahwa hubungan antara satu variabel dependen (output) dan satu atau lebih variabel independen (input). Secara algoritma, merancang persamaan grafik garis antara dua fitur data (dua variabel data) untuk mengetahui hasil prediksi nilai kontinu berdasarkan data yang dimasukkan. Di dalam notebook, model ini masih memiliki parameter secara default, yaitu fit_intercept (default=True), copy_X (default=True), n_jobs (default=None), positive (default=False). Maka dari itu, modelnya masih bisa dieksekusikan lebih lanjut.
https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html

7. Lasso Regression
Lasso Regression merupakan algoritma regresi yang menggunakan regularisasi L1 yang dapat membantu menambahkan jumlah nilai absolut dari koefisien sebagai function selama pelatihan model. Algoritma ini dapat meminimalkan nilai koefisien dengan menggunakan regularisasi L1 sehingga mendekati nilai nol akan mampu menghasilkan model lebih sederhana. Di dalam notebook, model ini memiliki parameter juga secara default sehingga dapat dieksekusikan lebih lanjut seperti melatih model dan menguji model yang memprediksi harganya.
https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Lasso.html

8. Neural Network Regression
Neural Network merupakan algoritma neural yang mengikuti cara kerja sel saraf pada otak manusia untuk mengenali pola yang diketahui oleh manusia. Model ini terdiri dari lapisan-lapisan neuron saling terhubung, setiap neuron menerima input, mengirimkan output, dan belajar dari data yang dimasukkan. Di dalam notebook, model ini memiliki beberapa parameter, yakni alpha (alpha berarti Regularisasi L2 dibagi dengan ukuran sampel saat ada kerugian {loss}), random state beserta dengan max iter, dan sisanya di-default sehingga bisa dieksekusikan lebih lanjut.
https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPRegressor.html

Beberapa model mendapat hyperparameter yang diperlukan, yaitu:
1. Random State merupakan generator menghasilkan random number
2. Maksimal Depth merupakan batasan kedalaman maksimum dalam struktur hierarki dapat berupa pohon, berarti secara algoritma, ukuran seberapa banyak pohon dapat membelah (splitting) untuk membagi setiap node ke dalam jumlah pengamatan yang diinginkan
3. N estimator merupakan jumlah trees (pohon) di forest. Ini cocok untuk decision tree, random forest, gradient boosting
4. N jobs merupakan jumlah job (pekerjaan) mengontrol thread atau proses yang berjalan secara paralel
5. Max Iter merupakan maksimum jumlah iterasi sebagai pembatas pelatihan model secara bertahap, seperti epochs
6. Learning Rate merupakan bobot diterapkan pada setiap regressor dalam masing-masing proses iterasinya 

- Setelah mengeksekusikannya, berbagai algoritma model machine learning tertentu yang menjadi tempat perbandingan metrik evaluasi antara Mean Squared Error (MSE) dan Mean Absolute Error (MAE). Setelah mengamati tempat perbandingan model machine learning tersebut, model machine learning terbaik adalah Gradient Boosting Regression, dengan memiliki nilai MSE mencapai 0.0658 (data train) & 0.0644 (data test), dan MAE mencapai 0.0823 (data train) & 0.0836 (data test). Namun untuk memudahkan, dapat dilanjutkan dengan tahap evaluation 

## Evaluation
Dalam proses pengerjaan proyek ini, menggunakan metrik evaluasi, yaitu Mean Squared Error (MSE) dan Mean Absolute Error (MAE), untuk mengukur seberapa kesalahan prediksi harga terhadap fitur-fitur yang dimasukkan.
- MSE digunakan untuk menghitung jumlah selisih kuadrat rata-rata nilai sebenarnya dengan nilai prediksi.
- MAE digunakan untuk menghitung jumlah selisih absolut/mutlak rata-rata nilai sebenarnya dengan nilai prediksi.
Jadi, untuk mengukur model dapat menggunakan MSE akan menghasilkan nilai berupa jumlah selisih kuadrat rata-rata. Apabila data train dan data test yang sangat mendekati, maka dinyatakan berhasil dan dilanjutkan untuk deploy.
Dalam proses pengerjaan proyek ini, model terbaik adalah Gradient Boosting Regression yang memiliki nilai MSE mencapai 0.0702 menggunakan data test yang mendekati dengan nilai MSE mencapai 0.0637 menggunakan data train. Namun secara nilai terendah, model lain juga memperoleh nilai MSE terendah dan masih dianggap overfitting karena nilai MSE pada data test dan data train sangat menjauhi. Untuk hasil MAE, Gradient Boosting juga masih dianggap model terbaik karena nilai MAE mencapai 0.0826 menggunakan data test yang sangat mendekati dengan nilai MAE mencapai 0.0818 menggunakan data train, dan secara nilai terendah, model lain juga memperoleh nilai MAE terendah masih dianggap overfitting karena nilai MAE pada data test dan data train sangat menjauhi, namun ada sebuah model yang hampir sama dengan model Gradient Boosting adalah Random Forest tetapi kita dapat mengamati MSE tidak hanya MAE, MSE Random Forest lebih tinggi dari MSE Gradient Boosting. Maka dari itu, Model Gradient Boosting dinyatakan menjadi model terbaik.
Data daftar nilai MSE beserta dengan MAE dapat dilihat langsung pada DataFrame di sini.
![Daftar-MSE-MAE](images/image-9.png)
![Daftar-MSE-MAE-Part 2](images/image-10.png)

Untuk lebih mudah, dapat melihat rancangan visualisasi langsung di sini
![Visualisasi Model](images/image-6.png)

Dengan demikian, model tersebut dapat digunakan untuk memprediksi harga berikutnya. Untuk mendukung bukti pemrediksi harga yang tepat, berikut gambar dapat diamati di bawah ini:
![Prediksi Harga](images/image-7.png)