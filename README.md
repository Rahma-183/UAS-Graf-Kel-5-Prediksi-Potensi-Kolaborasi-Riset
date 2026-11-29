# Prediksi Potensi Kolaborasi Riset Peneliti UNESA Berbasis Knowledge Graph & GNN

Proyek Akhir Ujian Akhir Semester (UAS) Mata Kuliah **Graf Sains Data (GSD)**  
Program Studi S1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam — **Universitas Negeri Surabaya (UNESA)**.

---

## Ringkasan Proyek
- **Bidang Unggulan UNESA:** Kependidikan Tinggi (*Higher Education Research Network*)
- **Permasalahan Graf:** *Link Prediction* (memprediksi potensi kolaborasi riset baru antar peneliti)
- **Sumber Data:** Akuisisi mandiri (*scraping*, *cleaning*, *archiving*) melalui **OpenAlex REST API** dengan fokus **10.000 peneliti aktif Universitas Negeri Surabaya (`I23758234`)** dan publikasi artikel jurnal periode **2020–2026**.

---

## Struktur Repositori
```text
.
├── openalex_scraping.ipynb                   # Notebook scraping, cleaning, EDA awal, & archiving
├── README.md                                 # Dokumentasi proyek
└── dataset_openalex/
    ├── authors.csv                           # 10.000 node peneliti UNESA
    ├── works.csv                             # 9.994 node publikasi artikel (2020–2026)
    ├── author_work_edges.csv                 # 27.999 edge Author → Work
    ├── coauthor_edges.csv                    # 24.384 edge Co-authorship berbobot
    ├── concept_edges.csv                     # 29.982 edge Work → Topic/Concept
    ├── eda_overview.png                      # Visualisasi mentah EDA awal
    ├── mini_ontology.png                     # Visualisasi sub-graf ontologi
    ├── openalex_indonesia_research_collab.zip# Arsip terkompresi dataset
    └── README.md                             # Dokumentasi detail skema dataset
```

---

## Ringkasan Dataset Aktual
| Entitas / Relasi | File | Jumlah Baris |
|---|---|---:|
| Simpul Peneliti (`Author`) | `dataset_openalex/authors.csv` | 10.000 |
| Simpul Publikasi (`Work`) | `dataset_openalex/works.csv` | 9.994 |
| Busur `Author → Work` | `dataset_openalex/author_work_edges.csv` | 27.999 |
| Busur `Author ↔ Author` (`Co-authorship`) | `dataset_openalex/coauthor_edges.csv` | 24.384 |
| Busur `Work → Topic` | `dataset_openalex/concept_edges.csv` | 29.982 |
