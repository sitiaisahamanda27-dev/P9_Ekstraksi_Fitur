# Praktikum 9: Ekstraksi Fitur (Bentuk, Warna, Tekstur, dan Titik Kunci)

| Keterangan | Isi |
|---|---|
| Mata kuliah | Computer Vision |
| Studi kasus | SIMUTEH |
| Nama | Siti Aisah Riski Amanda |
| NIM | 2330521007 |
| SEED | 1007 (4 digit terakhir NIM) |

## Deskripsi

Praktikum ini mempelajari ekstraksi fitur, yaitu mengubah citra menjadi angka-angka yang menggambarkan ciri objek (bentuk, warna, tekstur, dan titik kunci) agar dapat dipakai untuk membedakan kelas.

## Berkas

- `P09_Ekstraksi_Fitur_2330521007.ipynb`: notebook utama
- `Kode_P09_2330521007.zip`: arsip folder kerja, dibuat oleh sel terakhir
- `README_P09.md`: dokumen ini

## Kebutuhan

- Python 3 di Google Colab atau Jupyter (dijalankan di Colab dengan OpenCV 5.1.0)
- `opencv-python`, `numpy`, `pandas`, `matplotlib`, `scikit-image`

```bash
pip install opencv-python numpy pandas matplotlib scikit-image
```

## Cara Menjalankan

1. Buka notebook di Google Colab atau Jupyter.
2. Periksa variabel `NAMA` pada sel identitas.
3. Pilih **Runtime > Restart session and run all** (di Jupyter: **Restart Kernel and Run All Cells**).
4. Simpan notebook beserta keluarannya, lalu ambil berkas ZIP.

## Daftar Tugas

| Tugas | Topik | Temuan utama |
|---|---|---|
| 1 | Fitur bentuk | Momen Hu tahan terhadap geser, putar, dan skala. |
| 2 | Warna dan GLCM | Statistik warna harus dihitung di dalam mask. GLCM manual sama dengan `scikit-image`. |
| 3 | LBP dan HOG | Kode LBP = 178. Dimensi HOG untuk citra 64×128 adalah 3.780. |
| 4 | Titik kunci ORB dan SIFT | ORB jauh lebih cepat. SIFT menghasilkan lebih banyak kecocokan dan lebih tahan skala. |
| 5 | Rasio Fisher dan standardisasi | Fitur paling membedakan: `H_std` (43,09) dan `V_std` (14,02). |
| 6 | Fitur latar | Rasio Fisher V turun dari 10,72 (seluruh citra) menjadi 0,40 (dalam mask). |

## Data

- Tugas 1–3 memakai bentuk, matriks, dan citra buatan.
- Tugas 4 memakai `skimage.data.astronaut()`.
- Tugas 5–6 memakai **data sintetis**: daun sehat dan daun bercak, masing-masing 40 citra. Data ini bukan foto daun asli.

Untuk memakai citra proyek, gunakan fungsi `ekstrak_fitur(img, mask)` dengan mask hasil segmentasi Praktikum 7.

## Keluaran (`kerja_p09/`)

| Berkas | Isi |
|---|---|
| `titik_kunci_orb.png` | Visualisasi titik kunci ORB |
| `titik_kunci_proyek.npz` | Deskriptor ORB dan SIFT dari citra contoh, belum dari citra proyek |
| `tabel_fitur_proyek.csv` | Tabel fitur 80 citra sintetis |
| `rasio_fisher.csv` | Rasio Fisher tiap fitur |
| `sebaran_fitur.png` | Diagram sebar fitur |

## Keterbatasan

- Hasil pada data sintetis belum tentu berlaku untuk data proyek nyata.
- Fitur GLCM dan LBP dihitung pada kotak pembatas daun, sehingga sebagian piksel latar ikut terhitung.
- Rasio Fisher dihitung dari seluruh data, sebelum data dibagi menjadi latih dan uji.
