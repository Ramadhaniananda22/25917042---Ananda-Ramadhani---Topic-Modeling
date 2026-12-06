# Topic Modeling dengan LDA dan BERTopic

Ananda Ramadhani (NIM 25917042), mata kuliah Text Analytics.

Membandingkan LDA (gensim) dan BERTopic pada dataset berita BBC, secara kuantitatif (coherence c_v, topic diversity, proporsi outlier, NMI terhadap kategori resmi) dan kualitatif (isi topik dan heatmap kategori).

## Dataset

- **Berkas:** `data/bbc_text_cls.csv` (2.225 artikel berita BBC, 5 kategori: business, entertainment, politics, sport, tech).
- **Sumber:** Kaggle: (tempel tautan halaman dataset di sini).
- **Ukuran:** sekitar 4,8 MB (di bawah batas 25 MB, jadi ikut diunggah).

## Isi repositori

| Berkas | Keterangan |
|---|---|
| `25917042_Ananda_Ramadhani_TopicModeling.ipynb` | Notebook (dengan output tersimpan) |
| `data/bbc_text_cls.csv` | Dataset |
| `requirements.txt` | Daftar pustaka |

## Cara menjalankan

1. Buka notebook di Google Colab, lalu unggah `bbc_text_cls.csv` atau letakkan di folder `data/`.
2. Jalankan seluruh sel secara berurutan (Run all). Sel pertama memasang pustaka. Jika muncul galat kompatibilitas numpy, pilih Runtime, Restart session, lalu jalankan ulang.
3. Waktu proses sekitar 10 sampai 20 menit di Colab (pelatihan LDA untuk 8 nilai K dan embedding BERTopic paling lama).

## Ringkasan metode

- **Preprocessing (LDA):** lowercasing, hapus angka dan tanda baca, tokenisasi, stopwords, lemmatization.
- **LDA:** K = 3, 4, 5, 6, 7, 8, 10, 12, dipilih berdasarkan coherence c_v tertinggi.
- **BERTopic:** embedding `all-MiniLM-L6-v2`, UMAP, HDBSCAN, c-TF-IDF, pada teks asli.
