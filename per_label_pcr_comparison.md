# `per_label_pcr_comparison`

**Module:** `scib.metrics.pcr`  
**Import:** `from scib.metrics import per_label_pcr_comparison`

## Signature

```python
per_label_pcr_comparison(
    adata_pre,
    adata_post,
    label_key: str,
    batch_key: str,
    embed=None,
    min_cells: int = 100,
    n_comps: int = 50,
    linreg_method: str = 'numpy',
    recompute_pca: bool = False,
    scale: bool = True,
    verbose: bool = False,
    n_threads: int = 1,
    weighted: bool = True,
) -> float
```

## Description

Per-cell type PCR (CPCR)

Principal component regression averaged across cell types
This presumes that you are computing PCR for batch correction.

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata_pre` |  | _required_ | anndata object before integration |
| `adata_post` |  | _required_ | anndata object after integration |
| `label_key` | `str` | _required_ | Key in `adata_post.obs` with cell type labels |
| `batch_key` | `str` | _required_ | Key in `adata_post.obs` with batch labels |
| `embed` |  | `None` | Key in `adata.obsm` with integrated embedding |
| `min_cells` | `int` | `100` | Minimum number of cells in a cell type to calculate the PCR |
| `n_comps` | `int` | `50` | Number of principal components to compute |
| `linreg_method` | `str` | `'numpy'` | Method for linear regression, either 'sklearn' or 'numpy' |
| `recompute_pca` | `bool` | `False` | Whether to recompute PCA with default settings |
| `scale` | `bool` | `True` | If True, scale score between 0 and 1 (default) |
| `verbose` | `bool` | `False` |  |
| `n_threads` | `int` | `1` |  |
| `weighted` | `bool` | `True` | Whether to return a weighted average across cell types or uniform average |

## Returns

 Difference of variance contribution of PCR (scaled between 0 and 1 by default)

---
[← Back to Home](Home)
