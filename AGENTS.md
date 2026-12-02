# Project

How consistent are tumor-to-adjacent log2 fold changes between the microarray and RNA-seq studies of lung adenocarcinoma?

# Data

Use GSE75037 (microarray) and GSE229705 (RNA-seq) to compare human lung adenocarcinoma tissue with adjacent non-tumor lung tissue.

The datasets are publicly available from NCBI’s Gene Expression Omnibus (GEO).

**GSE75037(microarrary)**

https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE75037 

**GSE 229705(RNA-seq)**

https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE229705

# Conventions

Use R for analyses and tidyverse tools to organize data and summarize results.

# Layout

Keep worksheets in worksheets/, chat records in chat/, and the analysis plan in plan/. Store downloaded GEO files in data/raw/ and analysis notebooks in notebooks/. Save figures in results/figures/ and tables in results/tables/.

# Boundaries

Keep the original GEO files in data/raw/ unchanged and exclude them from all Git commits.

