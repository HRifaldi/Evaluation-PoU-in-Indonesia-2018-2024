# Insight Visualisasi PoU Indonesia (2018-2024)

Dokumen ini merangkum insight utama dari seluruh visualisasi pada notebook `P0M1_Hernanda_Rifaldi.ipynb`.

## 1. Heatmap Perubahan Persentase PoU Per Provinsi
![Heatmap PoU](visualization/heatmap_pou_by_province_2018_2024.png)

Insight:
- Kesenjangan barat-timur terlihat jelas. Provinsi di wilayah timur cenderung memiliki nilai PoU lebih tinggi.
- Papua, Maluku, dan Maluku Utara konsisten berada pada level PoU tertinggi di banyak tahun.
- Provinsi seperti DKI Jakarta, Banten, dan Bali relatif stabil pada level rendah.

## 2. Tren Rata-Rata PoU Nasional
![National Trend](visualization/national_average_pou_trend.png)

Insight:
- Rata-rata nasional terendah terjadi pada 2019 (10,31%).
- Rata-rata nasional tertinggi terjadi pada 2022 (13,68%), lalu turun pada 2023 dan naik lagi pada 2024 (12,64%).
- Secara umum, kondisi 2024 masih lebih tinggi dibanding baseline 2018 (10,70%).

## 3. Hubungan Jumlah Penduduk vs PoU
![Population vs PoU](visualization/population_vs_pou_scatter.png)

Insight:
- Korelasi Spearman menunjukkan hubungan negatif moderat antara populasi dan PoU (`rho = -0,456`).
- Artinya, wilayah dengan populasi besar cenderung memiliki PoU lebih rendah dibanding wilayah berpopulasi kecil.
- Hubungan ini signifikan secara statistik (`p-value < 0,001`).

## 4. Sebaran dan Variasi PoU per Tahun (Boxplot)
![Boxplot PoU](visualization/pou_distribution_boxplot_by_year.png)

Insight:
- Sebaran PoU antar provinsi cukup lebar di hampir semua tahun, menandakan ketimpangan antarwilayah.
- Tahun 2022 terlihat sebagai periode tekanan tinggi karena median/posisi distribusi bergeser ke nilai lebih tinggi.
- Outlier tinggi tetap muncul konsisten, menunjukkan adanya provinsi dengan kerawanan pangan kronis.

## 5. Top 3 Provinsi dengan PoU Tertinggi per Tahun
![Top 3 Highest](visualization/top3_highest_pou_by_year.png)

Insight:
- Papua, Maluku, dan Maluku Utara berulang kali masuk kelompok PoU tertinggi pada 2018-2023.
- Pada 2024, komposisi berubah dengan munculnya Papua Tengah dan Papua Selatan di kelompok tertinggi.
- Pola ini menegaskan prioritas intervensi masih perlu difokuskan ke wilayah timur Indonesia.

## 6. Top 3 Provinsi dengan PoU Terendah per Tahun
![Top 3 Lowest](visualization/top3_lowest_pou_by_year.png)

Insight:
- Provinsi dengan PoU terendah didominasi DKI Jakarta, Banten, Bali, dan Nusa Tenggara Barat.
- Nilai pada kelompok ini relatif rendah dan stabil dari tahun ke tahun.
- Ini menunjukkan ada kelompok provinsi dengan ketahanan pangan yang jauh lebih baik dibanding rata-rata nasional.

## 7. Perubahan PoU 2018 ke 2024
![PoU Change](visualization/pou_change_2018_to_2024.png)

Insight:
- Perbaikan terbesar (penurunan PoU) terjadi di Papua (-12,29 poin), diikuti Kalimantan Barat (-5,10) dan Sulawesi Barat (-3,66).
- Kenaikan terbesar (memburuk) terjadi di Kepulauan Riau (+5,16), Gorontalo (+4,47), dan Kalimantan Utara (+3,58).
- Beberapa provinsi baru hasil pemekaran Papua di 2024 tidak memiliki baseline 2018, sehingga perubahan langsung 2018-2024 tidak bisa dibandingkan satu banding satu.

## Ringkasan Umum
- Tantangan PoU di Indonesia masih sangat dipengaruhi ketimpangan antarwilayah.
- Tahun 2022 menjadi titik tekanan tertinggi secara nasional.
- Prioritas kebijakan sebaiknya memadukan pendekatan nasional dengan intervensi spesifik di provinsi berisiko tinggi.
