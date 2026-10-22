# `crossfold_logistic`

**Module:** `scib.metrics.crossfold_logistic`  
**Import:** `from scib.metrics import crossfold_logistic`

## Signature

```python
crossfold_logistic(
    adata,
    label_key,
    embed,
    n_splits=5,
    max_iter=1000,
    random_state=0,
) -> float
```

## Description

Cross-batch logistic regression (FLOGREG)

Measures the ability of a logistic regression classifier to predict cell type labels of cells
from a held-out fold from the remaining folds.

## Metric description: Cross-fold logistic regression

**Abbreviation:** FLOGREG &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to ground-truth cell-type labels.
- `n_splits`: Number of splits for k-fold cross-validation.

Cross-fold logistic regression measures whether a logistic regression classifier can successfully predict cell types in a k-fold cross-validation setting. An integrated embedding with good bioconservation should allow the classifier to accurately predict cell types. For each fold, we train a logistic regression classifier to predict the cell types of the held-out cells. The final FLOGREG score is the mean classification accuracy across all folds.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object |
| `label_key` |  | _required_ | Column in `adata.obs` with groundtruth cell type labels |
| `embed` |  | _required_ | Key in `adata.obsm` with integrated embedding |
| `n_splits` |  | `5` | Number of StratifiedKFold splits |
| `max_iter` |  | `1000` | Maximum number of iterations during fitting logistic regression |
| `random_state` |  | `0` | RNG seed for splitting |

## Returns

Mean classification accuracy across folds

---
[← Back to Home](Home)
