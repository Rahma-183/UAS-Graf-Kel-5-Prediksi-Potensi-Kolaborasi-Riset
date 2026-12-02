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

Dokumen proposal lengkap dapat dilihat pada [Proposal Project Akhir_GSD Kelompok 5.pdf](Proposal%20Project%20Akhir_GSD%20Kelompok%205.pdf).

---

## Ringkasan Proyek
- **Judul Lengkap:** *Prediksi Potensi Kolaborasi Riset dan Pemetaan Kepakaran Dosen atau Peneliti Universitas Negeri Surabaya Menggunakan Heterogeneous Graph Neural Networks Berbasis Data OpenAlex*
- **Bidang Unggulan UNESA:** Kependidikan Tinggi (*Higher Education Research Network*)
- **Permasalahan Graf:** *Link Prediction* (memprediksi potensi kolaborasi riset baru internal **UNESA–UNESA** secara temporal)
- **Pertanyaan Penelitian:** Bagaimana kinerja arsitektur *Heterogeneous Graph Neural Networks* (GraphSAGE/GAT) dalam memprediksi potensi kolaborasi riset baru antarpeneliti UNESA berdasarkan struktur relasi penulis, publikasi, dan bidang ilmu secara temporal?
- **Sumber Data:** Akuisisi mandiri (*scraping*, *cleaning*, *archiving*) melalui **OpenAlex REST API** dengan cakupan afiliasi **Universitas Negeri Surabaya (`I23758234`)** untuk publikasi artikel jurnal periode **2020–2026** yang **terkurasi khusus terindeks Scopus** (filter gabungan 37.503 ISSN Scopus aktif `dhimmel/scopus` dan status CWTS Core OpenAlex).

### Tujuan Penelitian
1. Menyusun, membersihkan, dan memublikasikan dataset terbuka jejaring riset dosen UNESA terindeks Scopus periode 2020–2026 dari OpenAlex REST API.
2. Memodelkan publikasi ilmiah UNESA sebagai *Heterogeneous Knowledge Graph* dengan tiga jenis simpul (`Author`, `Work`, `Topic`) beserta relasi dan fitur atributnya.
3. Melatih *Heterogeneous Graph Neural Networks* (GraphSAGE/GAT) untuk *link prediction* dengan skema *temporal split*: data latih **2020–2024** dan data uji **2025–2026**.
4. Mengevaluasi prediksi kolaborasi menggunakan **AUC-ROC**, **Average Precision (AP)**, dan **Hits@K**, lalu menyusun rekomendasi kolaborasi riset internal serta peta kepakaran dosen UNESA.

---

## Struktur Repositori
```text
.
├── Proposal Project Akhir_GSD Kelompok 5.pdf   # Dokumen proposal proyek UAS GSD
├── openalex_scraping.ipynb                     # Notebook akuisisi data (scraping, filter Scopus, cleaning)
├── main_gnn_link_prediction.ipynb              # Notebook utama (Graf, ENA, SBERT, Training, & Tuning GNN)
├── README.md                                   # Dokumentasi proyek & progres kemajuan
├── dataset_openalex/                           # Arsip dataset awal OpenAlex (sebelum kurasi Scopus)
├── dataset_openalex_scopus/                    # Dataset final terkurasi Scopus (2020–2026)
│   ├── authors.csv                             # 10.000 profil peneliti UNESA
│   ├── works.csv                               # 944 publikasi artikel jurnal terindeks Scopus
│   ├── author_work_edges.csv                   # 4.808 relasi Author → Work
│   ├── coauthor_edges.csv                      # 5.786 relasi Co-authorship berbobot (2.166 internal UNESA)
│   ├── concept_edges.csv                       # 2.832 relasi Work → Topic (749 topik unik)
│   ├── eda_overview.png                        # Ringkasan EDA awal dataset Scopus
│   ├── mini_ontology.png                       # Sub-graf ontologi awal
│   └── outlier_visualization.png               # Visualisasi deteksi outlier (aturan IQR)
└── outputs/                                    # Visualisasi & tabel hasil ENA, pelatihan, dan tuning
    ├── 01_ontology_graph.png                   # Ilustrasi ontologi graf pengetahuan
    ├── 02_ena_centrality_distribution.png      # Distribusi derajat & top-10 centrality (ENA)
    ├── 03_ena_coauthor_network.png             # Visualisasi subgraf Giant Component (ENA)
    ├── 04_ena_homophily_temporal.png           # Homophily/heterophily rate & distribusi temporal (ENA)
    ├── 05_gnn_architecture.png                 # Ilustrasi arsitektur Heterogeneous GraphSAGE
    ├── 06_training_validation_curves.png       # Kurva Loss, AUC-ROC, & AP (Train vs Validasi - Awal)
    ├── 06b_tuned_train_val_curves.png          # Kurva Train vs Validasi (Baseline vs Tuned)
    ├── 07_ablation_tuning.png                  # Hasil hyperparameter tuning (GNN Design Space)
    ├── ena_summary.csv                         # Ringkasan metrik ENA
    ├── ena_top_centrality.csv                  # Top-20 peneliti UNESA berdasarkan centrality
    ├── train_val_metrics_summary.csv           # Metrik akhir fase latih vs validasi & diagnosis temuan
    └── tuning_results.csv                      # Rekap 15 konfigurasi tuning GNN Design Space
```

