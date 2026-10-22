# `lisi_graph`

**Module:** `scib.metrics.lisi`  
**Import:** `from scib.metrics import lisi_graph`

## Signature

```python
lisi_graph(
    adata,
    batch_key,
    label_key,
    **kwargs,
)
```

## Description

cLISI and iLISI scores

This is a reimplementation of the LISI (Local Inverse Simpson’s Index) metrics
https://doi.org/10.1038/s41592-019-0619-0

see `~scib.metrics.clisi_graph` and `~scib.metrics.ilisi_graph`

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | adata object to calculate on |
| `batch_key` |  | _required_ | batch column name in `adata.obs` |
| `label_key` |  | _required_ | label column name in `adata.obs` |
| `kwargs` |  | _required_ |  |

## Returns

Overall cLISI and iLISI scores

## Notes and examples

:params \**kwargs: arguments to be passed to `~scib.metrics.clisi_graph` and `~scib.metrics.ilisi_graph`

---
[← Back to Home](Home)
