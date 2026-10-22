# `pptpc`

**Module:** `scib.metrics.pptpc`  
**Import:** `from scib.metrics import pptpc`

## Signature

```python
pptpc(
    adata,
    batch_key,
    label_key,
    embed,
    n_neighbors: int = 100,
    metric: str = 'euclidean',
) -> float
```

## Description

Proportion of Positive and True Positive Cells (PPTPC)

From Wang et al. 2021 "iMAP: integration of multiple single-cell datasets 
by adversarial paired transfer networks"

doi:10.1186/s13059-021-02280-8

## Metric description: Proportion of positive and true positive cells

**Abbreviation:** PPTPC &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to batch labels.
- Assignments of cells to ground-truth cell-type labels.
- `k`: the size of each cell's neighborhood. Default: 100.

The proportion of positive and true positive cells (PPTPC) measures whether each cell's neighborhood primarily contains cells of the same cell type and an appropriate batch distribution. First, a cell is labeled as positive if at least 50% of its neighbors are of the same cell type. Among the positive cells, denoted $\mathrm{POS}(C)$, the PPTPC then calculates the "true positive" cells. For each cell type $t$, the PPTPC computes the expected proportion of each batch label $b$ within the positive cells:

$$p_{t,b} = \frac{|C_b \cap C_t \cap \mathrm{POS}(C)|}{|C_t \cap \mathrm{POS}(C)|}.$$

A positive cell $c$ with cell type $t = f_T(c)$ is considered "true", if for each batch $b \in B$, the observed number of neighbors belonging to that batch falls within the range

$$|S_c^k \cap C_b| \in \left[\max\left(0,\; k \cdot p_{t,b} - 3\sqrt{k \cdot p_{t,b} \cdot (1 - p_{t,b})}\right),\; k \cdot p_{t,b} + 3\sqrt{k \cdot p_{t,b} \cdot (1 - p_{t,b})}\right]$$

The final PPTPC metric is the proportion of "true positive" cells relative to the number of "positive" cells.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `batch_key` |  | _required_ | Key in adata.obs with batch labels. |
| `label_key` |  | _required_ | Key in adata.obs with cell type labels. |
| `embed` |  | _required_ | Key in adata.obsm with integrated embedding. |
| `n_neighbors` | `int` | `100` | Number of nearest neighbors per cell. |
| `metric` | `str` | `'euclidean'` | Distance metric for nearest neighbor computation. |

## Returns

The proportion of positive and true positive cells.

---
[← Back to Home](Home)
