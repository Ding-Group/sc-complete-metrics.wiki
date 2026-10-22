# `batch_shannon_entropy`

**Module:** `scib.metrics.shannon_entropy_cluster`  
**Import:** `from scib.metrics import batch_shannon_entropy`

## Signature

```python
batch_shannon_entropy(
    adata,
    batch_key: str,
    cluster_key: str,
    normalize: bool = True,
) -> float
```

## Description

Batch Shannon entropy by cluster (BCENT)

Weighted average Shannon entropy of batch labels within each cluster.
Higher = better batch mixing.

## Metric description: Batch Shannon entropy by cluster

**Abbreviation:** BCENT &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to batch labels.
- Assignments of cells to clusters.

Batch Shannon entropy by cluster measures the weighted average Shannon entropy of batch labels per cluster, normalized by the maximum possible entropy. In each cluster, a high entropy indicates that the cluster is well-mixed across batches.

Let $B_k : B \to [0, 1]$ be the empirical probability mass function of batch labels in cluster $k$. Then, the entropy of $B_k$ is given by

$$H(B_k) = -\sum_{b \in B} B_k(b) \log_2 B_k(b).$$

The final BCENT metric is

$$\mathrm{BCENT} = \frac{1}{N_C \cdot \log_2(N_B)} \sum_{k \in K} |C_k| \cdot H(B_k).$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `batch_key` | `str` | _required_ | Key in `adata.obs` containing batch labels. |
| `cluster_key` | `str` | _required_ | Key in `adata.obs` containing cluster assignments. |
| `normalize` | `bool` | `True` | If True, returns a value in [0, 1] by dividing by log(#batches). |

## Returns

Batch Shannon entropy by cluster

---
[← Back to Home](Home)
