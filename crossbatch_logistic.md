# `crossbatch_logistic`

**Module:** `scib.metrics.crossbatch_logistic`  
**Import:** `from scib.metrics import crossbatch_logistic`

## Signature

```python
crossbatch_logistic(
    adata,
    batch_key: str,
    label_key: str,
    embed: str,
    max_iter: int = 1000,
) -> float
```

## Description

Cross-batch logistic regression (BLOGREG)

Measures the ability of a logistic regression classifier to predict cell type labels of cells from one batch
using cells from all other batches. For each batch, a classifier is trained on the cells from all other
batches and evaluated on the held-out batch. If the integration does not remove batch effects, the held-out
cells may be out-of-distribution relative to the training data and the accuracy will be low.

## Metric description: Cross-batch logistic regression

**Abbreviation:** BLOGREG &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to ground-truth cell-type labels.
- Assignments of cells to batch labels.

The cross-batch logistic regression metric measures the ability of a logistic regression classifier to predict cell-type labels of cells from one batch using cells from all other batches. If the integration does not remove batch effects, then the linear logistic regression classifier may perform poorly because the cells in the held-out batch may be out-of-distribution relative to the training data. For each batch, we train a logistic regression classifier to predict the cell types of the held-out batch, using cells from all other batches. The final BLOGREG score is the mean classification accuracy across all batches.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object containing the data and annotations. |
| `batch_key` | `str` | _required_ | Key in adata.obs for batch labels. |
| `label_key` | `str` | _required_ | Key in adata.obs for true cell type labels. |
| `embed` | `str` | _required_ | Key in adata.obsm for the integrated embedding. |
| `max_iter` | `int` | `1000` | Maximum number of iterations for the logistic regression solver. |

## Returns

Mean classification accuracy across held-out batches.

---
[← Back to Home](Home)
