# `f1_score_macro`

**Module:** `scib.metrics.f1_score`  
**Import:** `from scib.metrics import f1_score_macro`

## Signature

```python
f1_score_macro(
    adata,
    label_key,
    cluster_key,
) -> float
```

## Description

Clustering F1 (F1)

Computes the macro-averaged F1 score between clustering assignments and true labels.
Each cluster is first mapped to the most frequent true label among its cells (majority voting), and the F1
score is then computed between the true labels and the mapped labels, averaged over labels with equal weight.

## Metric description: Clustering F1

**Abbreviation:** F1 &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to clusters.
- Assignments of cells to ground-truth cell-type labels.

The F1 score measures the quality of the clustering in predicting ground truth cell-type labels. First, the cluster labels are mapped to cell type labels by majority voting. Then, we compute the number of true positives (TP), false positives (FP), and false negatives (FN) between the ground truth cell labels and the mapped cell type labels obtained from the clustering. The F1 score is given by

$$F1 = \frac{2 \cdot TP}{2 \cdot TP + FP + FN}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object containing the data and annotations. |
| `label_key` |  | _required_ | Key in adata.obs for true cell type labels. |
| `cluster_key` |  | _required_ | Key in adata.obs for cluster assignments. |

## Returns

Macro-averaged F1 score.

---
[← Back to Home](Home)
