# Laporan Preprocessing Data

**Judul:** Membersihkan Data Minat Baca Orang Indonesia (2020–2023)

---

## 1. Latar Belakang
Dataset **`TGM_2020-2023_eng.csv`** berisi informasi tentang minat baca masyarakat Indonesia dari tahun 2020 sampai 2023.  

Namun, ada sebagian angka yang terlalu **jauh berbeda** dari data lainnya (disebut **outlier** atau **data pencilan**).  
Data pencilan ini bisa bikin analisis menjadi **tidak akurat**.  

Karena itu, kita perlu membersihkan data agar hasil analisis lebih **benar dan bisa dipercaya**.

---

## 2. Metode yang Dipakai
Kita menggunakan metode **IQR (Interquartile Range)**.  
Caranya cukup gampang:

1. Cari **Q1** (angka di bawah 25% data) dan **Q3** (angka di atas 75% data).  
2. Hitung **IQR = Q3 – Q1**.  
3. Tentukan batas aman:  
   - **Batas bawah** = Q1 – 1.5 × IQR  
   - **Batas atas** = Q3 + 1.5 × IQR  
4. Semua angka di luar batas itu dianggap **outlier** → lalu dibuang.  

Bayangkan kita punya data nilai ujian: sebagian besar nilainya 60–90, tapi ada 5 dan 1000.  
Angka 5 dan 1000 akan dianggap **outlier** karena terlalu jauh dari kelompok utama.

---

## 3. Isi Repository
- 📂 **Dataset asli** → data sebelum dibersihkan.  
- 📂 **Dataset bersih** → data setelah outlier dihapus.  
- 📓 **Notebook Python/Colab** → catatan proses pembersihan.  
- 📝 **README.md** → dokumen penjelasan singkat (file ini).  

---

## 4. Kesimpulan
- Ada beberapa angka yang terlalu ekstrem di dataset.  
- Setelah dibersihkan dengan metode **IQR**, data jadi lebih **rapi dan realistis**.  
- Hasil analisis selanjutnya akan lebih **tepat dan bermanfaat**.  

---

✨ Dengan data yang bersih, kita bisa lebih mudah memahami tren minat baca masyarakat Indonesia.


import pandas as pd
df = pd.read_csv("TGM 2020-2023_eng.csv")
