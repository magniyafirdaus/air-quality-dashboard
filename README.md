# Proyek Analisis Data: Kualitas Udara Beijing (2013-2017)

Analisis kualitas udara dari **12 stasiun pemantau di Beijing** sepanjang **1 Maret 2013 sampai 28 Februari 2017** (420.768 pengamatan per jam), lengkap dengan dashboard interaktif berbasis Streamlit.

- **Nama:** Muhammad Agniya Firdaus
- **Email:** magniyafirdaus@gmail.com
- **ID Dicoding:** magniyafirdaus

---

## Pertanyaan Bisnis

1. Berapa besar perubahan rata-rata konsentrasi PM2.5 di 12 stasiun pemantau Beijing dari periode Maret 2013-Februari 2014 hingga periode Maret 2016-Februari 2017, dan apakah tren penurunannya konsisten di sepanjang empat periode tersebut?
2. Stasiun pemantau mana yang mencatat rata-rata PM2.5 tertinggi dan terendah sepanjang Maret 2013-Februari 2017, berapa selisih persentasenya, dan berapa persen jam pengamatan di stasiun terburuk yang melampaui baku mutu harian 75 mikrogram per meter kubik?
3. Faktor meteorologi mana (kecepatan angin, curah hujan, suhu, atau musim) yang memberikan perbedaan rata-rata PM2.5 terbesar sepanjang Maret 2013-Februari 2017, dan berapa besar penurunan PM2.5 saat kecepatan angin berada pada kategori tertinggi?

## Ringkasan Temuan

| Temuan | Angka |
| --- | --- |
| Perubahan rata-rata PM2.5 selama 4 tahun | **turun 10,2%** (87,03 menjadi 78,14 ug/m3) |
| Namun pada periode terakhir | **naik kembali 7,2%** setelah menyentuh titik terendah 72,88 |
| Stasiun paling tercemar | **Dongsi** (86,14 ug/m3), 28,9% lebih tinggi dari Dingling (66,85) |
| Jam yang melampaui baku mutu nasional | **39,1%** dari seluruh pengamatan |
| Faktor cuaca paling berpengaruh | **Kecepatan angin**, selisih **71,5%** antara kondisi tenang dan berangin |
| Gradien kota-pinggiran | korelasi **-0,92**; PM2.5 turun 0,35 ug/m3 setiap 1 km menjauhi pusat kota |

## Struktur Berkas

```
submission
├── dashboard
│   ├── dashboard.py          # aplikasi Streamlit
│   ├── main_data.csv         # agregat harian per stasiun (17.532 baris)
│   └── hourly_profile.csv    # profil rata-rata per jam per musim (1.152 baris)
├── data
│   └── PRSA_Data_*.csv       # 12 berkas dataset mentah, satu per stasiun
├── notebook.ipynb            # proses analisis lengkap (sudah dijalankan)
├── README.md
├── requirements.txt
└── url.txt
```

Kedua berkas di dalam `dashboard/` dihasilkan otomatis oleh sel terakhir pada bagian *Analisis Lanjutan* di `notebook.ipynb`.

---

## Cara Menjalankan

### Setup Environment - Anaconda

```bash
conda create --name air-quality python=3.12
conda activate air-quality
pip install -r requirements.txt
```

### Setup Environment - Shell/Terminal

```bash
cd submission
python -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate           # Windows
pip install -r requirements.txt
```

### Run streamlit app

```bash
streamlit run dashboard/dashboard.py
```

Dashboard akan terbuka otomatis di peramban pada alamat `http://localhost:8501`. Jalankan perintah tersebut **dari folder `submission`**, bukan dari dalam folder `dashboard`.

### Menjalankan notebook analisis

```bash
pip install jupyter
jupyter notebook notebook.ipynb
```

Notebook di dalam berkas ini sudah berisi seluruh keluaran hasil eksekusi, sehingga dapat langsung dibaca tanpa perlu dijalankan ulang. Notebook juga dapat dibuka melalui Google Colab; pencarian direktori data sudah dibuat otomatis sehingga tidak perlu mengubah kode.

---

## Isi Dashboard

Panel filter di sisi kiri (rentang tanggal, stasiun, dan musim) memengaruhi seluruh grafik, kecuali grafik pola per jam yang selalu dihitung dari keseluruhan periode.

| Tab | Isi |
| --- | --- |
| **Tren Waktu** | Deret waktu bulanan dengan garis tren 12 bulan, serta perbandingan empat periode 12 bulan (menjawab Pertanyaan 1) |
| **Perbandingan Stasiun** | Peringkat 12 stasiun dan peta panas stasiun terhadap bulan (menjawab Pertanyaan 2) |
| **Faktor Cuaca** | Pengaruh kecepatan angin, musim, dan curah hujan, pola per jam, serta matriks korelasi (menjawab Pertanyaan 3) |
| **Peta & Kategori Harian** | Peta interaktif folium, komposisi kategori kualitas udara per periode, dan kalender kualitas udara harian selama 4 tahun |

## Catatan Teknis

- **Pembersihan data.** 74.027 sel kosong (sekitar 1% dari seluruh sel) diisi menggunakan interpolasi linier berbasis urutan waktu per stasiun. Pendekatan ini dipilih agar tidak ada baris yang terbuang, karena penghapusan baris akan membuang 9,17% observasi dan memutus kesinambungan deret waktu.
- **Outlier dipertahankan.** Nilai PM2.5 ekstrem merepresentasikan episode kabut asap nyata yang justru menjadi inti analisis, sehingga hanya ditandai melalui kolom `is_ekstrem`, bukan dihapus.
- **Periode 12 bulan.** Data dimulai Maret 2013 dan berakhir Februari 2017. Perbandingan antarwaktu menggunakan periode Maret-Februari agar keempat periode sama-sama utuh, bukan tahun kalender yang akan membuat 2013 dan 2017 terpotong.
- **Analisis lanjutan.** Menggunakan teknik *binning* dan *manual grouping* untuk kategori kualitas udara, serta *geospatial analysis* untuk menguji gradien kota-pinggiran. Keduanya tidak menggunakan algoritma machine learning.

## Sumber Data

Beijing Multi-Site Air Quality Data, tersedia melalui UCI Machine Learning Repository. Dataset berisi pengukuran per jam dari 12 stasiun pemantau kualitas udara di Beijing untuk 6 parameter polutan dan 6 parameter meteorologi.

## Baku Mutu yang Dijadikan Acuan

- **75 ug/m3** untuk rata-rata 24 jam, mengacu pada standar nasional Tiongkok GB 3095-2012 Kelas II.
- **15 ug/m3** untuk rata-rata 24 jam, mengacu pada pedoman WHO tahun 2021.
