# `purity`

**Module:** `scib.metrics.purity`  
**Import:** `from scib.metrics import purity`

## Signature

```python
purity(
    adata,
    label_key,
    cluster_key,
) -> float
```

## Description

Purity (PURITY)

Calculates the cluster purity score for cell type.

## Metric description: Purity

**Abbreviation:** PURITY &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to clusters.
- Assignments of cells to ground-truth cell-type labels.

The purity measures the extent to which a cluster represents only one cell-type label. A high purity indicates that each cluster is composed of cells belonging to a single cell type, although multiple clusters may represent the same cell type. This metric is equivalent to clustering accuracy. The purity is calculated as

$$\mathrm{PURITY} = \frac{1}{N_C} \sum_{i=1}^{N_K} \max(A_{i,:}).$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `label_key` |  | _required_ | Key in `adata.obs` for groundtruth cell type labels. |
| `cluster_key` |  | _required_ | Key in `adata.obs` for cluster assignments. |

## Returns

The cell type cluster purity.

---
[← Back to Home](Home)
