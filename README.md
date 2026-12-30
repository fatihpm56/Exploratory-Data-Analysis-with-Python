# Exploratory Data Analysis with Python

Eksplorasi data transaksi toko ritel online (4.870 baris, 31 nilai negara, 1 Desember 2010 sampai 9 Desember 2011) menggunakan pandas, Matplotlib, dan Seaborn.

**Penulis:** Fatih Putra Maulana

## Isi project

| File | Keterangan |
|---|---|
| [exploratory_data_analysis.ipynb](exploratory_data_analysis.ipynb) | Notebook analisis beserta insight |
| [ecommerce.csv](ecommerce.csv) | Dataset |
| [requirements.txt](requirements.txt) | Library yang dibutuhkan |

## Pertanyaan bisnis dan temuan

### 1. Produk mana yang paling laris?
`WHITE HANGING HEART T-LIGHT HOLDER`, sebanyak 1.291 unit.

### 2. Negara mana yang memberikan pendapatan terbanyak?
United Kingdom, sebesar 93.011,36 atau sekitar 83% dari total pendapatan.

![Top 5 negara berdasarkan revenue](images/top5-revenue-country.png)

### 3. Bulan apa pembelian paling banyak?
November, sebanyak 9.235 unit. Angka Desember (8.616) menggabungkan Desember 2010 dan sebagian Desember 2011.

![Unit terjual per bulan](images/quantity-per-month.png)

### 4. Bagaimana tren penjualan bulanan?
Penjualan berfluktuasi dan memuncak pada November 2011. Desember 2011 hanya berisi data sampai tanggal 9.

![Tren penjualan bulanan](images/monthly-revenue-trend.png)

### 5. Negara mana dengan rata-rata transaksi tertinggi?
Netherlands, sekitar 190,65 per invoice. Jumlah invoice di luar United Kingdom relatif sedikit (Netherlands 19, Japan 4), sehingga rata-ratanya perlu dibaca hati-hati.

![Rata-rata nilai transaksi](images/avg-transaction-country.png)

## Korelasi

Revenue berkorelasi kuat dengan Quantity (0,79) dan sangat lemah dengan UnitPrice (0,09).

![Heatmap korelasi](images/correlation-heatmap.png)

## Cara menjalankan

```bash
pip install -r requirements.txt
jupyter notebook exploratory_data_analysis.ipynb
```

## Sumber data

Dataset ini tampaknya sampel dari [Online Retail, UCI Machine Learning Repository](https://doi.org/10.24432/C5BW33) (Daqing Chen), lisensi CC BY 4.0.
