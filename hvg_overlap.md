# `hvg_overlap`

**Module:** `scib.metrics.highly_variable_genes`  
**Import:** `from scib.metrics import hvg_overlap`

## Signature

```python
hvg_overlap(
    adata_pre,
    adata_post,
    batch_key,
    n_hvg=500,
    verbose=False,
)
```

## Description

Highly variable gene overlap metric.

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata_pre` |  | _required_ | AnnData object before integration. |
| `adata_post` |  | _required_ | AnnData object after integration. |
| `batch_key` |  | _required_ | Key in adata.obs containing batch information. |
| `n_hvg` |  | `500` | Number of highly variable genes to compute per batch. |
| `verbose` |  | `False` | Whether to print progress messages. |

## Returns

Mean highly variable gene overlap across batches.

---
[← Back to Home](Home)
