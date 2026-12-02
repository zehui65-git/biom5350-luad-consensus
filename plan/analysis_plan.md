# Analysis plan: cross-study LUAD tumor-to-adjacent expression changes

## Research question

How consistent are tumor-versus-adjacent log2 fold changes between the GSE75037 microarray study and the GSE229705 RNA-seq study of lung adenocarcinoma? Adjacent non-tumor lung is the reference in both studies. Positive log2 fold change means higher expression in tumor; negative log2 fold change means lower expression in tumor.

## Agreed choices

- Use a paired within-patient analysis in each study.
- Match tumor and adjacent samples by GEO patient ID and tissue label, using sample annotations rather than relying on sample-title strings alone.
- Use the processed GEO Series Matrix for GSE75037.
- Use `GSE229705_counts-raw.csv.gz` as the count matrix for DESeq2. Use the GSE229705 Series Matrix/sample metadata to identify patient IDs and tissue labels. Derive normalized values from the raw counts for QC plots.
- Match study results by HGNC gene symbol. Record and exclude unmapped or ambiguous identifiers from the cross-study comparison.
- Plot all genes shared between studies. Highlight genes with BH-adjusted $p < 0.05$ in both studies, distinguishing concordant and opposite fold-change directions.
- Label up to 10 genes that are significant in both studies and change in opposite directions. Rank labels by the lowest (best) value of the larger of the two adjusted p-values, so selected genes have strong evidence in both studies.
- Save a table of all shared genes that are significant in both studies and change in opposite directions. Include both studies' log2 fold changes and adjusted p-values.
- Define the consistent-change table as shared genes with the same fold-change direction and BH-adjusted $p < 0.05$ in both studies. No additional minimum fold-change cutoff is planned.

## GEO records and pairing

### GSE75037 (microarray)

The GEO record describes 83 matched pairs (166 samples total), on Illumina HumanWG-6 v3.0 (GPL6884). Use the processed, log2-scale GEO Series Matrix and sample metadata. Match the tumor and adjacent samples for each patient by patient identifier and tissue annotation. The expected analysis set is 83 complete pairs.

### GSE229705 (RNA-seq)

The GEO record contains 246 samples: 123 tumor and 123 adjacent lung samples. Metadata review found 123 complete patient pairs and no unmatched samples. Some sample titles contain suffixes or extra tissue text, so pair using the GEO patient and tissue characteristics. The count matrix is the supplementary file `GSE229705_counts-raw.csv.gz` (listed by GEO as 9.9 MB); it will be downloaded only after this plan is approved. Use the Series Matrix/sample metadata for the pairing table.

For each study, create a sample-inclusion table with at least GEO accession, sample title, patient ID, tissue label, matched-pair ID, inclusion status, and reason. Include every sample reviewed. If future metadata or file checks reveal a sample that cannot be matched to exactly one tumor and one adjacent sample, exclude it from the paired model and state the specific reason (missing counterpart, duplicate tissue sample, missing patient/tissue annotation, or other documented issue). Do not silently discard samples.

## Differential-expression analyses

### GSE75037

Use the processed log2 expression values without re-normalizing the GEO-normalized matrix. Map GPL6884 probes to HGNC symbols using the platform annotation. Where multiple array probes map to the same symbol, average their log2 expression values to form one gene-level row and document the number of probes represented. Fit a limma model with patient pair and tissue as factors (patient blocking; tumor versus adjacent contrast). Apply Benjamini-Hochberg adjustment across the genes tested. Report all tested genes, not only significant genes.

### GSE229705

Read the raw count matrix and confirm that values are non-negative integer counts and that sample columns match the GEO sample metadata. Remove all-zero genes; use DESeq2's standard independent filtering for the inferential results. Set adjacent tissue as the reference and fit the paired design `~ patient_id + tissue`, testing tumor versus adjacent. Use DESeq2 size-factor-normalized counts and a variance-stabilizing transformation for QC plots, while retaining raw counts as the model input. Apply Benjamini-Hochberg adjustment and report all genes tested.

### Result tables

Each study notebook will show and save a complete gene-level results table in `results/tables/`. Include gene identifier, HGNC symbol where available, log2 fold change, test statistic, raw p-value, adjusted p-value, and the method-specific supporting columns (for example, mean expression/base mean and standard error). Keep unmapped or ambiguous identifiers visible in the per-study result tables with their mapping status; omit them only from symbol-based cross-study matching.

## QC and manual review

The two study notebooks will include plots and checkpoints that can be inspected manually:

