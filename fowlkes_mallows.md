# `fowlkes_mallows`

**Module:** `scib.metrics.fowlkes_mallows`  
**Import:** `from scib.metrics import fowlkes_mallows`

## Signature

```python
fowlkes_mallows(
    adata,
    label_key,
    cluster_key,
) -> float
```

## Description

Fowlkes-Mallows score (FMI)

Computes the Fowlkes-Mallows score between the groundtruth
cell type labels and the cluster assignments.

## Metric description: Fowlkes-Mallows index

**Abbreviation:** FMI &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to clusters.
- Assignments of cells to ground-truth cell-type labels.

The Fowlkes-Mallows index (FMI) measures the similarity between the clustering and the ground truth cell type labels. Like the ARI, the FMI considers all pairs of cells $(c_1, c_2)$. If $c_1$ and $c_2$ belong to the same cluster and have the same cell type, this pair is a true positive (TP). If $c_1$ and $c_2$ belong to the same cluster but have different cell types, this pair is a false positive (FP). If $c_1$ and $c_2$ belong to different clusters but have the same cell type, this pair is a false negative (FN). The FMI is calculated as the geometric mean between precision and recall,

$$\mathrm{FMI} = \sqrt{\frac{TP}{TP + FP} \cdot \frac{TP}{TP + FN}}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `label_key` |  | _required_ | Key in adata.obs containing cell type information. |
| `cluster_key` |  | _required_ | Key in adata.obs containing cluster information. |

## Returns

Fowlkes-Mallows score.

---
[← Back to Home](Home)
