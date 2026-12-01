# Praktik Forecasting Kafe ☕📈

**Mata Kuliah:** Data Science — Semester 5 · **Pertemuan 10:** Supervised Learning: Prediksi / Forecasting · **Kelompok 08**

Repo ini berisi materi praktik versi ramah pemula untuk materi *Supervised Learning: Prediksi / Forecasting*: satu **dataset publik penjualan kafe** dan satu **notebook step-by-step** yang memprediksi berapa cangkir kopi yang terjual **besok**.

> Filosofinya: satu studi kasus yang dekat dengan mahasiswa (kafe), alur sederhana, hanya library standar — tanpa ARIMA/Prophet/deep learning.

---

## 📦 Dataset

| | |
|---|---|
| **File** | [`kafe_penjualan_harian.csv`](./kafe_penjualan_harian.csv) |
| **Raw URL** | `https://raw.githubusercontent.com/XsafiD/dataset-cafe-forecasting/refs/heads/main/kafe_penjualan_harian.csv` |
| **Periode** | 1 Des 2025 – 30 Nov 2026 (harian, **365 baris**) |
| **Target** | `cangkir_terjual` (numerik → cocok untuk materi estimasi/regresi) |
| **Reproducible** | Ya — dibangkitkan dengan seed tetap (`numpy` seed 42) |
| **Kualitas** | Bersih, tanpa missing value & outlier ekstrem — fokus penuh ke forecasting |

### Skema kolom

| Kolom | Tipe | Keterangan |
|---|---|---|
| `tanggal` | tanggal | urut harian 2025-12-01 → 2026-11-30 |
| `hari` | teks | Senin–Minggu |
| `is_weekend` | 0/1 | Sabtu & Minggu |
| `is_hari_libur` | 0/1 | ±13 hari libur nasional (tanggal Hijriah *perkiraan* — data sintetis untuk belajar) |
| `promo` | 0/1 | lebih sering Jumat–Minggu (logika bisnis) |
| `curah_hujan_mm` | float | musiman ala Indonesia: basah Nov–Mar, kering Jun–Ags (0–60 mm) |
| `cangkir_terjual` | int | **TARGET** — jumlah cangkir kopi terjual |

### Pola yang ditanamkan di data

- **Trend** — bisnis tumbuh pelan (+0.04 cangkir/hari dari baseline ±120)
- **Seasonality mingguan** — Sabtu/Minggu ±1.25–1.35× lebih ramai, Selasa paling sepi
- **Exogenous** — promo +25%, hari libur nasional +40%, hujan −0.6 cangkir per mm
- **Noise** — Normal(0, 8) agar tidak terlalu "sempurna"

Statistik: mean 132.8 · min 73 · max 231 · std 35.6.

---

## 🚀 Cara Menjalankan Notebook

Notebook (`praktik-forecasting-kafe.ipynb`) **memuat data langsung dari URL GitHub** — tidak perlu upload apa pun.

**Google Colab (paling mudah):**
1. Buka [colab.research.google.com](https://colab.research.google.com) → *File → Upload notebook* → pilih `praktik-forecasting-kafe.ipynb`
2. *Runtime → Run all* (atau jalankan sel satu per satu dengan `Shift+Enter` — disarankan, baca penjelasannya!)

**Jupyter lokal:**
```bash
pip install pandas numpy matplotlib scikit-learn
jupyter lab praktik-forecasting-kafe.ipynb
```

---

## 🗺️ Isi Notebook (8 Bagian)

| # | Bagian | Konsep materi yang dibawakan |
|---|---|---|
| 0 | Persiapan | impor library, muat data dari URL |
| 1 | EDA mini | trend & seasonality terlihat dari plot |
| 2 | **Trik lag feature** | `shift(1)` → mengubah deret waktu jadi tabel supervised (+ bahas *data leakage*) |
| 3 | Split time-aware | latih masa lalu, uji masa kini — **jangan shuffle** |
| 4 | Baseline naif | "prediksi besok = hari ini" + MAE/RMSE/MAPE |
| 5 | Linear Regression | model estimasi + baca koefisien (interpretable) |
| 6 | Perbandingan | tabel metrik & plot aktual vs prediksi |
| 7–8 | Prediksi besok + kesimpulan | hasil akhir + latihan mandiri |

---

## ✅ Hasil Terverifikasi (Run-All, 13/13 cell OK)

| Model | MAE | RMSE | MAPE |
|---|---|---|---|
| Baseline naif | 30.07 | 42.65 | 23.52% |
| **Linear Regression** | **9.07** | **12.28** | **6.21%** |

- Perbaikan MAE **±70%** — model menang karena menangkap pola mingguan yang tak terlihat baseline naif
- Koefisien terbaca: promo **+36**, hari libur **+51**, weekend **+46**, hujan **−0.6/mm** ☔
- Prediksi 1 Des 2026: **±107 cangkir** (data terakhir 30 Nov = 103, hari Senin)

---

## 📚 Peta Materi

Notebook ini adalah versi sederhana dari materi Pertemuan 10. Versi riset lengkap (ARIMA, Holt-Winters, Prophet, deep learning, conformal prediction) ada di makalah & riset terpisah di repositori mata kuliah.

**Tiga pelajaran kunci:** (1) lag feature adalah jembatan deret waktu → tabel supervised, (2) urutan waktu tidak boleh diacak saat split, (3) selalu mulai dari baseline.

---

*Kredit: dibuat sebagai bahan praktik tugas presentasi mata kuliah Data Science. Dataset sintetis — bebas dipakai untuk belajar.*
