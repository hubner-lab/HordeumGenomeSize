# Genome Size Variation in Wild Barley

Analysis code for studying genome size variation and its environmental associations in two wild barley species: *Hordeum spontaneum* and *Hordeum bulbosum*. This repository accompanies a publication in *Molecular Biology and Evolution* (MBE) by the Hubner Lab.

The project investigates how genome size relates to climate, geography, population structure, and transposable element dynamics across natural populations sampled from the Fertile Crescent.

## Citation

> *Citation will be added upon publication.*

<!-- Replace with full citation, e.g.:
Potapenko E, Amar T, ... & Hubner S (2026). Title. Molecular Biology and Evolution, XX(XX), XXXX. https://doi.org/XX.XXXX/xxxxx
-->

## Repository Structure

```
data/
  input/              # Raw and processed input data (genome size, climate, soil, TE, selection scans)

results/
  plots/              # Output figures (SVG)
  tables/             # Output tables (TSV)

scripts/              # R Markdown analysis scripts (see below)
```

## Analysis Scripts

Scripts are numbered in approximate workflow order. Each is a self-contained R Markdown document.

| Script | Description |
|---|---|
| `01_BLUPs_Heritability.Rmd` | BLUP estimation for phenotypic traits (genome size, flowering time) with outlier detection, mixed models, and broad-sense heritability calculation |
| `02_Genome_Size_Analysis.Rmd` | Core analysis pipeline: genome size correlations with climate, soil, and TE content; ecological modeling (lm, lmer, sarlm, GAM with AICc selection); variance partitioning |
| `03_AMOVA.Rmd` | Hierarchical AMOVA for partitioning genetic variance within and among populations using VCF data |
| `04_Mantel_Tests.Rmd` | Mantel and partial Mantel tests for correlations between genetic, environmental, and geographic distance matrices |
| `05_GO_Enrichment.Rmd` | GO term enrichment analysis of candidate genes using clusterProfiler |
| `06_Haplotype_Analysis.Rmd` | Haplotype-phenotype association analysis at genome size QTL using the crosshap package |
| `07_Geographic_Visualization.Rmd` | Geographic visualization of population structure as pie charts on climate raster backgrounds |
| `08_RAiSD_Selection.Rmd` | Visualization of RAiSD selective sweep scores, nucleotide diversity (Pi), and Tajima's D across the genome size QTL region |
| `09_RepeatExplorer2.Rmd` | RepeatExplorer2-based LTR retrotransposon estimation with saturation analysis and cross-validation against dnaPipeTE |
| `10_TE_Divergence.Rmd` | Repeat landscape analysis from RepeatMasker divergence data, comparing LTR and non-LTR element age distributions between species |

## Running the Scripts

Scripts are designed for interactive chunk-by-chunk execution in RStudio. To render a full script:

```r
setwd("scripts/")
rmarkdown::render("02_Genome_Size_Analysis.Rmd")
```

All relative paths are anchored to the `scripts/` directory.

## Dependencies

R (>=4.1) with the following major packages: `tidyverse`, `data.table`, `lme4`, `lmerTest`, `vegan`, `DHARMa`, `ggplot2`, `ggpubr`, `wesanderson`, `vcfR`, `adegenet`, `poppr`, `clusterProfiler`, `crosshap`, `ggrastr`, and ~30 others. See individual scripts for specific imports.

## License

Please refer to the accompanying publication for data usage terms.
