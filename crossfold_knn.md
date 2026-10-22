# `crossfold_knn`

**Module:** `scib.metrics.crossfold_knn`  
**Import:** `from scib.metrics import crossfold_knn`

## Signature

```python
crossfold_knn(
    adata,
    label_key,
    embed,
    n_splits: int = 5,
    n_neighbors: int = 21,
    metric: str = 'euclidean',
    random_state=0,
) -> float
```

## Description

Cross-fold k-nearest neighbor classification (FKNN)

Measures the ability of a KNN classifier to predict cell type labels of cells
from a held-out fold from the remaining folds.

## Metric description: Cross-fold KNN

**Abbreviation:** FKNN &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to ground-truth cell-type labels.
- `n_splits`: Number of splits for k-fold cross-validation. Default: 5.
- `n_neighbors`: Number of neighbors for KNN classifiers. Default: 21.

Cross-fold KNN measures whether a KNN classifier can successfully predict cell types in a k-fold cross-validation setting. An integrated embedding with good bioconservation should allow the classifier to accurately predict cell types. For each fold, we train a KNN classifier with the number of neighbors set to `n_neighbors`. The final FKNN score is the mean classification accuracy across all folds.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object |
| `label_key` |  | _required_ | Column in `adata.obs` with cell type information |
| `embed` |  | _required_ | Key in `adata.obsm` with the integrated embedding |
| `n_splits` | `int` | `5` | Number of folds |
| `n_neighbors` | `int` | `21` | Number of nearest neighbors to use |
| `metric` | `str` | `'euclidean'` | Distance metric for nearest neighbor computation |
| `random_state` |  | `0` | RNG seed for splitting |

## Returns

Mean cross-fold KNN classification accuracy.

---
[← Back to Home](Home)
