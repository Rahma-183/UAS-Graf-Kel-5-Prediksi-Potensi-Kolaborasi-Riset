# Prediksi Potensi Kolaborasi Riset Peneliti UNESA Berbasis Knowledge Graph & GNN

Proyek Akhir Ujian Akhir Semester (UAS) Mata Kuliah **Graf Sains Data (GSD)**  
Program Studi S1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam — **Universitas Negeri Surabaya (UNESA)**.

---

## Tim Penyusun (Kelas 2024-B)
| Peran | Nama | NIM |
|---|---|---|
| Ketua | Rahmawati Dian Pratiwi | `24031554183` |
| Anggota 1 | Diyanti Pratiwi | `24031554016` |
| Anggota 2 | Kartika Nur Savira | `24031554049` |
| Anggota 3 | Maria Agatha Tetri Metrajati | `24031554189` |

Dokumen proposal lengkap dapat dilihat pada [Proposal.pdf](Proposal.pdf).

---

## Ringkasan Proyek
- **Judul Lengkap:** *Prediksi Potensi Kolaborasi Riset dan Pemetaan Kepakaran Dosen atau Peneliti Universitas Negeri Surabaya Menggunakan Heterogeneous Graph Neural Networks Berbasis Data OpenAlex*
- **Bidang Unggulan UNESA:** Kependidikan Tinggi (*Higher Education Research Network*)
- **Permasalahan Graf:** *Link Prediction* (memprediksi potensi kolaborasi riset baru antarpeneliti secara temporal)
- **Pertanyaan Penelitian:** Bagaimana kinerja arsitektur *Heterogeneous Graph Neural Networks* (GraphSAGE/GAT) dalam memprediksi potensi kolaborasi riset baru antarpeneliti UNESA berdasarkan struktur relasi penulis, publikasi, dan bidang ilmu secara temporal?
- **Sumber Data:** Akuisisi mandiri (*scraping*, *cleaning*, *archiving*) melalui **OpenAlex REST API** dengan fokus **10.000 peneliti Universitas Negeri Surabaya (`I23758234`)** dan publikasi artikel jurnal periode **2020–2026**.

### Tujuan Penelitian
1. Menyusun, membersihkan, dan memublikasikan dataset terbuka jejaring riset dosen UNESA periode 2020–2026 dari OpenAlex REST API.
2. Memodelkan publikasi ilmiah UNESA sebagai *Heterogeneous Knowledge Graph* dengan tiga jenis simpul (`Author`, `Work`, `Topic`) beserta relasi dan fitur atributnya.
3. Melatih *Heterogeneous Graph Neural Networks* (GraphSAGE/GAT) untuk *link prediction* dengan skema *temporal split*: data latih **2020–2024** dan data uji **2025–2026**.
4. Mengevaluasi performa prediksi kolaborasi menggunakan **AUC-ROC**, **Average Precision (AP)**, dan **Hits@K**, serta menyusun daftar rekomendasi kolaborasi riset lintas prodi/fakultas dan peta kepakaran dosen UNESA.

---

## Struktur Repositori
```text
.
├── Proposal.pdf                              # Dokumen proposal proyek UAS GSD
├── openalex_scraping.ipynb                   # Notebook scraping, cleaning, EDA awal, & archiving
├── README.md                                 # Dokumentasi proyek
├── dataset_openalex/                         # Dataset utama OpenAlex (2020–2026)
│   ├── authors.csv                           # 10.000 node peneliti UNESA
│   ├── works.csv                             # 9.994 node publikasi artikel (2020–2026)
│   ├── author_work_edges.csv                 # 27.999 edge Author → Work
│   ├── coauthor_edges.csv                    # 24.384 edge Co-authorship berbobot
│   ├── concept_edges.csv                     # 29.982 edge Work → Topic/Concept
│   ├── eda_overview.png                      # Visualisasi ringkasan EDA awal
│   ├── mini_ontology.png                     # Visualisasi sub-graf ontologi
│   └── README.md                             # Dokumentasi detail skema dataset
└── dataset_openalex_scopus/                  # Subset dataset terkurasi Scopus
    ├── authors.csv                           # 10.000 node peneliti
    ├── works.csv                             # 944 node publikasi
    ├── author_work_edges.csv                 # 4.808 edge Author → Work
    ├── coauthor_edges.csv                    # 5.786 edge Co-authorship berbobot
    ├── concept_edges.csv                     # 2.832 edge Work → Topic/Concept
    ├── eda_overview.png                      # Visualisasi ringkasan EDA subset Scopus
    └── mini_ontology.png                     # Visualisasi sub-graf ontologi subset Scopus
```

