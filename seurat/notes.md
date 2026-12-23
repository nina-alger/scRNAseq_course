Load data with `Read10X()` function and initialize the Seurat object with the raw (non-normalized data) with `CreateSeuratObject()` function.

```R
> pbmc.data <- Read10X(path)
> pbmc <- CreateSeuratObject(counts = pbmc.data, project = "pbmc3k", min.cells = 3, min.features = 200)
> pbmc
An object of class Seurat 
13714 features across 2700 samples within 1 assay 
Active assay: RNA (13714 features, 0 variable features)
1 layer present: counts
```
