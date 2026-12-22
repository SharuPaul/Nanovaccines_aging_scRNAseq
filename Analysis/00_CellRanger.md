# CellRanger

Reference: refdata-gex-GRCm39-2024-A

```bash
cellranger count --id mouse1 --transcriptome refdata-gex-GRCm39-2024-A/  --create-bam false --fastqs data/ --sample 1 --localmem=200
```

Use the output of the cellranger pipeline for downstream analysis with Seurat in R.
