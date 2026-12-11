# Cell-type composition in autoimmune gastritis (GSE350856)

B636 final project. A single-cell RNA-seq analysis of gastric corpus biopsies from 15 patients with autoimmune gastritis (AIG).

**Objectives**
1. Identify the major epithelial, immune and stromal cell types in the AIG corpus.
2. Describe how epithelial and immune cell proportions vary across the 15 patients.

**Data:** public on GEO, [GSE350856](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE350856). Gene-expression data of the 15 AIG samples, starting from the Cell Ranger filtered matrices.

**Methods:** QC filtering → doublet removal (scDblFinder) → normalisation and PCA → Harmony integration → Leiden clustering → compartment-first annotation (following Tao et al., 2026).

**Software:** R 4.4.3, Seurat 5.5.1, harmony 2.0.5, scDblFinder 1.23.4, leidenbase.

## How to view the results and code

GitHub does not display HTML files, so to view the notebook:

1. Click **`scripts_and_results.html`**, then click the **Download raw file** button (top right).
2. Open the downloaded file in any web browser.
3. Code is hidden by default. Click **Show** above any figure or table to see the code that made it, or use the **Code ▾** button at the top right → **Show All Code** to expand everything.

## Repository contents

| File | Description |
|---|---|
| `scripts_and_results.html` | Analysis notebook with all code, figures and tables |
| `README.md` | This file |

## Notes

To re-run the scripts, change `path/to/project` at the top of each script to your own project folder.
