# Indonesia Provincial PDRB Shift-Share Analysis

Saya menyusun notebook ini untuk mengolah PDRB atas dasar harga konstan (ADHK) 2010 menurut provinsi pada 2019–2024 dan membandingkan pertumbuhannya dengan PDB nasional menurut lapangan usaha. Data yang dipakai berasal dari tabel statistik Badan Pusat Statistik untuk PDRB provinsi [1] dan PDB menurut lapangan usaha [2]. Notebook mengubah kedua tabel dari format lebar ke format panjang, menghitung pertumbuhan tahunan, membentuk kolom yang diberi nama National Share (NS), Industry Mix (IM), dan Regional Shift (RS), mengekspor hasil ke CSV/Excel, lalu membuat visualisasi untuk 2020. Project ini bukan machine learning: tidak ada target prediksi, model, train-test split, tuning, atau metric prediktif.

## Data yang dipakai

Tabel PDRB provinsi dibaca untuk 2019–2024, kemudian setiap tahun dikonversi ke numerik dengan `errors='coerce'`. Artinya, nilai yang gagal diparse akan menjadi missing value; notebook belum menghitung berapa banyak nilai yang berubah menjadi `NaN` setelah konversi. Tabel PDB nasional juga diperlakukan dengan cara yang sama. Output notebook memperlihatkan bahwa tabel PDB nasional memuat tingkat agregasi bertingkat, misalnya sektor `A. Pertanian, Kehutanan, dan Perikanan`, kelompok `1. Pertanian, Peternakan, Perburuan dan Jasa Pertanian`, lalu subsektor seperti `a. Tanaman Pangan`. Struktur bertingkat ini penting karena parent category dan child category tidak boleh dijumlahkan bersamaan untuk membentuk total nasional.

Satuan pada tabel BPS yang dirujuk adalah miliar rupiah pada harga konstan 2010 [1], [2]. Saya tidak menyertakan file CSV sumber di repository ini. Notebook masih mengharapkan file lokal pada path `/content/...`, sehingga pembaca harus mengunduh tabel sumber dan menyediakan nama file yang sesuai sebelum menjalankan notebook. Karena file sumber, versi lengkap dependency, dan environment Colab asli tidak tersedia di repository, eksekusi ulang yang identik belum dapat disebut reproducible.

## Alur yang benar-benar dijalankan notebook

| Tahap | Implementasi saat ini | Penilaian |
|---|---|---|
| PDRB provinsi | Membaca tabel 2019–2024, mengubah ke numerik, lalu `melt` ke format panel | Struktur transformasi dapat diikuti, tetapi tidak ada audit missing value setelah coercion |
| PDB nasional menurut lapangan usaha | Membaca tabel sektoral dan mengubahnya ke format panjang | Data memuat parent category dan child category sekaligus |
| Pertumbuhan provinsi | Menghitung perubahan tahunan dari PDRB total per provinsi | Secara matematis dapat merepresentasikan pertumbuhan PDRB total jika observasi antar-tahun memang comparable |
| Pertumbuhan nasional | Menjumlahkan seluruh baris tabel lapangan usaha per tahun lalu menghitung `pct_change` | Tidak valid sebagai total PDB jika baris agregat dan subsektor dijumlahkan bersama |
| Pertumbuhan sektoral versi awal | Menggunakan lag per `Sektor` untuk menghitung perubahan antar-tahun | Arah pengelompokan waktunya benar, tetapi hasil kemudian dirata-ratakan tanpa bobot untuk IM |
| Pertumbuhan sektoral versi akhir | Menjalankan `pct_change()` setelah `groupby('Tahun')` | Salah: perubahan dihitung antarbaris sektor pada tahun yang sama, bukan sektor yang sama antar-tahun |
| NS, IM, RS | Mengalikan PDRB total provinsi dengan beberapa selisih growth rate | Tidak memenuhi formulasi shift-share sektoral klasik |
| Visualisasi | Bar chart RS dan scatter plot IM–RS untuk 2020 | Hanya menggambarkan kolom hasil implementasi saat ini; tidak aman ditafsirkan sebagai shift-share yang valid |

## Formulasi shift-share dan perbedaan dengan implementasi saat ini

Shift-share klasik yang diperkenalkan Dunn memecah perubahan variabel regional per sektor menjadi national effect, industry-mix effect, dan regional/competitive effect [3]. Untuk sektor $j$ di region $r$, dengan nilai awal $E_{rj,t-1}$, pertumbuhan nasional total $g_n$, pertumbuhan sektor $j$ pada tingkat nasional $g_{nj}$, dan pertumbuhan sektor $j$ pada region $r$ sebesar $g_{rj}$, bentuk dasarnya adalah:

```math
NS_{rj} = E_{rj,t-1} g_n
```

```math
IM_{rj} = E_{rj,t-1} (g_{nj} - g_n)
```

```math
RS_{rj} = E_{rj,t-1} (g_{rj} - g_{nj})
```

