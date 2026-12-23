# [PBMC 3k](https://satijalab.org/seurat/articles/pbmc3k_tutorial)
- **What did I download?** : The ***filtered*** count matrix. Cell Ranger, the 10x software, has already turned the sequencing reads into a table of `genes × cells` and *removed* most of the empty droplets.

> Note : **Raw** = all barcodes, mostly empty droplets. **Filtered** = barcodes called as cells with Cell Ranger.

- **Data information** (https://www.10xgenomics.com/datasets/3-k-pbm-cs-from-a-healthy-donor-1-standard-1-1-0) : 
    - Software :  Cell Ranger
    - Subpipeline : cellranger run
    - 10x Instrument(s) : Chromium Controller
    - Species : Human (hg19)
    - Anatomical Entity : Blood
    - Disease State : Healthy
    - Cells or Nuclei : Cells
    - Selected Cell Types : PBMCs
    - Biomaterial Type : Cell Suspension
    - Cell/Nuclei Count : 2,700
    - Donor Count  : 1
    - Samples : 1

```bash
mkdir -p data/pbmc3k

# Download the filtered dataset 
wget -P data/pbmc3k https://cf.10xgenomics.com/samples/cell-exp/1.1.0/pbmc3k/pbmc3k_filtered_gene_bc_matrices.tar.gz

# Open the .tar.gz object 
tar -xzf data/pbmc3k/pbmc3k_filtered_gene_bc_matrices.tar.gz -C data/pbmc3k
``` 