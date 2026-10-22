# `jaccard_index`

**Module:** `scib.metrics.jaccard`  
**Import:** `from scib.metrics import jaccard_index`

## Signature

```python
jaccard_index(
    adata,
    label_key,
    cluster_key,
) -> float
```

## Description

Jaccard index (JACC)

Computes the micro-averaged Jaccard index between clustering assignments and true labels.
Each cluster is first mapped to the most frequent true label among its cells (majority voting), and the
Jaccard index `TP / (TP + FP + FN)` is then computed between the true labels and the mapped labels.

## Metric description: Jaccard index

**Abbreviation:** JACC &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to clusters.
- Assignments of cells to ground-truth cell-type labels.

The Jaccard index measures the overlap between a clustering and ground truth cell-type labels. First, the cluster labels are mapped to cell type labels by majority voting. Then, we compute the number of true positives (TP), false positives (FP), and false negatives (FN) between the ground truth cell labels and the mapped cell type labels obtained from the clustering. The Jaccard index is given by

$$\mathrm{JACC} = \frac{TP}{TP + FP + FN}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `label_key` |  | _required_ | Key in `adata.obs` for groundtruth cell type labels. |
| `cluster_key` |  | _required_ | Key in `adata.obs` for cluster assignments. |

## Returns

Micro-averaged Jaccard index.

---
[← Back to Home](Home)