Ketiga komponen dijumlahkan lintas sektor untuk memperoleh dekomposisi perubahan regional. Formulasi tersebut membutuhkan nilai regional **per sektor** pada tahun dasar dan tahun pembanding, bukan hanya PDRB total setiap provinsi. Dataset provinsi yang dipakai notebook saat ini hanya menyediakan total PDRB provinsi, sedangkan dataset sektoral yang dipakai berada pada tingkat nasional. Karena tidak ada matriks PDRB provinsi × sektor, industry mix dan competitive/regional effect klasik tidak dapat diidentifikasi dari dua tabel tersebut saja [3].

Notebook saat ini mendefinisikan $E$ sebagai PDRB total provinsi tahun sebelumnya, $g_r$ sebagai pertumbuhan total provinsi, dan $g_n$ sebagai pertumbuhan nasional yang dihitung notebook. NS dan RS kemudian dihitung sebagai:

```math
NS = E g_n
```

```math
RS = E(g_r - g_n)
```

Dua komponen ini sudah menghabiskan seluruh perubahan PDRB total provinsi:

```math
NS + RS
= E g_n + E(g_r - g_n)
= E g_r
= E_t - E_{t-1}
```

Artinya, ketika IM ditambahkan, identitas dekomposisinya berubah menjadi:

```math
NS + IM + RS
= (E_t - E_{t-1}) + IM
```

Persamaan tersebut hanya sama dengan perubahan aktual apabila $IM=0$. Jadi RS dalam notebook bukan regional/competitive effect setelah mengontrol industry mix; secara aljabar ia sudah menyerap seluruh selisih pertumbuhan provinsi terhadap pertumbuhan nasional. Saya tidak menggunakan angka RS tersebut untuk menyimpulkan keunggulan kompetitif provinsi.

## Masalah pada perhitungan PDB nasional dan IM

Notebook membentuk `Total_PDB_Nasional` dengan menjumlahkan seluruh `PDB_ADHK_Sektor` untuk setiap tahun. Output notebook sendiri memperlihatkan parent sector dan subsektor terdapat pada tabel yang sama. Menambahkan `A. Pertanian, Kehutanan, dan Perikanan`, kemudian menambahkan lagi `1. Pertanian...`, `a. Tanaman Pangan`, dan child categories lain berarti nilai yang sama masuk ke total lebih dari sekali. Akibatnya, `Growth_Nasional` yang berasal dari agregat tersebut bukan growth rate dari satu total PDB yang dibentuk oleh kategori yang mutually exclusive.

IM versi 2020 terlebih dahulu mengambil rata-rata aritmetika `Growth_Sektor` nasional, lalu mengalikannya dengan PDRB total provinsi. Itu tidak sama dengan industry mix klasik, karena industry mix membutuhkan bobot struktur sektor lokal pada tahun dasar. Pada blok akhir 2020–2024 masalahnya lebih berat: `pct_change()` dihitung setelah mengelompokkan data berdasarkan `Tahun`, sehingga perubahan berlangsung antarbaris sektor dalam tahun yang sama. Nilai `Avg_Growth_Sektor` dari langkah tersebut bukan laju pertumbuhan sektoral antar-tahun. Besarnya IM pada output akhir, misalnya ratusan ribu sampai jutaan ketika NS berada pada orde ribuan untuk observasi 2020 yang tercetak, karena itu tidak saya tafsirkan sebagai efek struktur industri.

## Output yang tercatat

Notebook berhasil menjalankan ekspor beberapa file antara lain `pdrb_adhk_panel.csv`, `pdb_nasional_adhk_sektor_panel.csv`, `pertumbuhan_pdb_sektoral_dan_nasional.csv`, `pertumbuhan_pdrb_provinsi.csv`, `hasil_shift_share_NS_RS.csv`, `hasil_shift_share_NS_IM_RS_2020.xlsx`, `shift_share_full_2020_2024.csv`, dan `hasil_shift_share_NS_IM_RS_2020_2024.xlsx`. Output akhir yang tercetak memuat NS, IM, dan RS untuk provinsi pada 2020, tetapi angka tersebut merupakan hasil implementasi yang dijelaskan di atas, bukan hasil shift-share yang telah tervalidasi. Notebook juga menampilkan `NaN` untuk RS beberapa provinsi pada 2020 ketika basis tahun sebelumnya tidak tersedia secara usable. Karena kondisi ini, membuang semua `NaN` saat ekspor akhir dapat menghilangkan kasus tanpa menjelaskan penyebab ketidaktersediaannya.

Dua visualisasi dibuat untuk 2020: ranking sepuluh nilai RS terbesar dan scatter plot IM terhadap RS. Saya mempertahankan visual tersebut di notebook sebagai bagian dari riwayat analisis, tetapi tidak menggunakannya untuk menyimpulkan bahwa suatu provinsi kompetitif atau memiliki industry mix tertentu. Interpretasi seperti itu membutuhkan komponen shift-share yang dihitung dari struktur data dan formula yang sesuai.

