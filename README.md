# Epor-cDC1-bulkRNAseq
Bulk RNA-seq Analysis Codes for Erythropoietin receptor on cDC1s dictates immune tolerance

This repository holds codes in the Jupyter notebook files and data in the zip file for reproducing this research. 

# System requirements:
Common Linux or Windows OS with R language and Jupyter notebook installed

# Versions of packages/software used
For scRNA-seq analysis, 
- CellRanger (V7.0.0) was used to map sequencing reads to reference genomes and produce UMI-count matrices.
- Seurat (V5.0.1) and speckle (V0.99.7) were used for scRNA-seq data analysis. 
- ggplot2 (V3.5.1) and reshape2 (V1.4.4) were used for statistical analysis figure making.
- ComplexHeatmap (V2.14.0) was used for heatmap visualization. 
- viridis (V0.6.5), viridisLite (V0.4.2), and RColorBrewer (V1.1.3) were used generate color palettes for visualization.

For bulk RNA-seq data analysis, 
- Trimmomatic (V0.36) was used for raw read quality control and trimming. 
- Hisat2 (V2.1.0) was used to align the clean reads to the mouse reference genome GRCm38. 
- Mapped reads were processed using SAMtools (V1.16.1) and quantified at gene-level using featureCounts (V2.0.3). 
- The downstream differentially expressed gene analysis was performed using DESeq2 (V1.46.0).
- ClusterProfiler (V4.14.6) and GSEA (V3.0) were used for gene set enrichment analysis,

# Non-standard hardware
None

# Installation guide
All scripts. No installation needed. The users only needs to install R and Jupyter to run these codes.

# Demo and instructions for use
Step-by-step instructions were provided with in the jupyter notebook ipynb files.
Expected running time: several minutes on a normal desktop computer

# License
CC-BY-4.0
