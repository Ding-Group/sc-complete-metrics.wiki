# `crossbatch_knn`

**Module:** `scib.metrics.crossbatch_knn`  
**Import:** `from scib.metrics import crossbatch_knn`

## Signature

```python
crossbatch_knn(
    adata,
    batch_key,
    label_key,
    embed,
    n_neighbors: int = 21,
    metric: str = 'euclidean',
) -> float
```

## Description

Cross-batch KNN classifier (BKNN)

Train classifier on all but one batch, test on the held out one.
Returns average accuracy over all batch pairs.

## Metric description: Cross-batch KNN

**Abbreviation:** BKNN &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to ground-truth cell-type labels.
- Assignments of cells to batch labels.
- `n_neighbors`: Number of neighbors for k-nearest neighbor classifiers. Default: 21.

The cross-batch KNN metric measures the ability of a k-nearest neighbors classifier to predict cell-type labels of cells from one batch using cells from all other batches. If the integration does not remove batch effects, then the classifier may perform poorly because cells of the cell type likely remain separated across batches in the integrated embedding. For each batch, we train a k-nearest neighbor classifier using cells from all other batches and evaluate its performance on cells from the held-out batch, with $k = \text{n\_neighbors}$. The final BKNN score is the mean classification accuracy across all batches.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object |
| `batch_key` |  | _required_ | Column in `adata.obs` with batch information |
| `label_key` |  | _required_ | Column in `adata.obs` with cell type information |
| `embed` |  | _required_ | Key in `adata.obsm` with the integrated embedding |
| `n_neighbors` | `int` | `21` | Number of nearest neighbors to use |
| `metric` | `str` | `'euclidean'` | Distance metric for nearest neighbor computation |

## Returns

Mean cross-batch KNN label classification accuracy

---
[← Back to Home](Home)
