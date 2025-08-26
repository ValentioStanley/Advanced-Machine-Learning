# Laporan Proyek Machine Learning - Valentio Stanley Gunadi

## Project Overview

Latar Belakang:
Dunia teknologi mengalami perkembangan sangat pesat tanpa terhentikan. Jumlah pengguna teknologi tidak pernah berhenti untuk bertumbuh secara terus menerus, sehingga kita sudah tidak asing lagi dengan teknologi karena teknologi adalah salah satu bagian dari kebutuhan dan keinginan pengguna sehari-hari. Secara kebutuhan, menggunakan teknologi untuk memenuhi kebutuhan pekerjaan dan produktif seperti bisnis digital, eksplorasi di kursus, pendidikan, dan sebagainya. Sementara ini, secara keinginan, kita menggunakan media sosial, dan sarana media hiburan, seperti Netflix, Youtube, Disney+, Holywood, dan sebagainya. Pada kondisi saat ini, banyak berbagai faktor yang mempengaruhi sarana media hiburan dengan keadaan pengguna teknologi. Secara umum, penggunanya masih kebingungan memilih film karena jumlah film sangat banyak yang masih menarik. Secara umum, Oleh karena itu, masalah tersebut dimanfaatkan menjadi kesempatan untuk mengimplementasikan sistem rekomendasi yang terdiri dari Content Based Filtering maupun Collaborative Filtering. 

## Business Understanding

Bagian laporan ini mencakup:

### Problem Statements

Menjelaskan pernyataan masalah:
- Bagaimana mengetahui dan menemukan genre film lain mirip dengan genre film yang disukai oleh pengguna?
- Dalam proses pemberian rating pada filmnya, bagaimana pengguna memperoleh rekomendasi film yang belum pernah ditonton?
- Teknik Algoritma apa yang lebih efektif akan dimanfaatkan untuk mengintegrasikan pada sistem rekomendasi film lebih lanjut?

### Goals

Menjelaskan tujuan proyek yang menjawab pernyataan masalah:
- Mengembangkan sistem rekomendasi bagian Content based Filtering untuk memberikan rekomendasi genre film yang mirip dengan genre film kesukaan penggunanya.
- Mengembangkan sistem rekomendasi bagian Collaborative Filtering untuk merekomendasikan film tertinggi/teratas lain berdasarkan preferensi pengguna yang telah memberikan nilai berbentuk rating pada film sebelumnya.
- Menguji dan mengevaluasi berbagai kinerja metode algoritma yang lebih ke optimizer untuk mengetahui perbandingan masing-masing algoritmanya sebelum mengintergasikan model terbaik pada sistem rekomendasi.


### Solution statements
- Berdasarkan penulisan kode program mengenai Content based Filtering, menggunakan Cosine Similarity yang adalah salah satu bagian dari teknik penghitung kesamaan, tekniknya dipilihkan karena mampu mengukur kesamaan dalam analisis teks seperti teks di data yang sedang diteliti di sini. Secara kerja, Cosine Similarity mengukur kesamaan antara film-film yang bagian genre, lalu kemudian menghasilkan dan menampilkan nama film-film yang bagian genre mirip dengan genre film yang disukai oleh pengguna seperti seperti gambar di bawah ini.
![Rekomendasi-Film-Content](image.png)
Dari sudut pandang sebagai pengguna, ketika kita menginput nama film dan genrenya kesukaan kita, sistem akan menggunakan Cosine Similarity lalu mengirim data berisi rekomendasi filmnya. Jadi, ini telah mencapai tujuan dari pernyataan masalah.
- Berdasarkan penulisan kode program mengenai Collaborative Filtering, menggunakan algoritma RecommenderNet yang didapatkan dari sumber dicoding untuk mempelajari data yang berisi jumlah pengguna dan jumlah film, beserta dengan Optimizer. Maka memilih data terpisah bernama data rating yang berisi penilaian user terhadap film berupa rating agar algoritmanya dapat menerima dan mempelajari data rating. Setelah pelajarinya kemudian, memprediksi film-film berdasarkan preferensi pengguna yang memberi rating dan belum pernah nonton, dan menghasilkan nilai berupa daftar rekomendasi film. Jadi, ini telah mencapai tujuan dari pernyataan masalah.
![Algoritma-RecommenderNet](images/image-4.png)
![Rekomendasi-Film-Collab](images/image-5.png)

