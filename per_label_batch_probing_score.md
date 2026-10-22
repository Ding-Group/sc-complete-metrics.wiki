# `per_label_batch_probing_score`

**Module:** `scib.metrics.batch_probing_score`  
**Import:** `from scib.metrics import per_label_batch_probing_score`

## Signature

```python
per_label_batch_probing_score(
    adata,
    label_key,
    batch_key,
    embed,
    weighted: bool = True,
    min_cells: int = 100,
    default_preprocess: bool = False,
    n_jobs=-1,
    n_estimators=100,
    max_depth=10,
    max_iter=100,
)
```

## Description

Batch probing score per cell type (CPROBE, CPROBERF, CPROBELR)

Computes the batch probing score for each cell type that has
at least `min_cells`. Batch probing scores are averaged across
cell types.

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `label_key` |  | _required_ | Key in adata.obs containing cell type information. |
| `batch_key` |  | _required_ | Key in adata.obs containing batch information. |
| `embed` |  | _required_ | Key in adata.obsm containing the embedding. |
| `weighted` | `bool` | `True` | Whether to return a weighted average across cell types or uniform average. |
| `min_cells` | `int` | `100` | Number of minimum cells in a cell type to compute batch probing score. |
| `default_preprocess` | `bool` | `False` | Whether to standardize and truncate the embedding before scoring. |
| `n_jobs` |  | `-1` | Number of parallel jobs for model fitting. |
| `n_estimators` |  | `100` | Number of trees for the random forest classifier. |
| `max_depth` |  | `10` | Maximum depth of the random forest classifier. |
| `max_iter` |  | `100` | Maximum number of iterations for logistic regression. |

## Returns

BPS-RF and BPS-LR scores.

---
[← Back to Home](Home)