---

## Spesifikasi Graf Pengetahuan yang Termodelkan
Graf pengetahuan heterogen dibangun dari `dataset_openalex_scopus/` dengan **3 jenis simpul (*node*)** dan **3 jenis busur (*edge*)**:

### Jumlah Simpul & Fitur
| Simpul | Jumlah | Fitur Utama (Kolom CSV + Rekayasa Fitur) | Key |
|---|---:|---|---|
| `Author` | 11.933 *(10.000 UNESA + 1.933 eksternal)* | `works_count`, `cited_by_count`, `h_index`, `i10_index`, `2yr_mean_citedness` (`log1p` + normalisasi) + *Sentence-BERT* (`all-MiniLM-L6-v2`) dari `top_concepts` & judul karya | `author_id` |
| `Work` | 944 | `publication_year`, `cited_by_count` (`log1p` + normalisasi), `is_open_access`, `n_authors` + *Sentence-BERT* dari `title` & `keywords` | `work_id` |
| `Topic` | 749 *(159 field, 4 domain)* | *Sentence-BERT* dari hierarki `topic_name`, `field`, dan `domain` | `topic_id` |

### Jumlah Busur (*Edge*)
| Busur | Arah Relasi | Jumlah | Keterangan |
|---|---|---:|---|
| `AUTHORED` | `Author → Work` | 4.808 | Kontribusi peneliti pada publikasi Scopus 2020–2026 |
| `HAS_TOPIC` | `Work → Topic` | 2.832 | 3 topik teratas per publikasi berbobot `topic_score` |
| `COAUTHOR_WITH` | `Author ↔ Author` | 5.786 | 2.166 internal UNESA–UNESA & 3.620 lintas institusi (berbobot `collab_count`) |

![Ontologi Graf Pengetahuan](outputs/01_ontology_graph.png)

---

## Exploratory Network Analysis (ENA pada Data Graf)
Analisis ENA dilakukan pada jejaring ko-author internal **UNESA–UNESA** (rincian lengkap pada [outputs/ena_summary.csv](outputs/ena_summary.csv) dan [outputs/ena_top_centrality.csv](outputs/ena_top_centrality.csv)):
- **Sparsity Ekstrem (99,99567%):** Dari 10.000 peneliti UNESA, sebanyak **729 peneliti (7,29%)** aktif berkolaborasi internal (2.166 edge) dan **9.271 peneliti (92,71%)** terisolasi.
- **Struktur Topologi (Subgraf Aktif):** Terdapat 34 komponen terhubung dengan *Giant Component* mencakup **628 node (86,1%)**, derajat rata-rata **5,94** (median 4, maks 48), *Average Clustering Coefficient* **0,6538**, dan *Degree Assortativity* **0,2931**.
- **Homophily vs Heterophily Rate:**
  - **Domain Ilmu (UNESA–UNESA):** Homophily **84,35%** | Heterophily **15,65%**.
  - **Field / Bidang Ilmu (UNESA–UNESA):** Homophily **57,66%** | Heterophily **42,34%**.
  - **Afiliasi Institusi (Seluruh Edge):** Internal UNESA **37,44%** | Lintas Institusi **62,56%**.

![Distribusi Derajat & Centrality](outputs/02_ena_centrality_distribution.png)
![Subgraf Giant Component](outputs/03_ena_coauthor_network.png)
![Homophily & Distribusi Temporal](outputs/04_ena_homophily_temporal.png)

---

## Kemajuan Pengerjaan (Fase Pelatihan, Validasi, & Hyperparameter Tuning)

### 1. Arsitektur Model GNN
- **Model Utama:** *Heterogeneous GraphSAGE* (`HeteroConv` + `SAGEConv` per relasi) dengan *pre-process* `Linear + ReLU`, agregasi `mean`, *skip connection* `skip-sum`, dan *post-process* gabungan `[h_u * h_v, |h_u - h_v|]` → MLP 2 lapisan.
- **Model Pembanding (sesuai Proposal):** *Heterogeneous GAT* (`GATConv` per relasi), *Dot-Product Decoder*, dan *Node2Vec* (*baseline transductive*).
- **Skema Pelatihan & Validasi (Anti-Data Leakage):** Graf pesan `2020–2023` (970 pasangan internal UNESA) dengan *message-passing/supervision edge masking* dan *hard + random negative sampling*, divalidasi pada kolaborasi baru internal UNESA tahun **2024** (rasio evaluasi tetap `1:50`, *early stopping* berbasis **Validation AP**).

![Arsitektur Heterogeneous GraphSAGE](outputs/05_gnn_architecture.png)

