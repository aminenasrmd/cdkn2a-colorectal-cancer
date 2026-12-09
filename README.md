# Cellular sources of CDKN2A in colorectal cancer

[Open the analysis notebook](cdkn2a_scrna_review.ipynb) for the single-cell component of *Lymphocyte and epithelial contributions to CDKN2A expression in colorectal cancer: a single-cell and bulk tissue study*.

The workflow uses [GSE200997](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE200997) to quantify lymphocyte contributions to recovered CDKN2A transcripts and compare epithelial populations using patient-clustered models.

## Running the notebook

Use a fresh Python 3.12 environment with Jupyter, NumPy, pandas, SciPy, statsmodels, scikit-learn, matplotlib, seaborn, anndata, scanpy, leidenalg, igraph, harmonypy 0.0.10, infercnvpy, celltypist and scikit-image. Internet access is required for public inputs and reference models. Run cells in order. Outside Kaggle, SC_DATA and SC_OUT select the download and results directories. The default output directory is `./cdkn2a_scrna_out`. Leave SMOKE unset for a full analysis.

## Version and scope

This review version adds an explicit lymphocyte summary, a post hoc comparison excluding patient 11, double-precision sign-flip testing and replacement of the paired-results CSV on repeated runs. It has not been rerun end to end. The analysis reported in the manuscript used a different matrix loader and bootstrap implementation. Clustering and downstream estimates may vary with the environment. This repository covers the single-cell analysis only. The bulk survival and methylation analyses are separate from this workflow.

No specimen-level data or notebook outputs are distributed here. The [MIT license](LICENSE) covers the code. Source datasets and reference resources retain their own terms.

Copyright (c) 2026 Amin Nasr