- Berdasarkan penulisan kode program, berbagai algoritma yang telah diimplementasikan pada bagian Collaborative Filtering dan bagian Content based Filtering. 

1. Content based Filtering
- Algoritma yang digunakan: Cosine Similarity untuk mencari kesamaan data genre dari film yang dimasukkan dengan data movie asli. Untuk evaluasi mengenai kinerja algoritma tersebut, menggunakan komputasi metrik yaitu, Precision, Recall, dan F1-Score seperti gambar di bawah ini:
![Evaluation-modelContent](images/image-20.png)

- Precision@K: 1.0000
- Recall@K: 0.1493
- F1-Score@K: 0.2597
Berdasarkan hasil evaluasi di atas, precision dinyatakan bahwa nilainya bagus karena dapat mencapai 100%. Recall dan F1-Score tidak terhitung underfitting karena banyaknya K pada sistem rekomendasi yang digunakan saat ini akan mempengaruhi Recall dan F1-Score. Bila jumlah K pada sistem rekomendasi ditambahkan lebih banyak akan meningkatkan recall dan F1-Score semaksimal mungkin. Tetapi precision lebih baik dengan tujuannya yang merujuk ke rekomendasi peringkat film tanpa luas (keseluruhan data movie asli), sehingga bisa diintegrasikan ke sistem rekomendasi bagian Content based Filtering. 

2. Collaborative Filtering
Secara implementasi, menggunakan log proses training, visualisasi dan fungsi evaluasi lalu mengamati hasil visualisasi dan fungsi evaluasi. 
Log proses training menggambarkan logging mengenai model yang sedang mempelajari data rating dan menghasilkan log berupa nilai RMSE versi train, loss train, nilai RMSE versi valid, dan loss valid, seperti gambar di bawah ini:
![Training-modelCollab](images/image-1.png)

Dari sini kita memperoleh nilai error akhir pada data train sebesar 0.1864 dan nilai error akhir pada data valid sebesar 0.1954. Nilai tersebut bisa dinyatakan cukup bagus, namun untuk lebih praktis, merancang visualisasi di bagian visualisasi.

Hasil visualisasi menggambarkan metrik model dengan masing-masing optimizer seperti di bawah ini:
![Visualisasi-Adam](images/image-21.png)
![Visualisasi-RMSProp](images/image-3.png)
![Visualisasi-SGD](images/image-22.png)
Kondisi tersebut kita ketahui bahwa model dengan optimizer RMSProp menjadi model terbaik dengan alasan Train dan Valid cukup saling berdekatan, garisnya lebih smooth, dan juga mencapai RMSE lebih rendah dari awal saat melakukan training modelnya sehingga menembus epoch ke 21. 

Karena model dengan optimizer RMSProp terpilih, melakukan fungsi evaluasi metrik untuk menguji kinerja model tersebut menggunakan data test yang sebagai data membantu pengujian kualitas model seperti gambar di bawah ini
![Evaluation-modelCollab](images/image-12.png)

Hasil Evaluasi:
Root Mean Squared Error - RMSProp Optimizer: 0.6003485321998596
Loss - RMSProp Optimizer: 0.2072344869375229
Dari sini kita memperoleh nilai error akhir sebesar 0.6003 dan nilai loss akhir sebesar 0.2072. Nilai tersebut telah dinyatakan sudah cukup bagus, sehingga modelnya bisa diintegrasikan ke sistem rekomendasi bagian Collaborative Filtering. 

