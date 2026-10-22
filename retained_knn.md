# `retained_knn`

**Module:** `scib.metrics.retained_knn`  
**Import:** `from scib.metrics import retained_knn`

## Signature

```python
retained_knn(
    adata_pre,
    adata_post,
    batch_key,
    embed_post,
    n_neighbors: int = 50,
    metric: str = 'euclidean',
) -> float
```

## Description

Retained nearest neighbors (RKNN)

Computes the proportion of nearest neighbors in the unintegrated
data that are kept in the integrated data. From Mandric et al., 2020.
"BATMAN: fast and accurate integration of single-cell RNA-seq datasets 
via minimum-weight matching"

doi:10.1016/j.isci.2020.101185

## Metric description: Retained KNN

**Abbreviation:** RKNN &nbsp;·&nbsp; **Range:** [0, 1]

**Parameters**

- Assignments of cells to ground-truth cell-type labels.
- Assignments of cells to batch labels.
- `n_pcs`: Number of principal components to compute for each batch. Default: 30.
- `k`: the size of each cell's neighborhood within its own batch. Default: 50.

The retained KNN metric assesses whether local structures in individual batches are preserved in the integrated data. For each cell $c$, we compute its k-nearest neighbors within its own batch using a `n_pcs`-dimensional PCA embedding. Let these batch-specific neighbors be denoted by $\mathcal{N}_c^k$. In the integrated embedding, we compute the percentage of nearest neighbors that overlap with the batch-specific neighbors. The retained KNN is calculated as:

$$\mathrm{RKNN} = \frac{1}{N_C} \sum_{c \in C} \frac{|S_c^k \cap \mathcal{N}_c^k|}{k}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata_pre` |  | _required_ | Pre-integration AnnData. |
| `adata_post` |  | _required_ | Post-integration AnnData. |
| `batch_key` |  | _required_ | Key in both AnnData .obs with batch information |
| `embed_post` |  | _required_ | Post-integration embedding key in adata_post.obsm. |
| `n_neighbors` | `int` | `50` | Number of nearest neighbors to consider. |
| `metric` | `str` | `'euclidean'` | Distance metric for nearest neighbor computation. |

## Returns

The retained KNN score

---
[← Back to Home](Home)
