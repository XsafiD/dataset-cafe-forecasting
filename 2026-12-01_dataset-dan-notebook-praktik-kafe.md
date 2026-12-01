---
created_at: 2026-12-01
topic: "Praktik Pertemuan 10: Dataset Kafe & Notebook Forecasting untuk Pemula"
tags: [data-science, supervised-learning, forecasting, praktikum, dataset-sintetis, linear-regression, lag-features, baseline-naif, pertemuan-10]
source_urls:
  - "https://github.com/XsafiD/dataset-cafe-forecasting"
  - "https://raw.githubusercontent.com/XsafiD/dataset-cafe-forecasting/refs/heads/main/kafe_penjualan_harian.csv"
related_files:
  - "[Dataset CSV](./kafe_penjualan_harian.csv)"
  - "[Notebook Praktik](./praktik-forecasting-kafe.ipynb)"
  - "[Riset Lengkap: Forecasting](../2026-10-21_supervised-learning-prediksi-forecasting.md)"
  - "[Rencana PPT Lama (versi advance)](../../04_TUGAS/forecasting-supervised-learning/2026-10-21_rencana-ppt-forecasting.md)"
  - "[Makalah: Supervised Learning — Forecasting](../../04_TUGAS/forecasting-supervised-learning/2026-10-21_makalah-supervised-learning-forecasting.md)"
related_discussions:
  - "2026-10-21: Riset Supervised Learning: Prediksi / Forecasting (Pertemuan 10) — latar konsep lengkap"
  - "2026-10-21: Rencana PPT forecasting (versi advance) — PPT versi pemula akan dibuat terpisah"
suggested_location: "04_TUGAS/forecasting-supervised-learning"
status: inbox
ai_model: "GLM 5.3 (Zhipu AI)"
---

# Praktik Pertemuan 10: Dataset Kafe & Notebook Forecasting untuk Pemula

> 📚 **Konteks:** Pertemuan 10 — Supervised Learning: Prediksi / Forecasting (Kelompok 08), presentasi Jumat 4 Desember 2026.
> 🎯 **Tujuan:** Versi praktik yang **ramah pemula** — PPT lama (24 slide: ARIMA → Prophet → TFT → conformal) dinilai terlalu advance; materi inti dipadatkan jadi 1 studi kasus kafe.

---

## 1. File dalam Folder Ini