- **GSE75037:** sample expression distributions (boxplots and/or density plots), sample correlation or distance heatmap, and PCA of the processed log2 expression values. Check that the 166 sample columns are accounted for, that there are 83 tumor/adjacent pairs, and that expression values are on the expected log2 scale.
- **GSE229705:** library-size/total-count and detected-gene summaries, sample distance or correlation heatmap, and PCA using variance-stabilized counts. Check that the count matrix has the expected samples, columns align with metadata, counts are integer-valued, and the 123 pairs are represented.
- **Both:** inspect plots for outlying samples and verify patient/tissue labels, pair counts, model design, and factor reference levels before interpreting results. Do not exclude a sample solely because it appears separated in a PCA; document any exclusion and its objective reason in the inclusion table.
- **Model checks:** verify that each paired design is full rank, each included patient has exactly one tumor and one adjacent sample, and the reported contrast is tumor relative to adjacent. Confirm that adjusted p-values are BH-adjusted and that the exported result table includes all tested genes.

## Cross-check GEO sample labels against the papers

Before fitting models, compare GEO sample annotations with the original publication associated with each GEO record and its supplementary sample or clinical tables, where available. Check patient identifiers, tumor versus adjacent tissue descriptions, cohort/sample counts, and the reported paired design against the GEO metadata and pairing table. For GSE229705, also check whether the GEO patient/tissue labels agree with the sample descriptions in the paper and its supplements; for GSE75037, perform the same check against its cited paper and supplements.

Record this review in a compact label-check table in each study notebook, with the GEO sample or patient, GEO patient/tissue labels, corresponding paper description or table reference, agreement status, and any follow-up decision. Preserve the original GEO labels alongside any normalized labels. If a discrepancy is found, document the evidence and exclude or resolve the affected sample only according to a stated, reproducible rule; do not silently infer a corrected label. Provide links or citations to the GEO record, publication, and supplementary source used so each check can be repeated.

## Cross-study comparison

In the comparison notebook, standardize identifiers to HGNC gene symbols using the relevant platform/reference annotations, strip Ensembl version suffixes when present, and retain only unambiguous symbol mappings. Average multiple GSE75037 probe signals by symbol as described above. If multiple RNA-seq gene identifiers map ambiguously to one symbol, document and exclude that symbol from the shared-gene comparison rather than choosing an effect based on its p-value.

Join the full study results by HGNC symbol. Save a mapping/overlap summary that reports the number of genes tested in each study, successfully mapped symbols, shared symbols, and excluded ambiguous or unmapped identifiers. Make the main scatterplot with GSE75037 log2 fold change on the x-axis and GSE229705 log2 fold change on the y-axis. Plot all shared genes, include zero reference lines, and highlight genes significant in both studies, using separate visual treatment for same-direction and opposite-direction changes. Label up to 10 of the jointly significant opposite-direction genes using the agreed ranking rule. Save the table of all jointly significant opposite-direction genes in `results/tables/`; include HGNC symbol, both log2 fold changes, both adjusted p-values, direction in each study, and the label-rank/labelled status. The consistent-change table will contain genes meeting the agreed same-direction and adjusted-p-value criterion in both studies, with each study's log2 fold change and adjusted p-value shown.

## Notebooks and outputs

Create three R Jupyter notebooks (`.ipynb`) using the R kernel so the analysis can be run cell by cell in CoCalc:

1. `notebooks/GSE75037_microarray.ipynb`
2. `notebooks/GSE229705_rnaseq.ipynb`
3. `notebooks/cross_study_comparison.ipynb`

Each study notebook will include the sample-inclusion table, GEO-to-paper label-check table, QC plots, analysis checkpoints, and complete results table. The comparison notebook will include the all-shared-gene scatterplot, gene-mapping/overlap summary, consistent-change table, and jointly significant opposite-direction gene table. Save figures in `results/figures/` and result/mapping tables in `results/tables/`. End each notebook with a final code cell that prints `sessionInfo()`.

## Limitations

The two studies use different measurement platforms: microarray probes and RNA-seq counts have different technical properties, dynamic ranges, and gene-annotation steps. Their log2 fold changes are comparable as direction and effect-size summaries, but remaining platform and preprocessing differences can affect their magnitudes and which genes pass significance thresholds. The studies also include different patient groups, so they are not paired or directly matched across studies; cohort composition and study-specific clinical or technical factors may contribute to differences. The cross-study comparison therefore describes agreement across these datasets and does not estimate a single pooled effect or establish that platform differences caused any disagreement.

## Reproducibility and project boundaries

- Use R and tidyverse tools for data organization and summaries, with limma for GSE75037 and DESeq2 for GSE229705.
- Record GEO accessions, source filenames, analysis parameters, package versions, and all exclusions in the notebooks.
- Keep original GEO downloads in `data/raw/` unchanged and excluded from Git. Write derived tables and figures only to their designated `results/` folders.
- Include readable checkpoints (sample counts, pair counts, ID matching summaries, model setup, filtering, and result counts) so each step can be checked by rerunning the notebook and inspecting its output.

## Approval gate

This document is the proposed plan. Do not download expression data, write the analysis notebooks/code, or run the analysis until the user has reviewed and approved this plan.