---

## Ontologi & Skema Knowledge Graph
Graf pengetahuan heterogen dibangun dari relasi antar-tabel dengan **3 jenis simpul (*node*)** dan **3 jenis busur (*edge*)**:

### Jenis Simpul & Fitur Dasar
| Simpul | Keterangan | Fitur Utama (Kolom CSV) | Key |
|---|---|---|---|
| `Author` | Peneliti / Dosen | `works_count`, `cited_by_count`, `h_index`, `i10_index`, `2yr_mean_citedness`, `top_concepts` | `author_id` |
| `Work` | Publikasi Artikel | `title`, `publication_year`, `cited_by_count`, `type`, `is_open_access`, `n_authors`, `keywords` | `work_id` |
| `Topic` | Topik / Bidang Ilmu | `topic_name`, `field`, `domain` | `topic_id` |

### Jenis Busur (*Edge*)
| Busur | Arah Relasi | Keterangan |
|---|---|---|
| `AUTHORED` | `Author → Work` | Menunjukkan kontribusi peneliti pada suatu publikasi (dilengkapi posisi penulis & tahun terbit) |
| `HAS_TOPIC` | `Work → Topic` | Menghubungkan publikasi dengan 3 topik teratas beserta skor, bidang (*field*), dan *domain* |
| `COAUTHOR_WITH` | `Author ↔ Author` | Relasi kolaborasi antarpeneliti dengan bobot `collab_count` (jumlah publikasi bersama) |

![Mini Ontologi Graf](dataset_openalex/mini_ontology.png)

---

## Ringkasan & Karakteristik Dataset
### 1. Jumlah Baris Data Utama (`dataset_openalex/`)
| Entitas / Relasi | File | Jumlah Baris |
|---|---|---:|
| Simpul Peneliti (`Author`) | `dataset_openalex/authors.csv` | 10.000 |
| Simpul Publikasi (`Work`) | `dataset_openalex/works.csv` | 9.994 |
| Busur `Author → Work` | `dataset_openalex/author_work_edges.csv` | 27.999 |
| Busur `Author ↔ Author` (`Co-authorship`) | `dataset_openalex/coauthor_edges.csv` | 24.384 |
| Busur `Work → Topic` | `dataset_openalex/concept_edges.csv` | 29.982 |

> Selain dataset utama di atas, tersedia pula subset `dataset_openalex_scopus/` berisi 10.000 `authors`, 944 `works`, 4.808 `author_work_edges`, 5.786 `coauthor_edges`, dan 2.832 `concept_edges`.

### 2. Aspek Khusus Dataset
- **Sparsity Tinggi (99,82% – 99,99%):** Derajat ko-author per peneliti memiliki median 3 (rata-rata 3,49), dan sebanyak 5.549 peneliti belum memiliki ko-author (*cold-start*), serta 89,5% pasangan ko-author hanya berkolaborasi 1 kali.
- **Class Imbalance Ekstrem (~1 : 54.000):** Pada graf latih ($\le 2024$), terdapat ~38,4 juta kemungkinan pasangan peneliti, sedangkan kolaborasi baru yang dapat diuji secara *transductive* pada periode uji (2025–2026) hanya 1.095 pasangan. Selain itu, ~84% kolaborasi baru pada 2025–2026 melibatkan minimal satu peneliti baru (*inductive*).
- **Distribusi Miring ke Kanan (*Right-Skewed*) & Outlier:** Variabel numerik seperti `works_count`, `cited_by_count`, dan `h_index` memiliki ketimpangan tinggi (nilai Gini sitasi publikasi 0,47). Outlier tidak dibuang karena merepresentasikan peneliti produktif (*hub*), melainkan ditangani dengan transformasi `log1p` dan normalisasi.