| File | Keterangan |
|---|---|
| `kafe_penjualan_harian.csv` | Dataset sintetis penjualan kafe, 365 baris (1 Des 2025 – 30 Nov 2026) — **dipublikasikan publik di [repo GitHub](https://github.com/XsafiD/dataset-cafe-forecasting)** |
| `praktik-forecasting-kafe.ipynb` | Notebook praktik 8 bagian, komentar bahasa Indonesia, terverifikasi Run-All — memuat data **langsung dari URL GitHub** (Colab-ready) |

**Dependensi notebook:** hanya `pandas`, `numpy`, `matplotlib`, `scikit-learn` — semua tersedia di Colab & Jupyter standar. Tidak perlu ARIMA/Prophet/pmdarima.

## 2. Deskripsi Dataset

**Publikasi:** https://github.com/XsafiD/dataset-cafe-forecasting (raw URL dipakai langsung oleh notebook)

**Skema:**

| Kolom | Tipe | Keterangan |
|---|---|---|
| `tanggal` | tanggal | 2025-12-01 s.d. 2026-11-30 (harian, 365 baris) |
| `hari` | teks | Senin–Minggu |
| `is_weekend` | 0/1 | Sabtu & Minggu |
| `is_hari_libur` | 0/1 | ~13 hari libur nasional (beberapa tanggal Hijriah **perkiraan** — data sintetis untuk belajar) |
| `promo` | 0/1 | lebih sering muncul Jumat–Minggu (logika bisnis) |
| `curah_hujan_mm` | float | musiman ala Indonesia (basah Nov–Mar, kering Jun–Ags), 0–60 mm |
| `cangkir_terjual` | int | **TARGET** yang diprediksi |

**Pola sintetis yang ditanamkan (reproducible, seed 42):**

- **Baseline** ±120 cangkir/hari + **trend** +0.04/hari (bisnis tumbuh pelan)
- **Seasonal mingguan** — multiplier per hari: Senin 0.85 … Jumat 1.00, Sabtu 1.35, Minggu 1.25
- **Promo** +25%, **hari libur** +40%, **hujan** −0.6 cangkir per mm
- **Noise** Normal(0, 8)

**Statistik ringkas hasil generate:** mean 132.8, min 73, max 231, std 35.6. Rata-rata Sabtu 182.5 vs Selasa 102.8 — pola akhir pekan sangat jelas.

## 3. Struktur Notebook (8 Bagian)

1. **Bagian 0 — Persiapan**: impor library, muat CSV, `info()` + `describe()`
2. **Bagian 1 — EDA mini**: plot time series (trend + gerigi mingguan) & bar rata-rata per hari
3. **Bagian 2 — Trik lag feature**: `shift(1)` → `lag_1`, `lag_7`, `rolling_mean_7` (+ penjelasan data leakage)
4. **Bagian 3 — Split time-aware**: 30 hari terakhir = data uji, **tanpa shuffle**
5. **Bagian 4 — Baseline naif**: prediksi besok = hari ini; definisi MAE/RMSE/MAPE dengan bahasa manusia
6. **Bagian 5 — Linear Regression**: latih + evaluasi + **baca koefisien** (interpretable)
7. **Bagian 6 — Perbandingan & visual**: tabel metrik + plot aktual vs prediksi
8. **Bagian 7–8 — Prediksi besok & kesimpulan**: prediksi 1 Des 2026 + 4 latihan mandiri

## 4. Hasil Verifikasi (Run-All Nyata, 13/13 Cell OK)

| Model | MAE | RMSE | MAPE |
|---|---|---|---|
| Baseline naif | 30.07 | 42.65 | 23.52% |
| **Linear Regression** | **9.07** | **12.28** | **6.21%** |

- Perbaikan MAE: **−21 cangkir (±70% lebih akurat)** — model menang karena menangkap pola mingguan
- Koefisien terbaca: promo **+36**, hari libur **+51**, weekend **+46**, hujan **−0.6/mm**
- Prediksi 1 Des 2026: **±107 cangkir** (data terakhir 30 Nov = 103, Senin)

> ✅ Validasi `nbformat`: VALID (33 cells). Notebook memuat data langsung dari URL GitHub publik — **bisa dijalankan di Google Colab tanpa mengunggah apa pun**; untuk pemakaian offline, unduh CSV lalu ganti `URL_DATA` menjadi path lokal.

## 5. Poin Bercerita untuk Presentasi (Nanti Dipakai di PPT)

1. **Prediction vs Forecasting** bisa ditunjukkan langsung: regresi Pertemuan 9 ≠ forecasting, karena fitur utama forecasting adalah *masa lalu dari target itu sendiri*
2. **Data leakage** konkret: contoh rolling tanpa `shift(1)` = curang
3. **Baseline dulu baru model** — naif MAE 30 vs LR MAE 9; pesan: "model harus membuktikan diri lebih baik dari cara paling bodoh"
4. **Interpretabilitas**: koefisien bisa dibaca ke pemilik kafe
5. **Ketidakpastian**: cuaca besok tidak diketahui → fitur masa depan sebagian harus diasumsikan

## 6. Status & Next Step

- [x] Step 1 — Dataset CSV ✅
- [x] Step 2 — Notebook .ipynb (terverifikasi) ✅
- [ ] Step 3 — PPT versi pemula (dibahas setelah step 1–2 selesai; kandidat 12–15 slide, fokus studi kasus kafe, detail advance dipindah ke handout/Q&A)
