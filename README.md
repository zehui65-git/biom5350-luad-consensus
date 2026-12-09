# LUAD tumor versus adjacent lung expression comparison

## Research question

Which genes show a consistent expression difference between lung adenocarcinoma tumors and adjacent non-tumor lung tissue from the same patients, across a microarray study and an RNA-seq study?

The analysis estimates tumor-versus-adjacent log2 fold changes within each study, maps tested features to unique, unambiguous approved HGNC symbols, and compares the shared genes. A gene is called part of the same-direction consensus when its BH-adjusted p-value is below 0.05 in both studies, and both log2 fold changes have the same sign.

## Studies

| GEO study | Assay |            Paired samples | Within-study comparison |
| :-------- | :--------- | ------------------------: | :----------------------------------------------------------------------------------------------------------------------------- |
| GSE75037 | Microarray |  83 patient-matched pairs | Paired limma model; adjacent lung is the reference |
| GSE229705 | RNA-seq | 123 patient-matched pairs | limma on log2(normalized counts + 1), low-expression filtering, patient ID in the paired model; adjacent lung is the reference |

For GSE229705, raw counts were checked for integer, non-negative values and used for library-size QC. The final differential-expression model uses the GEO-provided normalized counts. The original planned raw-count DESeq2 run was stopped after errors(running for too long); it was not retried. This method change is reflected in the final RNA-seq results.

## Inputs

Keep the GEO source files under data/raw/ and unchanged:

- data/raw/GSE75037_series_matrix.txt.gz - processed microarray expression and sample metadata.
- data/raw/GPL6884.annot.gz - microarray platform annotation used for probe-to-gene mapping.
- data/raw/GSE229705_series_matrix.txt.gz - RNA-seq sample metadata.
- data/raw/GSE229705_counts-raw.csv.gz - raw RNA-seq counts used for count validation and library-size QC.
- data/raw/GSE229705_counts-normalized.csv.gz - normalized RNA-seq counts used in the final limma model.

**Running from the beginning:** The notebooks read the input files from `P00_Final_Project/LUAD/data/raw/`. If the required files are already there, you can run the notebooks directly. Otherwise, download them from `P00_Final_Project_Data/data/raw/` and place them in `P00_Final_Project/LUAD/data/raw/` before running the notebooks.

## How to run

Open each R notebook in CoCalc from the project root and run its cells from top to bottom in this order:

1. Microarray: [GSE75037_microarray.ipynb](notebooks/GSE75037_microarray.ipynb)
2. RNA-seq: [GSE229705_rnaseq.ipynb](notebooks/GSE229705_rnaseq.ipynb)
3. Cross-study comparison: [cross_study_comparison.ipynb](notebooks/cross_study_comparison.ipynb)

The first two notebooks produce the study-level results used by the cross-study notebook. Input and output paths in the notebooks are relative to the project root. Use the packages loaded in each notebook setup cell. In the original cross-study notebook, GO enrichment outputs are saved under `results/tables/final results/` and `results/figures/final results/`; in the combined test notebook, they are saved under `test/results/tables/` and `test/results/figures/`.

## Combined test notebook

[test/code_test_notebook.ipynb](test/code_test_notebook.ipynb) combines all three analysis notebooks listed above in "How to run" in order: GSE75037 microarray, GSE229705 RNA-seq, then the cross-study comparison. Start it with a fresh R kernel and run the cells from top to bottom. Each study section writes its tables and figures under `test/results/`; the comparison section reads the study-level results tables created earlier in that same run. This keeps the test outputs separate from the project results under `results/`.

## Main results

After excluding ambiguous, unmapped, and duplicate canonical HGNC mappings, the studies contributed the following tested genes and cross-study results:

| Result | Genes |
| :-- | --: |
| Unique unambiguous genes tested in GSE75037 | 18,742 |
| Unique unambiguous genes tested in GSE229705 | 16,037 |
| Shared unique HGNC symbols tested in both studies | 13,612 |
| Significant in both studies (BH-adjusted p < 0.05 in each) | 6,934 |
| Same-direction consensus genes | 5,315 |
| Higher in tumors in both studies | 2,703 |
| Lower in tumors in both studies | 2,612 |
| Significant in both, opposite directions | 1,619 |

