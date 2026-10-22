# `batch_probing_score`

**Module:** `scib.metrics.batch_probing_score`  
**Import:** `from scib.metrics import batch_probing_score`

## Signature

```python
batch_probing_score(
    adata,
    batch_key,
    embed,
    default_preprocess=False,
    n_jobs=-1,
    n_estimators=100,
    max_depth=10,
    max_iter=100,
) -> float
```

## Description

Batch probing score (PROBE, PROBERF, PROBELR)

Computes BPS-RF and BPS-LR metrics for the given embedding from
Codice et al. 2025 "Probing as a new technique to assess single-cell 
RNA-seq batch correction"

doi:10.1101/2025.05.12.653389

## Metric description: Batch probing score

**Abbreviation:** PROBE, PROBERF, PROBELR &nbsp;·&nbsp; **Range:** [∼ 0, 1]

**Inputs**

- Assignments of cells to ground-truth cell-type labels.
- Assignments of cells to batch labels.
- Random forest hyperparameters, including the number of estimators and the maximum tree depth. Default: 100 estimators with a maximum depth of 10.
- Logistic regression hyperparameters, including the number of iterations for optimization. Default: maximum 100 iterations.
- Number of folds for cross-validation.
- `min_cells`: Minimum number of cells for a cell-type to be included in the computation.

The batch probing score (PROBE) measures the remaining batch signal using logistic regression and random forest classifiers. This metric consists of two components: PROBERF and PROBELR. Both classifiers predict batch labels in a cross-validation setting. The random forest detects whether 'nonlinear batch effects' are still present in the integrated embeddings, while the logistic regression classifier detects whether 'linear batch effects' are still present. Only cell types with at least `min_cells` are used. The PROBERF and PROBELR are the average area under the ROC curve (AUC) score across the random forest cross-validation and logistic regression folds, respectively. The final batch probing score is

$$\mathrm{PROBE} = \mathrm{PROBERF} + \mathrm{PROBELR} - 1.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `batch_key` |  | _required_ | Key in adata.obs containing batch information. |
| `embed` |  | _required_ | Key in adata.obsm containing the embedding. |
| `default_preprocess` |  | `False` | Whether to standardize and truncate the embedding before scoring. |
| `n_jobs` |  | `-1` | Number of parallel jobs for model fitting. |
| `n_estimators` |  | `100` | Number of trees for the random forest classifier. |
| `max_depth` |  | `10` | Maximum depth of the random forest classifier. |
| `max_iter` |  | `100` | Maximum number of iterations for logistic regression. |

## Returns

BPS-RF and BPS-LR scores.

---
[← Back to Home](Home)
