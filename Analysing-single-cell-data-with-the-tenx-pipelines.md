## Overview of workflow

1. QC the raw Fastq files with e.g. Multiqc or the CGAT pipeline_readqc.py
2. Map, quantitate and aggregate data using pipeline_cellranger.py
3. Analyse individual datasets using pipeline_seurat.py
4. Manual alignment of datasets (using e.g. Seurat, Harmony or MNN etc)
5. Analysis of the aligned dataset using pipeline_seurat.py


