# `cilisi`

**Module:** `scib.metrics.cilisi`  
**Import:** `from scib.metrics import cilisi`

## Signature

```python
cilisi(
    adata,
    batch_key,
    label_key,
    embed=None,
    k0: int = 90,
    metric: str = 'euclidean',
    subsample=None,
    scale: bool = True,
    n_cores: int = 1,
    verbose: bool = False,
    return_all: bool = False,
) -> float
```

## Description

Average iLISI per cell type (CILISI)

## Metric description: Cell type aware iLISI

**Abbreviation:** CILISI &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignment of cells to ground-truth cell-type labels.
- Assignment of cells to batch labels.

The cell type aware iLISI (CILISI) is a variation of ILISI in which the ILISI is computed independently for each cell type. Unlike ILISI, CILISI reduces the effect of merging cells from multiple cell types and batches when assessing batch mixing. The final CILISI score is calculated as the average of the ILISI scores across cell types.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `batch_key` |  | _required_ | Key in adata.obs containing batch information. |
| `label_key` |  | _required_ | Key in adata.obs containing cell type information. |
| `embed` |  | `None` | Key in adata.obsm containing the embedding. |
| `k0` | `int` | `90` | Number of nearest neighbors for iLISI computation. |
| `metric` | `str` | `'euclidean'` | Distance metric for nearest neighbor computation. |
| `subsample` |  | `None` | Percentage of observations used for LISI subsampling. |
| `scale` | `bool` | `True` | Whether to scale the score between 0 and 1. |
| `n_cores` | `int` | `1` | Number of cores used for LISI computation. |
| `verbose` | `bool` | `False` | Whether to print progress messages. |
| `return_all` | `bool` | `False` | Whether to return scores for all cell types. |

## Returns

Mean CiLISI score, or scores for all cell types if return_all is True.

---
[← Back to Home](Home)
