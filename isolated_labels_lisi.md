# `isolated_labels_lisi`

**Module:** `scib.metrics.isolated_labels`  
**Import:** `from scib.metrics import isolated_labels_lisi`

## Signature

```python
isolated_labels_lisi(
    adata,
    label_key,
    batch_key,
    embed,
    iso_threshold=None,
    verbose=True,
) -> float
```

## Description

Isolated label score LISI (ISOLISI)

Score how well isolated labels are separated from other labels using the cell-type LISI
(`~scib.metrics.clisi_graph`).

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `label_key` |  | _required_ | Key in `adata.obs` for cell type labels. |
| `batch_key` |  | _required_ | Key in `adata.obs` for batch labels. |
| `embed` |  | _required_ | Key in `adata.obsm` with an integrated embedding. |
| `iso_threshold` |  | `None` | Maximum number of batches per label for the label to be considered as isolated. If `None`, use the minimum number of batches that any label is present in. |
| `verbose` |  | `True` | Whether to print the isolated labels. |

## Returns

Mean of the scaled cLISI scores over all isolated labels

---
[← Back to Home](Home)