Semua metode algoritma ini telah mencapai tujuan dari pernyataan masalah. 

## Data Understanding

Pertama, kita mengambil dataset dari link di sini yang bisa menyesuaikan kebutuhan dari Latar Belakang pada Project Overview, Kunjungi tautan dataset ini: https://www.kaggle.com/datasets/parasharmanas/movie-recommendation-system/data . Setelah mengambil datasetnya, kita memuat dan membedahkan dataset antara data rating dan data movie. Data rating mencapai jumlah total 25000095 datarow dengan 4 kolom, dan data movie mencapai jumlah total 62423 datarow dengan 3 kolom. Selanjutnya, kita membedahkan masing-masing datasetnya lagi untuk memahaminya.

1. Data Movie
- movieId: Nomor Identitas film secara unik (Type: int64)
- title: Judul nama film (Type: object)
- genres: Genre Kategori Film (Type: object)

2. Data Rating
- userId: Nomor Identitas Pengguna secara unik (Type: int64)
- movieId: Nomor Identitas film yang mereferensikan Nomor Identitas film asli dari data movie (Type: int64)
- rating: Penilaian film yang rentangnya angka 0.0 - 5.0 (Type: float64)
- timestamp: waktu durasi pemasukkan rating pada film (Type: int64)
Untuk Exploratory Data Analysis, ini sudah termasuk data merged karena menggabungkan data rating dan data movie dengan fitur relevan adalah movieId berarti data rating mendapat fitur tambahan yaitu title dan genres.

3. Memeriksa Missing Values dan Duplikat Values
- Menggunakan fungsi isna() beserta dengan sum() untuk menghitung nilai missing pada data rating dan data movie, lalu kemudian data tersebut tidak terdeteksi missing. Selanjutnya, menggunakan fungsi duplicated() beserta dengan sum() untuk menghitung nilai-nilai terkandung duplikasi pada data rating dan data movie tersebut tidak terdeteksi duplikat namun tidak dianggap signifikan karena sudah ada data identitas antara userId dan movieId, maka setiap nama data dianggap berbeda dengan adanya nomor identitasnya. Langkah ini perlu dilakukan karena bisa mempengaruhi hasil berupa numerik secara statistika.

4. Data Merged (Gabungan antara Data Movie dan Data Rating)
Merancang statistika dan histogram untuk mengamati perhitungan value dan memastikan kekonsistenan value seperti mengetahui apakah value terlihat tidak wajar misalnya setiap kolom terhitung dan hasilnya berbeda sangat jauh. 
Secara insight, fitur timestamp menunjukkan bahwa waktu pemasukkan nilai rating terhadap film berarti setiap user bisa jadi memberi rating sewaktu-waktunya, maka timestamp dianggap tidak signifikan untuk penelitian data. Selanjutnya, rating menunjukkan bahwa penilaian rating terhadap film berbentuk angka rentangnya mulai dari 1.0 sampai 5.0. Setiap film memiliki rating yang berbeda dengan film lainnya, di mana rating sangat kruskial untuk pembuatan film dan pengguna karena mempengaruhi faktor kepercayaan, maka kita bisa mengamati apakah setiap pengguna memberikan nilai sewajarnya seperti mean, standard deviation, dan percentage. Berdasarkan hasil perhitungan menggunakan describe, mean menunjukkan bahwa rata-rata penilaian rating sebesar 3.53 berarti setiap pengguna memberikan nilai rendah +- 3.00 dan nilai tinggi +- 4.5, sedangkan standard deviasi menunjukkan bahwa nilai data individu/sederhana (dari mean) sebesar 1.06, nilai ini lebih kecil daripada nilai mean namun masih dinyatakan cukup karena fitur rating berentang 1.0 - 5.0 dianggap konsisten dan variasinya tidak jauh.
Selanjutnya, fitur userId dan movieId menunjukkan bahwa nomor identitas yang bersifat unik berarti fitur ini teridentifikasi tidak ada duplikasi, dan yang perlu diperhatikan hanya count, min, dan max untuk mengetahui distribusi data identitas. Secara matematis, Distribusi Data Identitas menggambarkan bahwa nomor identitas pada user dan movie sebanyak 25000095.
![Described](images/image-7.png)

