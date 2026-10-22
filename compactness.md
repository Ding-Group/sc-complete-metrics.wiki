# `compactness`

**Module:** `scib.metrics.compactness`  
**Import:** `from scib.metrics import compactness`

## Signature

```python
compactness(
    adata,
    label_key,
    cluster_key,
    embed,
) -> float
```

## Description

Compactness (COMPACT)

Computes the average intra-cluster distance.

## Metric description: Compactness

**Abbreviation:** COMPACT &nbsp;·&nbsp; **Range:** (−∞, 0]

**Inputs**

- Assignments of cells to clusters.

Compactness measures the average distance of cells to their cluster's centroid. Let $\mu_k$ be the centroid of cell embeddings from cluster $k$. The compactness is calculated as

$$\mathrm{COMPACT} = -\frac{1}{N_K} \sum_{k \in K} \frac{1}{|C_k|} \sum_{c \in C_k} \lVert M_c - \mu_k \rVert_2,$$

where the negation of the average distance is taken such that higher values are better. The compactness is closely related to the average pairwise Euclidean distances of embeddings in each cluster,

$$\frac{1}{N_K} \sum_{k \in K} \frac{1}{|C_k|^2} \sum_{c \in C_k} \sum_{\substack{c' \in C_k \\ c \neq c'}} \lVert M_c - M_{c'} \rVert_2.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object |
| `label_key` |  | _required_ | (unused) Column in adata.obs with true labels |
| `cluster_key` |  | _required_ | Column in adata.obs with cluster labels |
| `embed` |  | _required_ | Key in adata.obsm containing the embedding |

## Returns

Compactness score

---
[← Back to Home](Home)
