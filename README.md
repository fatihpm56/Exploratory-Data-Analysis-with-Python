# Exploratory Data Analysis with Python

Analisis data transaksi toko ritel online menggunakan pandas, Matplotlib, dan Seaborn.

**Penulis:** Fatih Putra Maulana

## Latar belakang bisnis

Data berasal dari peritel online berbasis di Inggris yang terutama menjual barang hadiah, dengan banyak pelanggan grosir. Sampel yang dianalisis berisi 4.870 baris dan 3.804 invoice, periode 1 Desember 2010 sampai 9 Desember 2011, dengan total 63.046 unit dan pendapatan sekitar £111.780.

## Problem bisnis

Perusahaan perlu memahami dari produk, negara, dan periode mana penjualannya berasal, agar stok dan promosi dapat diarahkan dengan tepat. Dua risiko yang perlu diuji adalah ketergantungan pada satu pasar dan lonjakan permintaan di waktu tertentu.

## Pertanyaan bisnis

1. Produk mana yang paling laris?
2. Negara mana yang memberikan pendapatan terbanyak?
3. Di bulan apa pembelian paling banyak?
4. Bagaimana tren penjualan tiap bulan?
5. Negara mana dengan rata-rata nilai transaksi tertinggi?

## Analisis dan insight

### Alur analisis

1. Memeriksa struktur data, tipe kolom, dan duplikasi (tidak ada baris duplikat).
2. Mengubah `InvoiceDate` menjadi datetime, lalu membuat kolom bulan dan tahun.
3. Membuat kolom `Revenue = Quantity × UnitPrice`.
4. Agregasi per produk, negara, bulan, dan invoice.
5. Visualisasi dan korelasi antara Quantity, UnitPrice, dan Revenue.

### 1. Produk terlaris

`WHITE HANGING HEART T-LIGHT HOLDER` terjual paling banyak (1.291 unit, pendapatan £3.980).

**Insight:** peringkat berdasarkan unit sangat dipengaruhi pesanan besar. Dari 1.291 unit produk teratas, 992 berasal dari satu baris transaksi. `JUMBO BAG RED RETROSPOT` (783 unit) muncul di 24 invoice, sehingga permintaannya lebih merata.

### 2. Pendapatan per negara

United Kingdom menghasilkan £93.011 atau sekitar 83% pendapatan. Posisi berikutnya Netherlands (£3.622), Germany (£3.364), EIRE (£3.157), dan France (£2.321).

![Top 5 negara berdasarkan revenue](images/top5-revenue-country.png)

**Insight:** bisnis sangat bergantung pada pasar domestik.

### 3. Bulan dengan pembelian terbanyak

November mencatat unit terbanyak (9.235), diikuti Desember (8.616). Angka Desember menggabungkan Desember 2010 dan sebagian Desember 2011.

![Unit terjual per bulan](images/quantity-per-month.png)

**Insight:** permintaan menguat menjelang akhir tahun.

### 4. Tren penjualan bulanan

Pendapatan Januari sampai Juli 2011 rata-rata sekitar £6.800 per bulan, naik mulai Agustus, dan memuncak pada November 2011 (£17.949, naik 76% dari Oktober). Desember 2011 hanya berisi data sampai tanggal 9.

![Tren penjualan bulanan](images/monthly-revenue-trend.png)

**Insight:** September sampai November menyumbang sekitar 40% pendapatan Januari sampai November 2011.

### 5. Rata-rata nilai transaksi

| Negara | Jumlah invoice | Rata-rata | Median |
|---|---:|---:|---:|
| Netherlands | 19 | £190,65 | £180,00 |
| Australia | 10 | £93,70 | £22,35 |
| Sweden | 12 | £82,40 | £20,10 |
| United Kingdom | 3.388 | £27,45 | £14,70 |

![Rata-rata nilai transaksi](images/avg-transaction-country.png)

**Insight:** Netherlands konsisten tinggi karena mediannya juga besar. Rata-rata Australia dan Sweden terangkat oleh sedikit transaksi besar.

### Korelasi

Revenue berkorelasi kuat dengan Quantity (0,79) dan sangat lemah dengan UnitPrice (0,09). Revenue dihitung dari kedua kolom tersebut, sehingga angka ini menggambarkan sumber variasinya, bukan sebab akibat.

![Heatmap korelasi](images/correlation-heatmap.png)

## Rekomendasi action

| Prioritas | Action | Dasar | Ukuran keberhasilan |
|---|---|---|---|
| 1 | Selesaikan rencana stok, pemasok, dan pengiriman paling lambat Agustus | Penjualan naik sejak Agustus dan memuncak pada November | Tidak ada stok kosong pada produk utama selama September sampai November |
| 2 | Pisahkan pelanggan grosir dan eceran, lalu buat penawaran volume untuk grosir | Satu pesanan besar dapat mengubah peringkat produk | Jumlah pembelian ulang pelanggan grosir |
| 3 | Jaga ketersediaan produk yang sering dibeli, bukan hanya yang unitnya terbanyak | `JUMBO BAG RED RETROSPOT` dibeli lintas banyak invoice | Tingkat ketersediaan produk tersebut |
| 4 | Uji ekspansi bertahap di Netherlands, Germany, EIRE, dan France | 83% pendapatan berasal dari United Kingdom | Porsi pendapatan di luar United Kingdom |
| 5 | Uji bundling atau batas minimum gratis ongkir di United Kingdom | Median transaksi hanya £14,70 | Median nilai transaksi |

## Keterbatasan

- Data hanya sampel, mencakup sekitar satu tahun, sehingga pola musiman belum bisa dibandingkan antar tahun.
- Tidak ada data biaya, sehingga profit tidak dapat dihitung.
- Sebagian besar negara memiliki invoice sedikit.

## Isi project

| File | Keterangan |
|---|---|
| [exploratory_data_analysis.ipynb](exploratory_data_analysis.ipynb) | Notebook analisis |
| [ecommerce.csv](ecommerce.csv) | Dataset |
| [requirements.txt](requirements.txt) | Library yang dibutuhkan |

## Cara menjalankan

```bash
pip install -r requirements.txt
jupyter notebook exploratory_data_analysis.ipynb
```

## Sumber data

Dataset ini tampaknya sampel dari [Online Retail, UCI Machine Learning Repository](https://doi.org/10.24432/C5BW33) (Daqing Chen), lisensi CC BY 4.0. Gambaran perusahaan dan satuan sterling mengacu pada keterangan dataset tersebut. Problem bisnis dirumuskan untuk keperluan analisis ini.