Histogram merupakan grafik yang menggambarkan distribusi frekuensi dari data yang bersifat numerik. Dalam pengolahan dataset, beberapa fitur dihitungkan secara histogram dapat dilihat langsung di gambar bawah ini.
![Histogram-DataMerged](images/image-6.png)
Dari sini, kita telah ketahui bahwa fitur userId, movieId, rating, dan timestamp memang sudah teridentifikasi tipe Int dan float sejak informasi mengenai type kolom pada bagian awal langkah Data Understanding. Untuk saat ini, kita mengamati setiap fitur dan menemukan sebuah fitur yang menarik yaitu, rating, di mana rating menampilkan frekuensi rating dari 1 sampai 5 dan kondisi ini diidentifikasi bahwa memiliki plot tinggi dari 2.8 sampai 4.2, dan sisanya lebih rendah, maka dapat disimpulkan bahwa pengguna lebih banyak memberikan nilai rentang 2 - 4

## Data Preparation

1. Memeriksa kata no genres listed and menangani kata tersebut
- Memeriksa data movie yang mengandung kata no genres listed dan menghapus datarow langsung karena adanya kata tersebut bisa mempengaruhi ke model, nanti model bisa jadi memprediksi hasil keliru dengan mematoki genres film yang disukai pada bagian akhir sistem rekomendasi.
2. Mengubah Garis Vertikal pada value genres jadi koma dan spasi
- Mengubah Garis Vertikal menjadi koma dan spasi agar mudah membaca penulisan output pada bagian akhir sistem rekomendasi seperti umum. Secara kerja, menggunakan tokenizing (split dengan garis vertikal) untuk memisahkan satu persatu kata yang ada garis vertikal dan menjadikan kata tersebut sebagai elemen untuk dimasukkan ke dalam array berbentuk daftar kata, lalu kemudian mengubah array menjadi kalimat dengan pemberian koma.
3. Membuat data baru khusus film untuk data movie yang ingin diclean lebih lanjut.
- Membuat data baru khusus film dengan cara instansasi fitur pilihan dari data movie ke data film baru, fitur pilihannya terdiri dari movieId, title, text_akhir (value pada fitur text_akhir berisi value yang ada koma setelah diclean pada langkah sebelumnya). Dilanjutkan dengan renaming kolom atau fitur text_akhir menjadi genres agar lebih praktis dan mudah dianalisa di tahap berikutnya, serta juga tahun dihapuskan pada belakang judul film agar mudah membaca penulisan output pada bagian akhir sistem rekomendasi. 
4. Transformasi masing-masing dataset antara Data Movie untuk Content Based Filtering, dan Data Rating untuk Collaborative Filtering.

1) Transformasi Data for Content Based Filtering
a. Menggunakan TF-IDF Vectorizer untuk mengubah data movie menjadi matriks berisi numerik agar model selanjutnya bisa terima data berupa numerik, di mana TF-IDF Vectorizer merupakan teknik yang mengukur sebuah kata penting dalam dokumen yang relatif kepada pengumpulan dokumen (corpus).
b. Melakukan perhitungan TF-IDF pada data genre untuk menjadi nama fitur agar bisa menghitung value sesuai dengan nama fiturnya, lalu kemudian memotong dan membatasi data movie ke 10001 karena memori library komputasi Cosine Similarity terbatas sehingga tidak mampu menangani keseluruhan data movie, mengubah value dari kolom genres menjadi matriks berisi numerik bersama dengan fitur genres.
![Pengubahan-Vektor-toMatrix](images/image-9.png)
![Matriks-Data-Genres](images/image-8.png)

