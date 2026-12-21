```markdown
# scRNAseq-system-immunology-demo

## Project overview

This repository contains R scripts for single-cell RNA sequencing (scRNA-seq) data analysis and basic immune system exploration. It is designed for medical and biology students to practice reproducible data analysis workflows.

## Research field

Medical omics and systems immunology.

## Analysis workflow

This demo contains two R scripts:

1. `scripts/01_create_seurat_object.R` — Load 10X Genomics scRNA-seq data and create a Seurat object.
2. `scripts/02_qc_cluster_marker.R` — Perform quality control, normalization, clustering, and marker gene identification.

## Directory structure

```text
scRNAseq-system-immunology-demo-学生版/
├── README.md
├── .gitignore
├── scripts/
│   ├── 01_create_seurat_object.R
│   └── 02_qc_cluster_marker.R
├── data/
│   ├── raw/
│   └── metadata/
├── results/
│   ├── objects/
│   └── tables/
├── figures/
│   └── figure1/
└── docs/
	└── analysis_notes.md
```

## Input data

Place 10X Genomics-formatted input files in `data/raw/filtered_feature_bc_matrix/`. This folder typically contains:

```text
barcodes.tsv.gz
features.tsv.gz
matrix.mtx.gz
```

## Running order

Run the scripts from the repository root, in order:

```sh
Rscript scripts/01_create_seurat_object.R
Rscript scripts/02_qc_cluster_marker.R
```

## Output files

Main output files include:

```text
results/objects/01_raw_seurat_object.rds
results/objects/02_processed_seurat_object.rds
results/tables/cluster_markers.csv
figures/figure1/QC_violin_before_filter.pdf
figures/figure1/UMAP_clusters.pdf
figures/figure1/marker_dotplot.pdf
figures/figure1/featureplot_markers.pdf
```

## Notes

Large sequencing data and large Seurat objects are not uploaded to GitHub. This repository stores code, documentation, and small result files only.
```
