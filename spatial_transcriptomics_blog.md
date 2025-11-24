# A Practical Introduction to Spatial Transcriptomics: From Data to Insight

Spatial transcriptomics is transforming how we understand tissue
organization, cell--cell communication, and disease microenvironments by
preserving the spatial location of each transcript.

## Why Spatial Transcriptomics Matters

Traditional scRNA-seq loses spatial context. Spatial transcriptomics
helps answer questions such as: - Where immune cells reside in a tumor\
- How CAFs interact with cancer cells\
- How spatial niches relate to treatment response

## Loading Spatial Data in Python

``` python
import scanpy as sc

adata = sc.read_h5ad("sample_spatial_data.h5ad")
print(adata)
```

## Basic QC

``` python
sc.pp.calculate_qc_metrics(adata, inplace=True)
```

## Spatial Plot

``` python
sc.pl.spatial(adata, color="n_genes_by_counts", spot_size=50)
```

## Clustering Workflow

``` python
sc.pp.normalize_total(adata)
sc.pp.log1p(adata)
sc.pp.highly_variable_genes(adata, n_top_genes=2000)
adata = adata[:, adata.var["highly_variable"]]

sc.pp.scale(adata)
sc.tl.pca(adata)
sc.pp.neighbors(adata)
sc.tl.leiden(adata)
sc.tl.umap(adata)

sc.pl.umap(adata, color="leiden")
```

## Next Steps

You can extend this workflow to cell--cell communication, spatial
autocorrelation, and region-specific DGE.