2) Transformasi Data for Collaborative Filtering
a. Melakukan perhitungan jumlah encoding pada fitur userId dan movieId dari data rating.
b. Membatasi data rating ke 200001 karena model mempelajari data secara menyeluruh akan makan waktu lebih banyak, bisa sampai 70 menit atau lebih per iterasi/epoch, beserta dengan menghapus fitur tidak relevan.
c. Membuat daftar nomor identitas antara userId dan movieId yang lebih unik untuk memproses encoding agar proses encoding akan dipetakan ke dalam data rating sampai data rating mendapat fitur baru yaitu user dan movie encoding, lalu kemudian menghitung jumlah panjangnya user dan movie encoding, dan nilai minimal dan maksimum pada fitur rating.
d. Lanjut dari langkah sebelumnya, mengacak data ratingnya agar model bisa mengenali data yang lebih variatif dan menghindari bias seperti urutan jenis dipotongkan, lalu kemudian memilih fitur user dan movie encoding sebagai fitur hubungan/input, sedangkan fitur rating sebagai fitur target yang berisi rating baru dari hasil x. Setelah ini, membagi data rating menjadi 80% train, 10% valid, 10% test, dimana train digunakan untuk melatih model agar modelnya dapat mengenali data, valid digunakan untuk mengevaluasi kinerja model selama proses pelatihan, test digunakan untuk menguji kinerja akhir model yang telah dilatih sebelumnya. Total data rating sebesar 200001 dibagi menjadi data train sebesar 160000, data validation sebesar 20000, dan data test sebesar 20001.
Menurut pribadi saya, memilih 80:10:10 lebih baik karena datanya telah dibatasi ke 200001 dari total data rating asli sebesar 25000095, dan juga model perlu data train lebih banyak agar dapat mengenali data namun jika memilih 60% maka model bisa jadi memprediksi hasil yang meleset karena hanya mengamati data hampir setengah saja, terutama 20% data valid dan test dicapkan kebesaran.
![acak-dataRating](images/image-11.png)
![data-splitting](images/image-10.png)

## Modeling and Result
Model sistem rekomendasi dikembangkan untuk menyelesaikan masalah, berikut beberapa teknik sistem rekomendasi di bawah ini:
1. Content based Filtering
- Menggunakan Cosine Similarity untuk menghitung nilai kemiripan antara data movie yang ada fitur genre, lalu kemudian memasukkan Cosine Similarity ke dalam DataFrame baru dengan parameter tambahan yaitu, index untuk fitur title dan column untuk title, dan mengukur banyaknya data cosine similarity yang telah dihitungkan sebelumnya.
![Cosine Similarity Model](images/image-19.png)

2. Collaborative Filtering
Memilih dan melatih sebuah algoritma/model yang bernama RecommenderNet, yang berasal dari sumber dicoding. RecommenderNet merupakan sebuah algoritma dari Collaborative dengan tujuan untuk mampu memprediksi peringkat film yang belum ditonton dan merekemondasikan film tersebut kepada pengguna. Dalam proses pengerjaan, algoritma RecommenderNet dapat dituliskan berbentuk kode program seperti gambar di bawah ini 
![Algoritma-RecommenderNet](images/image-4.png)
Cara kerja algoritma RecommenderNet dilakukan dengan memetakan jumlah userId dan jumlah movieId ke dalam vektor melalui embedding matrix (layer embedding), lalu menghitung produk titik antara vektor user dan vektor movie untuk memperoleh nilai skor yang cocok antara user dan movie (rating terprediksi), dilanjutkan dengan menambahkan produk titik dengan user bias dan movie bias.

