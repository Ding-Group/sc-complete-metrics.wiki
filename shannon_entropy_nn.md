# `shannon_entropy_nn`

**Module:** `scib.metrics.shannon_entropy_nn`  
**Import:** `from scib.metrics import shannon_entropy_nn`

## Signature

```python
shannon_entropy_nn(
    adata,
    batch_key,
    label_key,
    embed,
    n_neighbors: int = 50,
    metric: str = 'euclidean',
)
```

## Description

Shannon entropy by neighbourhood (CNENT, BNENT)

Compute the batch and cell type Shannon entropy within each cell's
local neighbourhood.

## Metric description: Cell type Shannon entropy by neighborhood

**Abbreviation:** CNENT &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to ground-truth cell-type labels.

Cell type Shannon entropy by neighborhood measures the average Shannon entropy of cell type labels in each cell's k-nearest neighbors, normalized by the maximum possible entropy. A low entropy indicates that each cell is surrounded by the same cell type. Formally, let $T_c^k : T \to [0, 1]$ be the empirical probability mass function of cell types in the $S_c^k$. Then, the entropy of $T_c^k$ is given by

$$H(T_c^k) = -\sum_{t \in T} T_c^k(t) \log_2 T_c^k(t).$$

The final CNENT metric is:

$$\mathrm{CNENT} = 1 - \frac{1}{N_C \cdot \log_2(N_T)} \sum_{c \in C} H(T_c^k).$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Metric description: Batch Shannon entropy by neighborhood

**Abbreviation:** BNENT &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to batch labels.
- `k`: the size of each cell's neighborhood. Default: 50.

Batch Shannon entropy by neighborhood measures the average Shannon entropy of batch labels within each cell's k-nearest neighbors, normalized by the maximum possible entropy. A high entropy indicates that each cell is surrounded by an even mix of cells from different batches. Let $B_c^k : B \to [0, 1]$ be the empirical probability mass function of batch labels in $S_c^k$. Then, the entropy of $B_c^k$ is given by

$$H(B_c^k) = -\sum_{b \in B} B_c^k(b) \log_2 B_c^k(b).$$

The final BNENT metric is:

$$\mathrm{BNENT} = \frac{1}{N_C \cdot \log_2(N_B)} \sum_{c \in C} H(B_c^k).$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object |
| `batch_key` |  | _required_ | Key in adata.obs with batch labels |
| `label_key` |  | _required_ | Key in adata.obs with cell type labels |
| `embed` |  | _required_ | Key in adata.obsm with integrated embedding, |
| `n_neighbors` | `int` | `50` | Number of nearest neighbors. Default: 50 |
| `metric` | `str` | `'euclidean'` | Distance metric for nearest neighbor computation |

## Returns

Shannon entropy for both batch and cell type

---
[← Back to Home](Home)
