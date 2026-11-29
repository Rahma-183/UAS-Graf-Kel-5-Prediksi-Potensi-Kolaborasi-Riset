# Dataset: Kolaborasi Riset Peneliti Indonesia (OpenAlex)

**Dibuat oleh:** [Tim GSD]
**Tanggal scraping:** 2026-11-29
**Sumber:** OpenAlex API (https://api.openalex.org)

## Deskripsi
Dataset ini berisi data publikasi ilmiah dan kolaborasi riset dari peneliti di
perguruan tinggi Indonesia (Jawa Timur), digunakan untuk tugas Graph Neural Network
pada mata kuliah Graf Sains Data (GSD) UNESA.

## Institusi Target
Universitas Negeri Surabaya

## Rentang Tahun
2020 – 2026 (hanya artikel jurnal)

## Struktur File
| File | Deskripsi | Jumlah Baris |
|---|---|---|
| authors.csv | Node Peneliti | 10,000 |
| works.csv | Node Publikasi | 9,994 |
| author_work_edges.csv | Edge Author → Work | 27,999 |
| coauthor_edges.csv | Edge Co-authorship (berbobot) | 24,384 |
| concept_edges.csv | Edge Work → Topik/Konsep | 29,982 |

## Kolom Utama
### authors.csv
- `author_id`: ID OpenAlex unik
- `display_name`: Nama peneliti
- `institution_name`: Nama institusi
- `works_count`: Total karya
- `cited_by_count`: Total sitasi
- `h_index`: H-index peneliti
- `i10_index`: I10-index
- `2yr_mean_citedness`: Rata-rata sitasi 2 tahun terakhir
- `top_concepts`: Top-3 bidang ilmu (pipe-separated)

### coauthor_edges.csv (Edge utama untuk Link Prediction)
- `author_1`, `author_2`: Pasangan peneliti
- `collab_count`: Bobot edge = jumlah paper yang ditulis bersama