Beberapa optimizer diterapkan untuk menjadi sebagian di parameter pelatihan yakni, Adam, RMSprop, dan SGD. 
1. Adaptive Moment Estimation (Adam) adalah sebagian dari RMSprop, ia digabungkan dari objek-objek yang diakalkan. Adam merupakan algoritma berbasis urutan gradien pertama dari fungsi objektif stokastik, berdasarkan adaptif yang berestimasi urutan momentum rendah.
2. RMSProp adalah teknik optimasi berbasis gradien yang diterapkan pada pelatihan neural networks untuk menyesuaikan laju secara adaptif berdasarkan akar kuadrat mean gradient. Teknik ini berasal dari back-propagation. Fungsi gradient lebih kompleks ketika data menyebar, contohnya Vanishing Gradients Problem.
3. Stochastic Gradient Descent (SGD) adalah algoritma optimasi yang dapat meminimalkan loss function. Ia juga merupakan sebagian varian dari gradient sederhana descent algoritma tapi memiliki efisiensi dan skalabilitas jadi metode yang digunakan tepat untuk tugas deep learning.
![Optimizer-Various](images/image-14.png)
Reference: 
https://medium.com/analytics-vidhya/a-complete-guide-to-adam-and-rmsprop-optimizer-75f4502d83be
https://www.geeksforgeeks.org/ml-stochastic-gradient-descent-sgd/ 

Dalam proses pelatihan, model ini dilatih dengan menggunakan data train yang telah dibagi sebelumnya dari bagian data splitting pada Data Preparation dan masing-masing optimizer juga. Masing-masing optimizer diterapkan pada pelatihan model untuk mengamati perbandingan evaluasi kinerja model pada proses pelatihan, seperti gambar di bawah ini
![Proses-Pelatihan](images/image-15.png)

Setelah pelatihannya, menggunakan kode program visualisasi untuk merancang visualisasi mengenai pelatihan training agar lebih mudah mengetahui dan memilih model dengan optimizer terbaik. 
Kode program dan dirancangkan seperti gambar di bawah ini:
![kode-program-model](images/image-16.png)
![Visualisasi-Adam](images/image-17.png)
![Visualisasi-RMSProp](images/image-3.png)
![Visualisasi-SGD](images/image-18.png)
Dari sini, kita ketahui beberapa gambar visualisasi sebagai berikut di bawah ini
- Visualisasi adam memiliki garis tidak se-smooth optimizer lain, serta data valid dan train tidak saling berdekatan. Visualisasi ini dinyatakan mungkin bisa jadi overfitting atau data bias karena train dan valid sedikit jauh, terutama garis naik turun jadi tidak lurus.
- Visualisasi RMS memiliki garis cukup lurus, serta data train dan valid saling berdekatan jadi teridentifikasi tidak overfitting dan tidak bias namun bisa jadi overfitting bila menambahkan epoch sebanyaknya. Tetapi epoch tertentu saat ini masih bisa digunakan untuk diintegrasikan lebih lanjut.
- Visualisasi SGD memiliki garis sangat lurus, serta data train dan valid sangat mendekati hingga menempel namun nilai error akhir terindikasi cukup besar dibandingkan dengan optimizer lain berarti model dengan optimizer SGD mungkin sedikit kurang akurat. Maka, SGD tidak memungkinkan bisa diintegrasikan.

Output berupa Top-10 Recommendation dapat disajikan di bawah ini:
1) Content Based Filtering
Sistem rekomendasi bagian Content Based Filtering menggunakan Cosine Similarity, dimana ia merekomendasikan 10 film dan genrenya yang mirip dengan sebuah film dan genre kesukaan pengguna. Cara kerjanya kita menginput nama film yang disukai oleh kita, lalu kemudian sistem akan proses mengambil 10 film lain yang mirip dengan film yang diinputkan tadi berdasarkan genrenya.
![Rekomendasi-Film-Content](images/image.png)
Dari gambar sini, kita ketahui bahwa output menggambarkan 10 Peringkat Rekomendasi berdasarkan genre "Children, Comedy" yang terkandung di nama film "First Kid". Berikut 10 peringkat rekomendasi film dengan genre tersebut dideskripsikan di bawah ini:
- Peringkat 1: Gus
- Peringkat 2: Meet the Deedles
- Peringkat 3: Flintstones in Viva Rock Vegas, The
- Peringkat 4: Richie Rich
- Peringkat 5: Country Bears
- Peringkat 6: Slappy and the Stinkers
- Peringkat 7: Stuart Little 2
- Peringkat 8: No Deposit, No Return
- Peringkat 9: Little Giants
- Peringkat 10: Good Burger

