# `celltype_shannon_entropy`

**Module:** `scib.metrics.shannon_entropy_cluster`  
**Import:** `from scib.metrics import celltype_shannon_entropy`

## Signature

```python
celltype_shannon_entropy(
    adata,
    label_key: str,
    cluster_key: str,
    normalize: bool = True,
) -> float
```

## Description

Cell type Shannon entropy by cluster (CCENT)

Weighted average Shannon entropy of cell type labels within each cluster.

## Metric description: Cell type Shannon entropy by cluster

**Abbreviation:** CCENT &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to clusters.
- Assignments of cells to ground-truth cell-type labels.

Cell type Shannon entropy by cluster measures the weighted average Shannon entropy of cell type labels per cluster normalized by the maximum possible entropy. In each cluster, a low entropy indicates that the cluster is more homogeneous. Formally, let $T_k : T \to [0, 1]$ be the empirical probability mass function of cell types in cluster $k$. Then, the entropy of $T_k$ is given by,

$$H(T_k) = -\sum_{t \in T} T_k(t) \log_2 T_k(t).$$

The final CCENT metric is

$$\mathrm{CCENT} = 1 - \frac{1}{N_C \cdot \log_2(N_T)} \sum_{k \in K} |C_k| \cdot H(T_k).$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `label_key` | `str` | _required_ | Key in `adata.obs` containing groundtruth cell type labels. |
| `cluster_key` | `str` | _required_ | Key in `adata.obs` containing cluster assignments. |
| `normalize` | `bool` | `True` | If True, returns a value in [0, 1] by dividing by log(#cell types). |

## Returns

Cell type Shannon entropy by cluster.

---
[← Back to Home](Home)