The gene-level tables below show the top 10 genes in each set, ranked by the larger of the two BH-adjusted p-values (smallest first). Thus, every listed gene has BH-adjusted p < 0.05 in both studies. Log2 fold changes are tumor relative to adjacent lung.

### Top 10 same-direction consensus genes

| HGNC symbol | Microarray log2FC | Microarray BH-adjusted p | Microarray direction | RNA-seq log2FC | RNA-seq BH-adjusted p | RNA-seq direction |
| :-- | --: | --: | :-- | --: | --: | :-- |
| SPOCK2 | -3.143 | 9.02e-47 | Lower in tumors | -2.236 | 1.00e-39 | Lower in tumors |
| CAV1 | -4.112 | 2.10e-47 | Lower in tumors | -2.543 | 1.50e-39 | Lower in tumors |
| ITLN2 | -6.019 | 6.42e-49 | Lower in tumors | -4.457 | 7.80e-37 | Lower in tumors |
| PTPRB | -3.158 | 3.22e-42 | Lower in tumors | -2.077 | 1.36e-36 | Lower in tumors |
| RTKN2 | -3.291 | 1.48e-36 | Lower in tumors | -3.571 | 4.27e-39 | Lower in tumors |
| GPM6A | -1.732 | 1.57e-41 | Lower in tumors | -3.312 | 4.30e-36 | Lower in tumors |
| SERTM1 | -2.187 | 1.81e-37 | Lower in tumors | -4.391 | 4.61e-36 | Lower in tumors |
| STX11 | -1.756 | 2.27e-42 | Lower in tumors | -1.960 | 1.69e-35 | Lower in tumors |
| GRK5 | -1.630 | 7.47e-41 | Lower in tumors | -1.887 | 2.02e-35 | Lower in tumors |
| SPTBN1 | -2.057 | 2.89e-35 | Lower in tumors | -1.306 | 6.68e-37 | Lower in tumors |

All 10 genes shown here had lower expression in tumors in both studies. The next table lists the top 10 genes with consistently higher expression in tumors.

### Top 10 same-direction genes with higher expression in tumors

| HGNC symbol | Microarray log2FC | Microarray BH-adjusted p | Microarray direction | RNA-seq log2FC | RNA-seq BH-adjusted p | RNA-seq direction |
| :-- | --: | --: | :-- | --: | --: | :-- |
| OCIAD2 | 1.757 | 9.36e-32 | Higher in tumors | 2.345 | 2.50e-38 | Higher in tumors |
| GCNT3 | 4.924 | 1.97e-30 | Higher in tumors | 4.361 | 2.02e-35 | Higher in tumors |
| PDIA4 | 1.743 | 1.11e-30 | Higher in tumors | 1.383 | 2.81e-30 | Higher in tumors |
| NECTIN4 | 2.353 | 1.95e-29 | Higher in tumors | 2.718 | 2.10e-29 | Higher in tumors |
| SACK1A | 3.353 | 1.20e-29 | Higher in tumors | 4.030 | 8.02e-29 | Higher in tumors |
| COL10A1 | 3.484 | 1.71e-28 | Higher in tumors | 2.282 | 6.55e-29 | Higher in tumors |
| TMPRSS4 | 2.981 | 2.73e-28 | Higher in tumors | 4.761 | 3.10e-35 | Higher in tumors |
| NME1 | 1.493 | 3.38e-28 | Higher in tumors | 2.143 | 3.28e-36 | Higher in tumors |
| MMP11 | 5.120 | 6.07e-35 | Higher in tumors | 3.875 | 1.69e-27 | Higher in tumors |
| TIMP1 | 1.547 | 1.03e-27 | Higher in tumors | 1.479 | 3.13e-27 | Higher in tumors |

### Top 10 opposite-direction significant genes

For each gene, one study shows higher expression in tumors and the other shows lower expression.

