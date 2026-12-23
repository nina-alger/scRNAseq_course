Load data with `Read10X()` function and initialize the Seurat object with the raw (non-normalized data) with `CreateSeuratObject()` function.

```R
> pbmc.data <- Read10X(path)
> cat("Raw matrix:", nrow(counts), "genes x", ncol(counts), "cells\n")
Raw matrix: 32738 genes x 2700 cells
> pbmc <- CreateSeuratObject(counts = pbmc.data, project = "pbmc3k", min.cells = 3, min.features = 200)
> cat("After minimal filtering:", nrow(pbmc), "genes x", ncol(pbmc), "cells\n")
After minimal filtering: 13714 genes x 2700 cells
> pbmc
An object of class Seurat 
13714 features across 2700 samples within 1 assay 
Active assay: RNA (13714 features, 0 variable features)
1 layer present: counts
```
**13,714 genes kept after removing genes seen in fewer than 3 cells**