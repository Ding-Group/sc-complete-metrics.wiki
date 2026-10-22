# `matthews_corrcoef`

**Module:** `scib.metrics.matthews_corrcoef`  
**Import:** `from scib.metrics import matthews_corrcoef`

## Signature

```python
matthews_corrcoef(
    adata,
    label_key,
    cluster_key,
) -> float
```

## Description

Matthews correlation coefficient

Compute the Matthews correlation coefficient (MCC) between predicted clusters and true labels.

## Metric description: Matthews correlation coefficient

**Abbreviation:** MCC &nbsp;·&nbsp; **Range:** [−1, 1]

**Inputs**

- Assignments of cells to clusters.
- Assignments of cells to ground-truth cell-type labels.

The Matthews correlation coefficient (MCC) measures the quality of the clustering as a prediction of cell types. First, the cluster labels are mapped to cell type labels by majority voting. Let $N_t$ be the number of cells of type $t$. Let $P_t$ be the number of cells predicted to be of type $t$ by the clustering. Let $c$ be the number of correct predictions. The MCC is calculated as:

$$\mathrm{MCC} = \frac{c \cdot N_C - \sum_{t \in T} P_t \cdot N_t}{\sqrt{\left(N_C^2 - \sum_{t \in T} P_t^2\right) \cdot \left(N_C^2 - \sum_{t \in T} N_t^2\right)}}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `label_key` |  | _required_ | Key in `adata.obs` for groundtruth cell type labels. |
| `cluster_key` |  | _required_ | Key in `adata.obs` for cluster assignments. |

## Returns

Matthews correlation cofficient.

---
[← Back to Home](Home)
