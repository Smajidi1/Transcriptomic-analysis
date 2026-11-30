# Transcriptomic Analysis

R-based analysis of human blood transcriptomic datasets to investigate gene expression changes associated with ischemic stroke. This repository documents my analytical contributions, methods, and supporting code for differential expression, cross-dataset comparisons, and pathway analysis.

## Research objective

To identify shared gene expression changes between ischemic stroke patients and controls across multiple datasets, and investigate the biological pathways associated with these changes. This analysis aims to prioritize candidate blood-based biomarkers for further investigation and better understand the molecular processes associated with ischemic stroke.

## Data

- **Source:** Publicly available gene expression microarray datasets from NCBI Gene Expression Omnibus (GEO).
- **Dataset accessions:** GSE22255, GSE16561, and GSE58294.
- **Organism and tissue:** Human (*Homo sapiens*); peripheral blood mononuclear cells (GSE22255) and blood-derived RNA (GSE16561 and GSE58294).
- **Study design:** Gene expression comparisons between ischemic stroke and control groups within each dataset, followed by cross-dataset comparisons of genes and biological pathways.

| Dataset | Stroke group | Control group |
|---|---|---|
| GSE22255 | 20 ischemic stroke patients | 20 controls |
| GSE16561 | 39 ischemic stroke patients | 24 controls |
| GSE58294 | 69 cardioembolic stroke samples collected at three time points: <3, 5, and 24 hours | 23 control samples |
