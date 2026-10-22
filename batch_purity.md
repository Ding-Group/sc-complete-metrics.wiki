# `batch_purity`

**Module:** `scib.metrics.purity`  
**Import:** `from scib.metrics import batch_purity`

## Signature

```python
batch_purity(
    adata,
    batch_key,
    cluster_key,
) -> float
```

## Description

Batch purity (BP)

Calculates the cluster purity for batch labels.

## Metric description: Batch purity

**Abbreviation:** BP &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to batch labels.
- Assignments of cells to clusters.

Batch purity measures cluster purity with respect to batch labels instead of cell-type labels. A low purity indicates that no single batch dominates the cluster. Thus, we report the final value as $1 - \mathrm{PURITY}$.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `batch_key` |  | _required_ | Key in `adata.obs` for batch labels. |
| `cluster_key` |  | _required_ | Key in `adata.obs` for cluster assignments. |

## Returns

the batch cluster purity.

---
[← Back to Home](Home)
