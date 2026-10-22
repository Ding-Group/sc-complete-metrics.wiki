# `agreement`

**Module:** `scib.metrics.agreement`  
**Import:** `from scib.metrics import agreement`

## Signature

```python
agreement(
    adata_pre,
    adata_post,
    batch_key,
    label_key,
    embed,
    n_comps: int = 50,
    n_neighbors: int = 15,
    metric: str = 'euclidean',
) -> float
```

## Description

Agreement score (AGREE)

Computes the agreement score from Welch et al. "Single-cell multi-omic
integration compares and contrasts features of brain cell identity".

doi:10.1016/j.cell.2019.05.006

## Metric description: Agreement

**Abbreviation:** AGREE &nbsp;·&nbsp; **Range:** [0, 1]

**Parameters**

- Assignments of cells to ground-truth cell-type labels.
- Assignments of cells to batch labels.
- `n_pcs`: Number of principal components to compute for each batch. Default: 50.
- `k`: the size of each cell's neighborhood within its own batch. Default: 50.

The agreement metric also assesses whether local structures in individual batches are preserved in the integrated data. Unlike RKNN, agreement uses the Jaccard index when determining the overlap between individual batch neighborhoods and the integrated neighborhoods. For cell $c$, AGREE computes a `n_pcs`-dimensional PCA embedding. Let these batch-specific neighbors be denoted by $\mathcal{N}_c^k$. The agreement is calculated as:

$$\mathrm{AGREE} = \frac{1}{N_C} \sum_{c \in C} \frac{|S_c^k \cap \mathcal{N}_c^k|}{|S_c^k \cup \mathcal{N}_c^k|}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata_pre` |  | _required_ | AnnData object without integration |
| `adata_post` |  | _required_ | AnnData object with integrated embedding |
| `batch_key` |  | _required_ | Column in adata_pre.obs with batch information |
| `label_key` |  | _required_ | Column in adata.obs with ground truth labels |
| `embed` |  | _required_ | Key in adata_post.obsm with integrated embedding |
| `n_comps` | `int` | `50` | Number of components to use for PCA |
| `n_neighbors` | `int` | `15` | Number of neighbors to consider |
| `metric` | `str` | `'euclidean'` | Distance metric for nearest neighbor computation |

## Returns

Agreement score

---
[← Back to Home](Home)
