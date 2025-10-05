[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/sPpv8lmn)


# Tugas Hands On 2 - Supervised Learning 

### - Kaggle Competition : [Hands-On 2 Pembelajaran Mesin 2025](https://www.kaggle.com/competitions/hands-on-2-pembelajaran-mesin-2025)

### - Github Jupyter Notebook : [Hands-On 2 supervised-learning-alvinzanuaputra](https://github.com/pm-b-2025/hands-on-2-supervised-learning-alvinzanuaputra)



|       Nama         |     NRP     |        Kelas         |
|--------------------|-------------|----------------------|
|  Alvin Zanua Putra | 5025231064  | Machine Learning (B) |

#
# Deskripsi 
# 1. 🛍️ Memprediksi Pembelian dengan Data Sesi Google Analytics
📄 Gambaran Umum
Kumpulan data ini mensimulasikan perilaku pengguna di situs web e-commerce menggunakan data tingkat sesi Google Analytics . Setiap baris mewakili sesi yang unik, dengan berbagai atribut terkait perilaku, sumber lalu lintas, dan perangkat. Tujuannya adalah untuk memprediksi apakah pengguna akan melakukan pembelian pada kunjungan berikutnya , berdasarkan informasi dari sesi mereka saat ini.

Jenis masalah ini umum terjadi dalam pemasaran digital dunia nyata, analisis produk, dan tugas pengoptimalan konversi.

# 2. 🎯 Tujuan
Tugas Anda adalah membangun model yang memprediksi hasil biner yaitu dapat membantu bisnis memahami maksud pengunjung, mempersonalisasi pengalaman pengguna, dan menargetkan ulang lalu lintas berkualitas tinggi.

# 3. 🧾 Kolom Target
will_buy_on_return_visitLabel klasifikasi biner:
1: Pengguna kembali lagi kemudian dan melakukan pembelian.
0: Pengguna tidak kembali atau tidak mengonversi.



# 4.🧾 Fitur
|     Nama Fitur     |  Keterangan  |
|--------------------|--------------|
|unique_session_id	|Pengidentifikasi unik untuk setiap sesi (berdasarkan fullVisitorId dan visitId).
|bounces	| Menunjukkan jika sesi berakhir dengan hanya satu tampilan halaman.
| time_on_site	| Total waktu yang dihabiskan di situs selama sesi (dalam detik).
| pageviews	| Jumlah halaman yang dilihat selama sesi.
| hits |	Jumlah total interaksi pengguna selama sesi.
| session_quality_dim	| Skor kualitas kepemilikan (1–100) memperkirakan niat pembelian.
| latest_ecommerce_progress	| Tahap terjauh yang dicapai dalam corong e-dagang.
| avg_time_per_page	| Rata-rata waktu per halaman (dihitung sebagai time_on_site / pageviews).
| source	| Sumber lalu lintas (misalnya, Google, bing, langsung).
| medium	| Media lalu lintas (misalnya, organik, cpc, rujukan).
| channelGrouping	| Kategori saluran tingkat tinggi (misalnya, Rujukan, Penelusuran Organik, Langsung).
| deviceCategory |	Kategori perangkat yang digunakan (desktop, tablet, seluler).
| operatingSystem	| Kategori sistem operasi perangkat yang digunakan.
| browser	| Kategori peramban perangkat yang digunakan.
| country	| Negara tempat pengguna mengakses situs.
| city	| Kota tempat pengguna mengakses situs.

## 📂 5. Berkas
|   Mengajukan	     |  Keterangan  |
|--------------------|--------------|
| train.csv	| Data pelatihan tersedia bagi peserta. |
| test.csv	| Data papan peringkat pribadi yang tersembunyi.|
| sample_submission.csv	| Pengiriman sampel.|

## 🧪6. Metrik Evaluasi
Skor Accuracy Evaluation Metric :

Skor metrik akurasi dapat menunjukkan proporsi prediksi yang benar jika membandingkanya dengan jumlah total prediksi, skor yang lebih tinggi ditunjukkan  dengan :

A. Rentang nilai : 0,0 - 1,0

B. Skor terbaik yang mungkin : 1,0

C. Nilai grafik : Nilai terakhir dalam jangka waktu

D. Nilai Binner Rasio :
    
- Bernilai 0 : tidak ada prediksi yang benar
- Lebih dari 0 : peningkatan akurasi dengan prediksi yang lebih tepat

⚙️ Pengaturan Akurasi :

Ambang batas defaultnya ialah 80 % dengan rumus : 

Akurasi = TP + TN / TP + TN + FP + FN

Keterangan :
- TP = true positif   - FP = False Positif 
- TN = true negatif   - FN = False Negatif


Keluaran :
Untuk setiap ID dalam set pengujian, Anda harus memprediksi probabilitas untuk variabel TARGET. File harus berisi header dan memiliki format berikut:

| ID | TARGET |
|----|--------|
| 2  |    0   |
| 5  |    0   |
| 6  |    0   |