# 🧬 Multi-Sample scRNA-seq Integration Using Harmony: Dissecting Cellular Heterogeneity in Inflammatory Bowel Disease

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python) ![Scanpy](https://img.shields.io/badge/Scanpy-1.12.1-green) ![Cells](https://img.shields.io/badge/Cells-40%2C084-orange) ![Donors](https://img.shields.io/badge/Donors-18-purple) ![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📌 Background

Inflammatory Bowel Disease (IBD) encompasses two major conditions — Crohn's disease (CD) and ulcerative colitis (UC) — affecting over 10 million people worldwide. While both are chronic inflammatory disorders of the gut, they differ fundamentally in their immune mechanisms, disease location, and treatment response. Understanding these differences at single-cell resolution is critical for developing more targeted therapies.

A major challenge in multi-patient scRNA-seq studies is **batch effects** — technical differences between samples that can obscure true biological variation. **Harmony** is a state-of-the-art integration algorithm that removes donor-specific batch effects while preserving disease-associated biological signals, enabling robust comparison across patients.

This project integrates scRNA-seq data from **18 donors** (6 Crohn's disease, 6 ulcerative colitis, 6 healthy controls) from colonic mucosa biopsies, demonstrating the full Harmony integration pipeline and uncovering cell-type-specific transcriptomic differences between IBD subtypes and healthy tissue.

---

## 🎯 Objectives

- Demonstrate the importance of batch correction in multi-sample scRNA-seq studies
- Apply Harmony integration to remove donor-specific batch effects across 18 patients
- Compare cellular composition between Crohn's disease, ulcerative colitis, and healthy controls
- Identify differentially expressed genes in myeloid cells between CD and normal tissue
- Validate cell type identities using canonical marker genes

---

## 🗂️ Dataset

| Field | Details |
|-------|---------|
| **Source** | [CZ CELLxGENE Discover](https://cellxgene.cziscience.com) |
| **Study** | Human inflammatory bowel disease (IBD) and healthy control 10x Single-cell transcriptomics data |
| **Tissue** | Colonic mucosa |
| **Cells** | 46,700 (40,084 after QC) |
| **Genes** | 32,354 |
| **Donors** | 18 total — 6 Crohn's disease, 6 ulcerative colitis, 6 healthy controls |
| **Assay** | 10× Chromium 3' v3 |
| **Clinical metadata** | CDEIS scores, treatment, disease location, biopsy site |

> ⚠️ Raw data is not included in this repository. Download the H5AD file directly from CELLxGENE and place it in the `data/` folder before running the notebook.

---

## 🔬 Methods

All analysis was performed in Python using the **Scanpy** and **harmonypy** frameworks.

**Quality Control** — Cells filtered to retain those with 200–6,000 detected genes, <60,000 UMI counts, and <30% mitochondrial gene content, removing 6,616 low-quality cells.

**Normalisation** — Library sizes normalised to 10,000 counts per cell followed by log1p transformation. Highly variable genes (n=2,873) identified using `batch_key='donor_id'` to ensure genes variable across all donors are retained.

**Harmony Integration** — PCA computed on HVGs, followed by Harmony integration using donor ID as the batch variable. Harmony converged in 6 iterations, indicating strong and correctable batch structure.

**Downstream Analysis** — UMAP computed on Harmony-corrected embeddings. Leiden clustering at resolution 0.5 identified 20 sub-clusters. Differential expression performed using Wilcoxon rank-sum test.

---

## 📊 Key Findings

### 1. Harmony successfully removes donor batch effects
Before integration, PCA shows donor-specific structure obscuring biological variation. After Harmony integration, all 18 donors mix uniformly within cell type clusters while disease-group separation is preserved — demonstrating effective batch correction.

![Harmony before/after](figures/harmony_before_after.png)

---

### 2. Five major cell populations identified across the gut mucosa
UMAP visualisation revealed well-separated clusters of plasma cells, T cells, epithelial cells, myeloid cells, and stromal cells, with 20 Leiden sub-clusters providing fine-grained resolution.

![UMAP](figures/umap_celltypes_disease_clusters.png)

---

### 3. Distinct cellular composition differences between CD, UC, and healthy controls
Cell type proportions differ markedly between disease groups:

- **Plasma cells** massively expanded in UC (~52%) vs CD (~30%) vs normal (~27%) — reflecting the humoral immunity predominance in UC
- **Myeloid cells** highest in CD (~13%) vs UC (~8%) vs normal (~6%) — consistent with the granulomatous inflammation characteristic of Crohn's disease
- **Epithelial cells** severely depleted in UC (~3%) vs normal (~29%) — indicating profound epithelial barrier disruption

![Composition](figures/celltype_composition.png)

---

### 4. Myeloid activation signature in Crohn's disease
Differential expression analysis of myeloid cells revealed a strong inflammatory activation signature in CD:

**Upregulated in CD myeloid cells:**
- `S100A8` & `S100A9` — calprotectin subunits, the most widely used clinical biomarker for IBD activity (measured as faecal calprotectin in clinic)
- `CXCL8` — IL-8, potent neutrophil-recruiting chemokine driving gut inflammation
- `IL1RN` — IL-1 receptor antagonist, counter-regulatory response to inflammation
- `BCL2A1` — anti-apoptotic gene enabling myeloid cell survival in inflamed tissue

**Downregulated in CD myeloid cells:**
- `TPSAB1` & `TPSB2` — mast cell tryptases, suggesting mast cell depletion
- `LMNA` — lamin A, downregulation linked to inflammatory macrophage activation
- `LGALS3` & `ANXA1` — anti-inflammatory mediators lost in pro-inflammatory shift

![Volcano](figures/volcano_myeloid_CD.png)

---

### 5. Cell type marker validation
All 5 cell types validated against canonical marker genes confirming biological accuracy of integration and clustering.

![Dotplot](figures/dotplot__ibd_markers.png)

---

## 📁 Repository Structure

```
├── README.md
├── ibd_harmony_integration.ipynb     ← Full annotated Harmony pipeline
├── figures/
│   ├── qc_metrics.png
│   ├── harmony_before_after.png
│   ├── umap_celltypes_disease_clusters.png
│   ├── celltype_composition.png
│   ├── volcano_myeloid_CD.png
│   └── dotplot__ibd_markers.png
├── data/
│   └── (download H5AD file from CELLxGENE — see Dataset section)
└── requirements.txt
```

---

## ⚙️ Requirements

```
scanpy==1.12.1
harmonypy==0.0.6
anndata
pandas
matplotlib
seaborn
numpy
scipy
leidenalg
python-igraph
```

```bash
pip install scanpy anndata matplotlib seaborn numpy pandas leidenalg python-igraph
pip install harmonypy==0.0.6
```

---

## 🙏 Acknowledgements

Data was obtained from the [CZ CELLxGENE Discover](https://cellxgene.cziscience.com) platform. Harmony integration performed using [harmonypy](https://github.com/slowkow/harmonypy). Analysis performed using the [Scanpy](https://scanpy.readthedocs.io) ecosystem.
