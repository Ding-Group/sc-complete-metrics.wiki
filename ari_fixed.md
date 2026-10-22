# `ari_fixed`

**Module:** `scib.metrics.ari`  
**Import:** `from scib.metrics import ari_fixed`

## Signature

```python
ari_fixed(
    adata,
    label_key,
    cluster_key,
    cluster_function=None,
    embed=None,
    resolution: float = 2.0,
    **kwargs,
) -> float
```

## Description

ARI fixed (ARIF)

Version of ARI where clustering is applied with a very high resolution.
Clusters are then mapped onto labels based on the most prevalent
ground-truth label in the cluster.

## Metric description: ARI fixed

**Abbreviation:** ARIF &nbsp;·&nbsp; **Range:** [−1, 1]

**Inputs**

- Assignments of cells to ground-truth cell-type labels.

The NMI fixed (NMIF) is a variation of the NMI metric where clustering is applied at a very high resolution. In our implementation, we apply Leiden clustering with a resolution of 2.0. The clusters are then mapped to cell-type labels based on majority voting. The NMIF value is the NMI computed between these mapped cell-type labels and the ground truth cell-type labels. The ARIF metric follows the same procedure, except that the ARI metric is used instead of NMI.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `label_key` |  | _required_ | Key in adata.obs containing ground-truth cell labels. |
| `cluster_key` |  | _required_ | name of column to be added to adata.obs during clustering. If the key already exists, it will be overwritten. |
| `cluster_function` |  | `None` | a clustering function that takes an anndata.Anndata object. Default: Leiden clustering |
| `embed` |  | `None` | key of embedding to use only if `adata.uns['neighbors']` is not defined, otherwise will be ignored |
| `resolution` | `float` | `2.0` | Clustering resolution to use. Default: 2.0 |
| `kwargs` |  | _required_ | arguments to pass to clustering function |

## Returns

ARI fixed score

---
[← Back to Home](Home)
