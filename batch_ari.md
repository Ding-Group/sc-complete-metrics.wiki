# `batch_ari`

**Module:** `scib.metrics.batch_ari`  
**Import:** `from scib.metrics import batch_ari`

## Signature

```python
batch_ari(
    adata,
    label_key,
    cluster_key,
) -> float
```

## Description

Batch ARI (BATCHARI)

Computes the adjusted Rand index between clustering assignments 
and batch labels instead of cell type labels. A low ARI indicates 
that batch labels are well mixed across clusters, so the score is 
reported as `1 - ARI`.

## Metric description: Batch ARI

**Abbreviation:** BATCHARI &nbsp;·&nbsp; **Range:** [0, 2]

**Inputs**

- Assignments of cells to batch labels.
- Assignments of cells to clusters.

Batch ARI measures the ARI between clustering assignments and batch labels instead of cell-type labels. A low ARI indicates that batch labels are well-mixed across clusters. Thus, we report the final value as $1 - \mathrm{ARI}$.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object containing the data and annotations. |
| `label_key` |  | _required_ | Key in adata.obs for batch labels. |
| `cluster_key` |  | _required_ | Key in adata.obs for cluster assignments. |

## Returns

One minus the adjusted Rand index. Returns 0.0 if there is only one cluster or one batch.

---
[← Back to Home](Home)
