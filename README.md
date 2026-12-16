# Mesin Pencari Jurnal Kesehatan & Medis

Implementasi mesin pencari makalah/jurnal medis multi-field berbasis **Python**, **SQLite**, **TF-IDF + Cosine Similarity (Baseline)**, serta **Perluasan Query dengan Word2Vec** untuk Tugas Akhir / Praktikum *Information Retrieval* di Program Studi Informatika, UPN "Veteran" Jawa Timur.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kihan11/medical-journal-search-engine/blob/main/Mesin_Pencari_Jurnal_Medis_final.ipynb)

---

## Ringkasan Proyek

Sistem ini dirancang untuk melakukan pencarian dan perankingan abstrak jurnal medis secara terstruktur menggunakan inverted index dan pembobotan TF-IDF, kemudian membandingkan performa baseline terhadap perluasan query berbasis *word embedding* (Word2Vec).

### Fitur Utama
- **Penyimpanan Multi-Field (SQLite):** Menyimpan `doc_id`, `title`, `condition_label`, `category`, `abstract`, dan `searchable_text` (menerapkan *title boosting* 2x).
- **Preprocessing Domain Medis:** Case folding, tokenisasi klinis (`[a-z0-9]+(?:-[a-z0-9]+)?`) agar istilah medis bertanda hubung/angka seperti `c1-c2`, `ca19-9`, `disease-free`, dan `beta-blocker` tetap utuh, serta penghapusan *stopwords* bahasa Inggris (menghasilkan 14.002 term unik).
- **Pembobotan & Ranking:** TF-IDF dengan smooth IDF (`1 + ln((1 + N) / (1 + DF))`), normalisasi L2, Cosine Similarity via *inverted index* (`postings`), dan aturan *tie-breaking* `(-score, doc_id)`.
- **Perluasan Query (Word2Vec):** Dilatih dengan `gensim.models.Word2Vec` (`vector_size=50`, `window=5`, `min_count=3`, `workers=1`, `seed=42`, `epochs=15`) yang menambahkan hingga 2 tetangga terdekat per token query dengan bobot TF tambahan sebesar `0.3` (dilengkapi *fallback* Sparse PPMI-SVD untuk lingkungan offline).
- **Pengujian Kasus Tepi (`assert`):** Verifikasi otomatis untuk query kosong, token di luar vocabulary (OOV), `k=0`, urutan skor menurun, dan *tie-breaking* `doc_id` menaik pada dua dokumen identik.

---

## Dataset

Menggunakan **Medical Abstracts Text Classification Corpus** ([`sebischair/medical-abstracts-tc-corpus`](https://github.com/sebischair/medical-abstracts-tc-corpus)) pada file `medical_tc_train.csv` sebanyak **1.000 baris** (988 abstrak unik + 12 entri multi-label) yang tersebar di 5 kategori klinis:

| Kategori Klinis | Jumlah Dokumen |
| :--- | :---: |
| General pathological conditions | 316 |
| Neoplasms | 227 |
| Cardiovascular diseases | 223 |
| Nervous system diseases | 132 |
| Digestive system diseases | 102 |
| **Total** | **1.000** |

---

## Struktur Repositori

```text
medical-journal-search-engine/
├── Mesin_Pencari_Jurnal_Medis_final.ipynb   # Notebook utama (indeksasi, search, Word2Vec, evaluasi)
├── medical_tc_train.csv                     # Korpus abstrak medis
├── relevance_labels.csv                     # 10 query uji medis beserta ID dokumen relevan (Q01-Q10)
├── .gitignore                               # Mengecualikan database sementara & data privasi responden
└── README.md                                # Dokumentasi proyek
```

Dimas Fathi Fahreza
Farhan Hidayat
Muhammad Kihan Faza
