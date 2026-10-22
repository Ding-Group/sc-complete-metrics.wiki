# `separation`

**Module:** `scib.metrics.separation`  
**Import:** `from scib.metrics import separation`

## Signature

```python
separation(
    adata,
    label_key,
    cluster_key,
    embed,
) -> float
```

## Description

Separation (SEPARATION)

Compute the average inter-cluster distance (separation).

## Metric description: Separation

**Abbreviation:** SEPARATION &nbsp;·&nbsp; **Range:** (−∞, 0]

**Inputs**

- Assignments of cells to clusters.

Separation measures the average distance between cluster centroids. Let $\mu_k$ represent the centroid of cell embeddings in cluster $k$. The separation is calculated as

$$\mathrm{SEPARATION} = -\frac{1}{N_K (N_K - 1)} \sum_{k \in K} \sum_{\substack{k' \in K \\ k' \neq k}} \lVert \mu_k - \mu_{k'} \rVert_2,$$

where the negation of the average distance is taken such that higher values are better.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object |
| `label_key` |  | _required_ | Column in adata.obs with cell type labels |
| `cluster_key` |  | _required_ | Column in adata.obs with cluster labels |
| `embed` |  | _required_ | Key in adata.obsm containing the embedding |

## Returns

Separation score

---
[← Back to Home](Home)
