# MicrogliaMorphologyR pipeline — Minocycline paper (Pain journal resubmission)

This repository contains an R pipeline to process MicrogliaMorphology outputs (FracLac + SkeletonResults), perform PCA-based clustering, compute cluster percentages, and generate publication-ready figures for the Minocycline manuscript.

## Contents
- `MicrogliaMorphologyR_Minocycline_Pain.R` — main analysis pipeline (figures + stats)
- `outputs/` — figures exported by the script (created automatically)

## Requirements
- R (>= 4.2 recommended)
- Rtools (Windows) if installing from GitHub
- Fiji/ImageJ for upstream image processing (MicrogliaMorphology)

## Installation (run once)
```r
install.packages(c(
  "devtools","dplyr","tidyr","ggplot2","tibble","stringr",
  "ggpubr","rstatix","mixOmics","effsize","factoextra"
))

devtools::install_github("ciernialab/MicrogliaMorphologyR")
```


## Input data

The pipeline expects the following MicrogliaMorphology outputs:

FracLac directory
Example: .../FracLac/<timestamp>/

SkeletonResults directory
Example: .../SkeletonResults/

Areas.csv (optional; only needed for cell density)
Example: .../Areas.csv

Image names must follow the metadata format used in the script:
ID_Sex_Genotype_Treatment_Level_Antibody

## How to run

Open MicrogliaMorphologyR_Minocycline_Pain.R

Edit the paths at the top:

fraclac.dir

skeleton.dir

AreasPath

Run the script from top to bottom.

## Output figures (examples) 

PCA plots

K-means cluster visualization in PC space

Cluster percentage plots (SS only; stratified by sex and treatment)

Effect size visualization (Cliff’s delta forest plot)

All figures can be saved to outputs/ via ggsave() calls in the final section.

## Reproducibility

The script sets a random seed (set.seed(1)) to make clustering reproducible.

For exact reproducibility across machines, include session info:

sessionInfo()

## Notes

The main manuscript uses hard k-means clustering (k=4).
Fuzzy clustering code is intentionally omitted to avoid confusion.

Statistical tests use Wilcoxon tests with BH/FDR correction, and Cliff’s delta effect sizes.

## Article 
Juanna M. John, Zulmary Manjarres, Nurfatihah I. Zulkifly, Ashley N. Plumb, McKenna L. Pratt, Katelyn E. Sadler. Male-specific analgesic effects of minocycline in sickle cell disease are mediated by microglia and the microbiome. bioRxiv [Preprint].: bioRxiv 2025.08.26.672427; doi: https://doi.org/10.1101/2025.08.26.672427