| HGNC symbol | Microarray log2FC | Microarray BH-adjusted p | Microarray direction | RNA-seq log2FC | RNA-seq BH-adjusted p | RNA-seq direction |
| :-- | --: | --: | :-- | --: | --: | :-- |
| RPS9 | -0.749 | 4.84e-18 | Lower in tumors | 0.705 | 1.85e-19 | Higher in tumors |
| CDC42BPB | 0.718 | 4.61e-16 | Higher in tumors | -0.652 | 5.82e-23 | Lower in tumors |
| MAP4 | 0.954 | 1.45e-22 | Higher in tumors | -0.507 | 8.81e-16 | Lower in tumors |
| RPL21 | -1.098 | 2.34e-15 | Lower in tumors | 0.716 | 4.42e-22 | Higher in tumors |
| AGO2 | 1.050 | 2.79e-15 | Higher in tumors | -0.516 | 1.70e-15 | Lower in tumors |
| CANX | -1.045 | 3.73e-24 | Lower in tumors | 0.595 | 3.37e-15 | Higher in tumors |
| CD48 | -1.442 | 8.06e-14 | Lower in tumors | 1.323 | 2.01e-15 | Higher in tumors |
| LRRFIP1 | 1.568 | 2.07e-13 | Higher in tumors | -0.405 | 7.29e-14 | Lower in tumors |
| MRPL34 | -0.725 | 1.18e-18 | Lower in tumors | 0.575 | 3.10e-13 | Higher in tumors |
| DMD | 0.339 | 3.65e-13 | Higher in tumors | -0.748 | 4.84e-13 | Lower in tumors |

### GO Biological Process enrichment

GO over-representation was run with `clusterProfiler::enrichGO()` and human `org.Hs.eg.db` annotations for the same-direction significant genes, using all shared genes tested in both studies as the background. Genes were counted as usable when they had at least one GO Biological Process annotation. The table reports the input and usable counts; the plot shows up to the 10 most significant terms per group with BH-adjusted p < 0.05. Its term selection and point count were checked against the saved tables.

| Direction in both studies | Input genes | GO BP-usable genes | Significant GO BP terms (BH-adjusted p < 0.05) |
| :-- | --: | --: | --: |
| Higher in tumors | 2,703 | 2,486 | 120 |
| Lower in tumors | 2,612 | 2,403 | 1,020 |
| Shared tested background | 13,612 | 12,398 | — |

The higher-in-tumor set was enriched for terms related to mitochondrial translation and gene expression, chromosome segregation, and ribosome/RNA processing. The lower-in-tumor set was enriched for angiogenesis, vascular and circulatory processes, endothelial development, and cell-substrate adhesion. These are GO annotation enrichments among the selected genes, not evidence that those processes are causal.

- [GO BP results for genes higher in tumors](results/tables/final%20results/go_bp_higher_in_tumors.csv)
- [GO BP results for genes lower in tumors](results/tables/final%20results/go_bp_lower_in_tumors.csv)
- [Side-by-side GO BP dot plot](results/figures/final%20results/go_bp_enrichment_side_by_side.png)

The consensus requires BH-adjusted p &lt; 0.05 in each study and log2 fold changes with the same sign. Final cross-study tables are collected in [results/tables/final results/](results/tables/final%20results/), and the comparison plot is in [results/figures/final results/](results/figures/final%20results/). The same final results are also summarized in test/results/.

- [Same-direction consensus table](results/tables/final%20results/cross_study_significant_same_direction.csv)
- [Opposite-direction table](results/tables/final%20results/cross_study_significant_opposite_direction.csv)
- [All genes significant in both studies](results/tables/final%20results/cross_study_significant_both_studies.csv)
- [Cross-study gene-mapping counts](results/tables/final%20results/cross_study_gene_match_counts.csv)
- [Cross-study shared-gene log2 fold-change plot](results/figures/final%20results/cross_study_shared_gene_log2FC_scatter.png)

## AI use

- Tool: OpenAI Codex in CoCalc.
- Model: GPT-6-based Codex model.
- Date: 2026-12-05.
- The agent helped organize sample manifests and QC, prepare the paired differential-expression analyses, harmonize gene identifiers to HGNC symbols, and compare study-level log2 fold changes.

## Limitations and trust

- **What I verified myself:** I ran all the notebooks and reviewed the fold-change scatterplot. I checked the top-ten ranking because all ten labeled genes fell in the lower-left corner. All ten had negative log2 fold changes in both studies, meaning their expression was lower in tumors than in adjacent lung.
- **What I tested by rerunning:** I ran every cell in the combined notebook and got the same results as in the original analysis: 6,934 genes significant in both studies in two tables. Of those genes, 5,315 changed in the same direction, and 1,619 changed in opposite directions.
- **What I took on faith:** I relied on the original researchers’ patient IDs and tissue labels to pair each tumor with the right adjacent sample. I also used the normalized RNA-seq counts supplied by the study and the published gene annotations.
