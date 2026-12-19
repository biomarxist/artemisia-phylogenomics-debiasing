# Phylogenomic and Human-Genetic De-Biasing of Network Pharmacology in *Artemisia*

[![Affiliation](https://shields.io)]()
[![Python](https://shields.io)]()
[![License: MIT](https://shields.io)](LICENSE)

## Overview
Standard *in silico* network pharmacology pipelines suffer from severe database and literature bias—frequently predicting ubiquitous phytochemicals (e.g., widespread flavonoids) and over-studied human hub genes (*TP53*, *TNF*, *AKT1*) regardless of biological specificity.

This repository implements a **reproducible computational framework** developed within the **Meharry Center for Intelligent Biosystems and Quantum Science (MeBiQS)** and the **Department of Biomedical Data Science (Meharry Medical College)** to isolate clade-specific therapeutic mechanisms in the medicinal genus *Artemisia* L.:

1. **Phylogenomic Subtraction (`MSBD 501`):** Maximum-likelihood chloroplast phylogenomics (`MAFFT` + `IQ-TREE 2`) paired with curated natural-product profiles (`LOTUS` / `Wikidata`) to separate conserved botanical background chemistry from lineage-specific sesquiterpene lactones.
2. **Target Prediction & Bias Quantification (`MSBD 501`):** Mapping curated metabolites to human protein targets (`ChEMBL REST API`) and applying a *Phylogenetic Specificity Score* and Fisher’s exact test against non-medicinal sister taxa to eliminate ubiquitous flavonoid overlap.
3. **Structural Selectivity & Human Precision Medicine (`MSBD 502` & `MSBD 535`):** Retrieving 3D protein models (`AlphaFold DB`) for top de-biased targets (`MAOA`, `CYP1A1`, `CYP1A2`, `CYP1B1`, `GLI2`) and integrating causal human disease genetics (`Open Targets`) with population variant constraint metrics (`gnomAD`).

## Repository Structure
    artemisia-phylogenomics-debiasing/
    ├── notebooks/
    │   ├── 01_artemisia_debiasing_pipeline.ipynb       # NCBI plastomes, LOTUS-Wikidata metabolites, & Open Targets benchmark
    │   ├── 02_chembl_targets_and_bias_plot.ipynb       # ChEMBL human target mapping, specificity scoring, & Figure 2
    │   ├── 03_alphafold_and_gnomad_precision_med.ipynb # AlphaFold 3D structures, Open Targets diseases, gnomAD constraint, & Figure 4
    │   └── 04_chloroplast_phylogeny_and_fig1.ipynb     # MAFFT + IQ-TREE 2 chloroplast phylogeny & Figure 1 chemical heatmap
    ├── LICENSE
    └── README.md

## Author & Citation
**Gena R. Mathews, MS**  