![EDA Overview](dataset_openalex/eda_overview.png)

---

## Metodologi & Arsitektur Model
1. **Persiapan Data & Feature Engineering:**
   - Transformasi `log1p` dan normalisasi pada fitur numerik `Author` dan `Work`, serta pengayaan fitur teks menggunakan **Sentence-BERT** dari judul, kata kunci, dan hierarki topik (`topic → field → domain`).
   - Fitur historis (`h_index`, `cited_by_count`, `works_count`) dihitung ulang hanya hingga tahun batas tiap tahap untuk mencegah *data leakage*.
2. **Temporal Split:**
   - **Data Latih:** Publikasi periode **2020–2024** (sebagian periode akhir disisihkan sebagai validasi untuk *tuning* dan *early stopping*).
   - **Data Uji:** Menggunakan graf publikasi **2020–2024** untuk memprediksi kolaborasi baru yang muncul pada **2025–2026**.
3. **Arsitektur GNN (Inductive):**
   - **Pra-proses:** Proyeksi `Linear + ReLU` per tipe simpul ke dimensi laten yang sama.
   - **Message Passing (Model Utama):** *Heterogeneous GraphSAGE* (`HeteroConv` dengan `SAGEConv` per relasi, 2 lapisan awal, agregasi `mean`, dan *skip connection* `skip-sum`). Model pembanding meliputi *Heterogeneous GAT* (`GATConv`) serta baseline *transductive* `Node2Vec`.
   - **Post-proses (*Link Predictor*):** Penggabungan embedding dua peneliti menggunakan perkalian per elemen (*Hadamard*) dan selisih mutlak, lalu diproses melalui MLP 2 lapisan (`Linear + ReLU → Linear`) untuk menghasilkan skor peringkat kolaborasi (dibandingkan dengan *dot-product*).
4. **Pelatihan & Evaluasi:**
   - *Loss:* Binary Cross-Entropy dengan *negative sampling* (campuran pasangan acak dan pasangan berdekatan di graf); Optimizer: Adam (`lr = 1e-3`).
   - *Metrik:* **AUC-ROC**, **Average Precision (AP)**, dan **Hits@K** (dievaluasi terpisah untuk kolaborasi baru vs berulang, serta pasangan *transductive* vs *inductive*).

---

## Referensi
1. Wang, H., & Le, Z. (2021). Expert recommendations based on link prediction during the COVID-19 outbreak. *Scientometrics*, 126(6), 4639–4658. https://doi.org/10.1007/s11192-021-03893-3
2. Kumar, D., Bhowmick, P. K., & Paik, J. H. (2023). Researcher influence prediction (ResIP) using academic genealogy network. *Journal of Informetrics*, 17(2), 101392. https://doi.org/10.1016/j.joi.2023.101392
3. Zhu, Y., Kim, D., Jiang, T., Zhao, Y., He, J., Chen, X., & Lou, W. (2024). Dependency, reciprocity, and informal mentorship in predicting long-term research collaboration: A co-authorship matrix-based multivariate time series analysis. *Journal of Informetrics*, 18(1), 101486. https://doi.org/10.1016/j.joi.2023.101486
4. Xie, X., Wu, J., Xiang, M., Tang, J., & Sheng, Y. (2025). DHGNN: A dynamic heterogeneous graph neural network for interpretable inventor collaboration prediction. *Journal of King Saud University Computer and Information Sciences*, 37(8). https://doi.org/10.1007/s44443-025-00255-4
5. Zhong, Z., Li, C.-T., & Pang, J. (2022). Hierarchical message-passing graph neural networks. *Data Mining and Knowledge Discovery*, 37(1), 381–408. https://doi.org/10.1007/s10618-022-00890-9