## Perbaikan yang diperlukan sebelum hasil digunakan

Langkah pertama adalah mengganti agregasi nasional dengan total PDB yang valid atau hanya menjumlahkan kategori lapangan usaha yang mutually exclusive. Setelah itu saya membutuhkan PDRB menurut lapangan usaha untuk setiap provinsi dan setiap tahun yang dianalisis, sehingga tersedia $E_{rj,t-1}$ dan $E_{rj,t}$. Pertumbuhan sektoral harus dihitung sepanjang dimensi waktu untuk sektor yang sama, bukan di dalam kelompok tahun, lalu NS, IM, dan RS dihitung per region-sektor menggunakan formulasi yang konsisten [3]. Sebelum interpretasi, hasil juga perlu lulus pemeriksaan identitas:

```math
E_{r,t} - E_{r,t-1}
= \sum_j NS_{rj}
+ \sum_j IM_{rj}
+ \sum_j RS_{rj}
```

Perbedaan sisi kiri dan kanan seharusnya hanya berasal dari presisi numerik. Provinsi yang tidak memiliki basis tahun sebelumnya yang comparable harus ditangani secara eksplisit, bukan hanya hilang melalui `dropna()`. Setelah dekomposisi lolos pemeriksaan tersebut, bar chart dan scatter plot dapat dibuat ulang dari komponen yang sudah tervalidasi.

## Environment

Notebook ditulis untuk Python di Google Colab dan memakai `pandas`, `matplotlib`, `seaborn`, serta `openpyxl`. Output instalasi yang tersimpan hanya memverifikasi `openpyxl 3.1.5`; versi package lain tidak dicatat, sehingga saya tidak melakukan version pinning yang tidak dapat dibuktikan. Notebook juga menyimpan warning bahwa default `fill_method='ffill'` pada `GroupBy.pct_change()` telah didepresiasi. Dokumentasi pandas saat ini menetapkan `fill_method=None` untuk API tersebut [4], sehingga missing value sebaiknya diperlakukan secara eksplisit sebelum menghitung perubahan persentase.

## Struktur repository

```text
indonesia-pdrb-shift-share-analysis/
├── indonesia_pdrb_shift_share_analysis.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

File data lokal dan output tabular tidak disimpan dalam repository ini. Keduanya dapat berukuran lebih besar, dapat dibuat ulang, dan dalam kasus output saat ini masih membawa masalah metodologis yang belum diperbaiki. Notebook tetap dipertahankan dengan output run yang ada agar keputusan dan hasil implementasi awal tidak ditulis ulang seolah-olah perhitungan yang benar sudah dilakukan sejak awal.

## References

[1] Badan Pusat Statistik, “Produk Domestik Regional Bruto Atas Dasar Harga Konstan 2010 Menurut Provinsi (miliar rupiah), 2019,” *Tabel Statistik*. [Online]. Available: https://www.bps.go.id/id/statistics-table/3/YjJ0WGNERmxhMUV5UkdoeFIwSXJjRUo0ZERGalVUMDkjMw%3D%3D/produk-domestik-regional-bruto-atas-dasar-harga-konstan-2010---menurut-provinsi--miliar-rupiah---2019.html?year=2019. [Accessed: Sep. 8, 2026].

[2] Badan Pusat Statistik, “Produk Domestik Bruto Atas Dasar Harga Konstan 2010 Menurut Lapangan Usaha (miliar rupiah), 2019,” *Tabel Statistik*. [Online]. Available: https://www.bps.go.id/id/statistics-table/3/VWtsTFNuRlpabk16TWxKaVNXcE1PRXhKT0RJclFUMDkjMw%3D%3D/produk-domestik-bruto-atas-dasar-harga-konstan-2010-menurut-lapangan-usaha--miliar-rupiah---2019.html?year=2019. [Accessed: Sep. 8, 2026].

[3] E. S. Dunn, Jr., “A statistical and analytical technique for regional analysis,” *Papers in Regional Science*, vol. 6, no. 1, pp. 97–112, Jan. 1960, doi: 10.1111/j.1435-5597.1960.tb01705.x. [Online]. Available: https://doi.org/10.1111/j.1435-5597.1960.tb01705.x.

[4] pandas development team, “pandas.api.typing.DataFrameGroupBy.pct_change,” *pandas 3.0.3 documentation*. [Online]. Available: https://pandas.pydata.org/docs/reference/api/pandas.api.typing.DataFrameGroupBy.pct_change.html. [Accessed: Sep. 8, 2026].

## Merged experiments

Related experiments from earlier repositories were consolidated here. Each is preserved with its full commit history on its own branch:

- [`merged/shift-share-indonesia`](https://github.com/BINTANNG99/indonesia-pdrb-shift-share-analysis/tree/merged/shift-share-indonesia), formerly `BINTANNG99/shift-share-indonesia`