Dari atas, kita dapat interpretasi bahwa hasil sistem rekomendasi bagian Content based Filtering sudah masuk akal karena keseluruhan terdapat genre yang sama dengan bantuan Cosine Similarity. Namun, kita dapat mengunjungi ke tahap berikut adalah evaluasi untuk memastikan hasil kinerja model baik menggunakan metrik.

2) Collaborative Filtering
Dari sini, kita ketahui bahwa sistem rekomendasi bagian Collaborative Filtering menggunakan model RecommenderNet dengan RMSProp, dimana ia merekomendasikan 10 peringkat film berdasarkan hasil prediksi rating film lain yang belum pernah ditonton dan dinilai oleh pengguna A. Dari sudut pandang sebagai penggunanya, kita sudah menonton dan memberikan rating terhadap sebuah film yang sudah diberikan nilai oleh pengguna lain, dan pengguna lain juga sudah pernah menonton dan memberikan rating terhadap film lain yang belum pernah ditonton oleh kita maka jadi diproseskan oleh modelnya untuk merekomendasikan 10 film yang belum pernah ditonton.
![Rekomendasi-Film-Collab](images/image-5.png)
Dari gambar sini, kita ketahui bahwa output menggambarkan nama film dengan rating tertinggi dari pengguna lain serta 10 Peringkat Rekomendasi berdasarkan nama film yang belum pernah ditonton oleh pengguna. Berikut daftar 10 film dengan rating tertinggi dari pengguna lain di bawah ini:
- 1. Apocalypse Now dengan genre Action, Drama, War
- 2. Star Wars: Episode VI - Return of the Jedi dengan genre Action, Adventure, Sci-Fi
- 3. As Good as It Gets dengan genre Comedy, Drama, Romance
- 4. Sixth Sense, The dengan genre Drama, Horror, Mystery
- 5. What Lies Beneath dengan genre Drama, Horror, Mystery

Selanjutnya, berikut 10 peringkat rekomendasi film di bawah ini:
- Peringkat 1: Dr. Strangelove or: How I Learned to Stop Worrying and Love the Bomb dengan genre Comedy, War
- Peringkat 2: Godfather, The dengan genre Crime, Drama
- Peringkat 3: Casablanca dengan genre Drama, Romance
- Peringkat 4: Citizen Kane dengan genre Drama, Mystery
- Peringkat 5: Monty Python and the Holy Grail dengan genre Adventure, Comedy, Fantasy
- Peringkat 6: Godfather: Part II, The dengan genre Crime, Drama
- Peringkat 7: Fight Club dengan genre Action, Crime, Drama, Thriller
- Peringkat 8: Spirited Away (Sen to Chihiro no kamikakushi) dengan genre Adventure, Animation, Fantasy
- Peringkat 9: My Neighbor Totoro (Tonari no Totoro) dengan genre Animation, Children, Drama, Fantasy : Adventure, Animation, Fantasy
- Peringkat 10: Nausicaä of the Valley of the Wind (Kaze no tani no Naushika) dengan genre Adventure, Animation, Drama, Fantasy, Sci-Fi

Dari atas, kita dapat interpretasi bahwa hasil sistem rekomendasi bagian Collaborative Filtering sudah masuk akal karena keseluruhan hasil nama film yang belum pernah ditonton dengan bantuan algoritma RecommenderNet dengan RMSProp Optimizer. Namun, kita dapat mengunjungi ke tahap berikut adalah evaluasi untuk memastikan hasil kinerja model baik menggunakan komputasi metrik.

