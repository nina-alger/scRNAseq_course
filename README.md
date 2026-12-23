# Learning single-cell RNA-seq analysis, step by step

I have a background in computational biology and I am teaching myself to analyse single-cell RNA-seq (scRNA-seq) data. This repository is my learning record: what I did, why I did it, and what I understood or got wrong along the way.

It is a work in progress. The commit history is part of the project, because it shows how my understanding builds up.

## What I want to be able to do

- Take a raw count matrix to annotated cell types, and explain the reason for each step.
- Know which choices need judgement (quality control thresholds, number of components, clustering resolution) and test how much they change the result.
- Work in both Seurat (R) and scanpy (Python), and know the strengths and limits of each.
- Estimate cell-type proportions in bulk RNA-seq from a single-cell reference (deconvolution).
- Keep every analysis reproducible, first on a laptop and then on a computing cluster.

## Progress

**Last updated:** 22 December 2026

| Part | Topic | Data | Status |
|---|---|---|---|
| 0 | Working environment and repository | none | :white_check_mark: |
| 1 | Core workflow in Seurat: quality control, normalisation, clustering, marker genes, annotation | PBMC 3k | In progress :hammer_and_wrench: |
| 2 | Same workflow in scanpy, comparison with Seurat, then integration of several samples | PBMC 3k, tumour B-cell atlas | Not started |
| 3 | Deconvolution of bulk RNA-seq | GSE132040, Tabula Muris Senis | Not started |
| 4 | Trajectories, cell–cell communication, regulon inference, first cluster jobs | To be decided | Not started |

### Learning log

Newest entry first.

<details>
  <summary>23 December 2026: Loading data </summary>

- **Did:** : 
    - Load data with the `Read10X()` function (https://satijalab.org/seurat/reference/read10x)
        > Note : "More recent versions of cellranger now also output using the h5 file format, which can be read in using the `Read10X_h5()` function in Seurat."               

- **Learned:** 
    - A 10x experiment captures each cell in a droplet with a barcode. After sequencing, Cell Ranger produces a count matrix:`genes × cells`, each entry = number of UMIs (unique mRNA molecules)
    - The matrix is sparse: most entries are 0. That is normal: scRNA-seq captures only ~5-20% of a cell's mRNAs ("dropouts").
    - Different steps of scRNA-seq analysis : (counts → QC → normalise → HVGs → scale → PCA → kNN/SNN graph → clusters → markers → cell types)
</details>

<details>
  <summary>22 December 2026: setting up</summary>

- **Did:** : 
    - Replaced an old Miniconda installation with Miniforge
    - Set the r/environment.yml and git repo
    - Create the R environment and load the PBMC 3k data
```sh
conda env create -f envs/r/environment.yml   # reads the recipe; the env name comes from `name:` inside (path relative to where you are)  
conda activate scrna-r

# Freeze the exact versions; commit it with the recipe. Re-export each time you change the env.
conda env export --no-builds | grep -v '^prefix:' > envs/r/environment.lock.yml
````                 

- **Learned:** 
    - conda is not only for Python. It can also install R, R packages and the system libraries they need. 
    - An environment is an ordinary folder on my computer, which I can delete and rebuild from a recipe file (`environment.yml`).
    - How to share on github dependencies used with conda for a given project (repo) text, lists, or a code block here.
</details>



## Data

All the data are public. They are not stored in this repository. 

> Note : I am following the seurat vignette core workflow PBMCK 3K guided tutorial (https://satijalab.org/seurat/articles/pbmc3k_tutorial)


| Dataset | What it is | Used for |
|---|---|---|
| [PBMC 3k](https://satijalab.org/seurat/articles/pbmc3k_tutorial) | 2,700 human blood immune cells, from 10x Genomics | Parts 1 and 2 |
| [Tumour B-cell atlas](https://doi.org/10.5281/zenodo.13385122) | scRNA-seq atlas of B cells and plasma cells from many cancer types [1] | Part 2 |
| [GSE132040](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE132040) | Bulk RNA-seq of 17 mouse organs across the lifespan [2] | Part 3 |
| Tabula Muris Senis | Single-cell atlas of mouse ageing, from the same consortium [3] | Part 3, as the reference |

## How I work

- **I study first, then write.** I learn from published tutorials, the references below, and commented examples and explanations made with an AI assistant (Claude). I then write my own version of each step and commit it here.
- **Small commits.** Each commit covers one step, and its message says why I made that choice.
- **Reproducibility.** Each language has its own conda environment, described by a file in this repository. Random seeds are fixed, and raw counts are never overwritten.

## References

**Data**

1. Fitzsimons et al. (2024). A pan-cancer single-cell RNA-seq atlas of intratumoral B cells. *Cancer Cell* 42:1784–1797. [doi:10.1016/j.ccell.2024.09.011](https://doi.org/10.1016/j.ccell.2024.09.011)
2. Schaum et al. (2020). Ageing hallmarks exhibit organ-specific temporal signatures. *Nature* 583:596–602. [doi:10.1038/s41586-020-2499-y](https://doi.org/10.1038/s41586-020-2499-y)
3. Tabula Muris Consortium (2020). A single-cell transcriptomic atlas characterizes ageing tissues in the mouse. *Nature* 583:590–595. [doi:10.1038/s41586-020-2496-1](https://doi.org/10.1038/s41586-020-2496-1)

**Methods**

4. Luecken & Theis (2019). Current best practices in single-cell RNA-seq analysis: a tutorial. *Molecular Systems Biology* 15:e8746. [doi:10.15252/msb.20188746](https://doi.org/10.15252/msb.20188746)
5. Heumos et al. (2023). Best practices for single-cell analysis across modalities. *Nature Reviews Genetics* 24:550–572. [doi:10.1038/s41576-023-00586-w](https://doi.org/10.1038/s41576-023-00586-w)
6. [Seurat PBMC 3k tutorial](https://satijalab.org/seurat/articles/pbmc3k_tutorial), Satija Lab
