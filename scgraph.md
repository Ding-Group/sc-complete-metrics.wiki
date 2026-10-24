# `scgraph`

**Module:** `scib.metrics.sc_graph`  
**Import:** `from scib.metrics import scgraph`

## Signature

```python
scgraph(
    adata,
    batch_key,
    label_key,
    embed,
    method: Literal['default', 'fisher_poisson', 'fisher_multinomial'] = 'default',
    metric: str = 'euclidean',
    trim_rate: float = 0.05,
    thres_batch: int = 100,
    thres_celltype: int = 10,
    pca_comps: int = 10,
) -> tuple[float]
```

## Description

scGraph (SCGRAPH, SCGRAPHP, SCGRAPHM)

The scGraph metric that measures whether distances in the integrated
embedding space reflect distances in unintegrated PCA space. From
Wang et al. 2025 "Limitations of cell embedding metrics assessed 
using drifting islands". We extend the scGraph metric to using Fisher-Rao
distances, SCGRAPHP (Poisson) and SCGRAPHM (Multinomial)

doi:10.1038/s41587-025-02702-z

## Metric description: scGraph

**Abbreviation:** SCGRAPH &nbsp;·&nbsp; **Range:** [−1, 1]

**Inputs**

- Assignments of cells to ground-truth cell-type labels.
- Assignments of cells to batch labels.
- `thres_celltype`: The minimum number of cells required for a cell type to be included in the scGraph computation. Default: 10.
- `thres_batch`: The minimum number of cells required for a batch to be included in the scGraph computation. Default: 100.
- `trim_rate`: The trim parameter for taking the trimmed mean when calculating cell type centroids. Default: 0.05.

scGraph measures the extent to which cell types are embedded in a biologically consistent manner. A high scGraph score indicates that similar cell types are embedded closer together than dissimilar cell types in the integrated embedding (e.g., CD4+ T cells and CD8+ T cells should be closer than CD4+ T cells and B cells).

scGraph first excludes cell types with fewer than `thres_celltype` cells and batches with fewer than `thres_batch` cells. For each batch, scGraph computes a 10-dimensional PCA embedding using 1000 highly variable genes. Then, scGraph computes the pairwise distances between cell type centroids in the PCA embedding. The pairwise cell type distances are averaged across all batches. The averaged pairwise distances are normalized per cell type by dividing by the maximum distance. Let $BC_{t,\cdot} \in \mathbb{R}^{N_T}$ be the normalized average distance from cell type $t$ to every cell type.

In SCGRAPHP and SCGRAPHM, these distances are computed using Fisher-Rao distances, modeling cells
as either independent Poisson distributions (SCGRAPHP) or a multinomial distribution.
The distribution parameters are fit to each pseudobulked cell type, where each cell is an observation for
maximum likelihood estimation.

On the integrated embeddings, pairwise cell type centroid distances are computed. The distances are also normalized per cell type by dividing by the maximum distance. Let $IC_{t,\cdot} \in \mathbb{R}^{N_T}$ be the normalized distance from cell type $t$ to every cell type in the integrated embedding.

The final scGraph metric is the correlation between cell type distances,

$$\mathrm{SCGRAPH} = \frac{1}{N_T} \sum_{t \in T} \mathrm{Corr}(BC_{t,\cdot}, IC_{t,\cdot}),$$

where the correlation can be either the Pearson or Spearman correlation.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object with integrated embedding |
| `batch_key` |  | _required_ | Column in `adata.obs` with batch information |
| `label_key` |  | _required_ | Column in `adata.obs` with cell type information |
| `embed` |  | _required_ | Key in `adata.obsm` with integrated embedding |
| `method` | `Literal['default', 'fisher_poisson', 'fisher_multinomial']` | `'default'` | Which version of SCGRAPH to use |
| `metric` | `str` | `'euclidean'` | Distance metric to use for calculating distances in the integrated embedding. If `method` is default, `metric` also refers to the distance metric in PCA space. `'fisher_poisson'` produces the SCGRAPHP and `'fisher_multinomial'` produces the SCGRAPHM. |
| `trim_rate` | `float` | `0.05` | Trim rate for trimmed mean |
| `thres_batch` | `int` | `100` | Minimum number of cells in a batch for the batch to be included in groundtruth distances |
| `thres_celltype` | `int` | `10` | Minimum number of cells for the cell type to be included in SCGRAPH computation |
| `pca_comps` | `int` | `10` | Number of components to use for PCA in the unintegrated data. |

## Returns

Tuple of scGraph score (Spearman correlation, Pearson correlation, and weighted correlation)

---
[← Back to Home](Home)