## Evaluation
1. Content Based Filtering
Untuk mengukur kinerja model cosine similarity, menggunakan komputasi metrik evaluasi yaitu, Precision@K, Recall@K, F1-Score@K
Precision@K didefinisikan sebagai metode yang mengukur top-K rekomendasi film yang relevan saat ini.
Recall@K didefinisikan sebagai metode yang menilai seberapa baiknya top-K rekomendasi yang bisa menyesuaikan semua film yang relevan dari data film asli.
F1-Score@K didefinisikan sebagai metode yang mengukur rata-rata harmonis dari nilai antara Recall@K dan Precision@K untuk memastikan keseimbangan metrik

Pada dalam penulisan kode program, tidak ada library tersedia untuk sistem rekomendasi seperti sk learn. Namun, kita menulis kode program manual sesuai dengan rumus seperti link terlampir di sini:
https://insidelearningmachines.com/precisionk_and_recallk/#:~:text=Precision%40k%20and%20Recall%40k%20are%20metrics%20used%20to%20evaluate,end%20user%20by%20the%20model
https://krishnapullak.medium.com/understanding-precision-recall-and-f-score-at-k-in-recommender-systems-7146a0dce68e

- Rumus Precision@K: 
P = banyaknya rekomendasi film yang relevan saat ini / banyaknya rekomendasi film saat ini
- Rumus Recall@K: 
R = banyaknya rekomendasi film yang relevan saat ini / banyaknya semua film yang relevan
- Rumus F1-Score@K: 
F = 2 * ((Precision@K * Recall@K) / (Precision@K + Recall@K))

Penulisan kode program seperti ini:
![Metrik-Evaluasi-](images/image-20.png)

Hasil Evaluasi menggunakan komputasi metrik:
- Precision@K: 1.0000
- Recall@K: 0.1493
- F1-Score@K: 0.2597
Berdasarkan hasil evaluasi di atas, precision dinyatakan bahwa nilainya bagus karena dapat mencapai 100% dengan alasan semua rekomendasi film yang sangat relevan tanpa meleset. Sementara itu, recall dan F1-Score tidak dianggap underfitting karena recall mengambil banyaknya K (10) pada sistem rekomendasi yang digunakan saat ini, banyaknya K terhitung sedikit jumlah data untuk recall maupun F1-Score. Bila jumlah K pada sistem rekomendasi ditambahkan lebih banyak akan meningkatkan recall dan F1-Score semaksimal mungkin.

2. Collaborative Filtering
Setelah melatih model khusus bagian collaborative filtering, mengambil model terbaik untuk diujikan menggunakan data testing dan dievaluasi menggunakan metode evaluate(). Membuat fungsi eval_test dan evaluasi() lalu kemudian mengembalikan nilai berupa array berisi dua elemen antara hasil akhir loss dan RMSE ketika sudah selesai diujikan. Secara teknis, metrik evaluasi bekerja dengan cara mengukur model yang memprediksi teks dari data test yang mirip dengan teks dari data train yang sudah pernah dipelajari sebelumnya. Dengan kata lain, konteks model sistem rekomendasi berarti menggunakan RMSE karena modelnya merupakan salah satu bagian dari regression yang memprediksi numerik target yang bersifat kontinu termasuk rating. Root Mean Squared Error (RMSE) merupakan perhitungan akar kuadrat terhadap jumlah selisih kuadrat rata-rata nilai sebenarnya dengan nilai prediksi. 
![Evaluasi-Model-usingTest](images/image-12.png)
Dari sini, kita ketahui bahwa RMSE dengan RMSProp Optimizer mencapai 0.2072 dan loss mencapai 0.6003 berarti nilainya sudah cukup bagus dengan alasan relatif rendah jadi bisa diintegrasikan ke tahap berikutnya.