### 2. Nilai Metrik Fase Latih vs Validasi (`<=2023 → 2024`, Rasio 1:50)
Rekap lengkap tersedia di [outputs/train_val_metrics_summary.csv](outputs/train_val_metrics_summary.csv):

| Model (Fase Latih `<=2023` → Val `2024`) | Best Epoch | Train Loss | Val Loss | Train AUC | Val AUC | Train AP | Val AP | Val Hits@50 | Val Hits@100 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Hetero GraphSAGE (Tuned)** | **44** | **0.3270** | **0.1924** | **0.9753** | **0.9019** | **0.6847** | **0.2878** | **0.2000** | **0.3105** |
| Hetero GraphSAGE (Baseline Awal) | 16 | 0.5113 | 0.2340 | 0.8571 | 0.8085 | 0.3025 | 0.1937 | 0.1368 | 0.2421 |
| Hetero GAT (Baseline Awal) | 18 | 0.5292 | 0.3673 | 0.8967 | 0.7454 | 0.3812 | 0.1217 | 0.1000 | 0.1368 |
| Hetero GraphSAGE (Dot-Product) | 16 | 0.6961 | 0.6978 | 0.7440 | 0.7322 | 0.0702 | 0.0500 | 0.0158 | 0.0421 |

![Kurva Latih & Validasi Awal](outputs/06_training_validation_curves.png)
![Kurva Latih & Validasi Sebelum vs Sesudah Tuning](outputs/06b_tuned_train_val_curves.png)

### 3. Temuan Proses Latih & Hasil Hyperparameter Tuning (*GNN Design Space*)
Sebanyak **15 konfigurasi** diuji mengikuti *GNN Design Space* (rekap di [outputs/tuning_results.csv](outputs/tuning_results.csv)):
- **Dampak Tuning:** Penambahan `BatchNorm + Dropout 0.2` dan penyesuaian kedalaman pada *Heterogeneous GraphSAGE* meningkatkan **Val AUC dari `0.8085` → `0.9019`** dan **Val AP dari `0.1937` → `0.2878`** (+48,6% relatif). Sementara pada *Heterogeneous GAT (BN + Dropout 0.2)* yang dilatih hingga epoch 54, Val AP mencapai **`0.3013`** (`Val AUC = 0.8750`).
- **Overfitting:** Pada epoch lanjut, *gap* antara `Train AP (0.6847)` dan `Val AP (0.2878)` cukup lebar akibat sparsity ekstrem dan ukuran pasangan positif yang kecil, sehingga *early stopping* dan regularisasi sangat diperlukan.
- **Underfitting pada Dot-Product:** Loss tertahan di `~0.696` (`Val AP = 0.0500`), menunjukkan decoder tanpa parameter tidak cukup ekspresif dibandingkan MLP 2 lapisan.
- **Over-smoothing pada 3 Lapisan:** Penambahan kedalaman menjadi 3 lapisan menurunkan `Val AP` ke `0.1421`, sedangkan 1–2 lapisan dengan `skip-sum` dan agregasi `mean` memberikan performa terbaik.

![Hasil Hyperparameter Tuning GNN Design Space](outputs/07_ablation_tuning.png)

### Tahap Selanjutnya (Menuju Laporan Akhir)
- Optimalisasi lanjutan (*re-training* penuh pada graf `2020–2024` serta eksperimen *ranking loss* dan fitur struktural pasangan).
- Pelaporan lengkap evaluasi multi-seed pada data uji **2025–2026** (*transductive*, *inductive*, dan *repeated*), penyusunan daftar rekomendasi kolaborasi lintas bidang internal UNESA, serta pemetaan kepakaran dosen UNESA.

---

## Referensi
1. Wang, H., & Le, Z. (2021). Expert recommendations based on link prediction during the COVID-19 outbreak. *Scientometrics*, 126(6), 4639–4658. https://doi.org/10.1007/s11192-021-03893-3
2. Kumar, D., Bhowmick, P. K., & Paik, J. H. (2023). Researcher influence prediction (ResIP) using academic genealogy network. *Journal of Informetrics*, 17(2), 101392. https://doi.org/10.1016/j.joi.2023.101392
3. Zhu, Y., Kim, D., Jiang, T., Zhao, Y., He, J., Chen, X., & Lou, W. (2024). Dependency, reciprocity, and informal mentorship in predicting long-term research collaboration: A co-authorship matrix-based multivariate time series analysis. *Journal of Informetrics*, 18(1), 101486. https://doi.org/10.1016/j.joi.2023.101486
4. Xie, X., Wu, J., Xiang, M., Tang, J., & Sheng, Y. (2025). DHGNN: A dynamic heterogeneous graph neural network for interpretable inventor collaboration prediction. *Journal of King Saud University Computer and Information Sciences*, 37(8). https://doi.org/10.1007/s44443-025-00255-4
5. Zhong, Z., Li, C.-T., & Pang, J. (2022). Hierarchical message-passing graph neural networks. *Data Mining and Knowledge Discovery*, 37(1), 381–408. https://doi.org/10.1007/s10618-022-00890-9
