# `davies_bouldin`

**Module:** `scib.metrics.davies_bouldin`  
**Import:** `from scib.metrics import davies_bouldin`

## Signature

```python
davies_bouldin(
    adata,
    label_key,
    cluster_key,
    embed,
) -> float
```

## Description

Davies-Bouldin index (CLUSTDBI, CDBI)

Computes the Davies-Bouldin index.

## Metric description: Davies-Bouldin index

**Abbreviation:** CDBI and CLUSTDBI &nbsp;·&nbsp; **Range:** (−∞, 0]

**Inputs**

- Assignments of cells to ground-truth cell-type labels (CDBI).
- Assignments of cells to clusters (CLUSTDBI).

The Davies-Bouldin index measures the quality of the clustering by considering cluster dispersion and between-cluster distances. For each cluster $k$, let $\mu_k$ be the centroid of the cell embeddings in that cluster. The cluster's dispersion $S_k$ is the average distance of the cell embeddings in this cluster to the centroid,

$$S_k = \frac{1}{|C_k|} \sum_{c \in C_k} \lVert M_c - \mu_k \rVert_2.$$

The distance between two centroids corresponding to clusters $k_1$ and $k_2$ is $D_{k_1, k_2} = \lVert \mu_{k_1} - \mu_{k_2} \rVert_2$. The cluster similarity measure between two clusters is given by

$$R_{k_1, k_2} = \frac{S_{k_1} + S_{k_2}}{D_{k_1, k_2}}$$

where a large similarity value indicates that the two clusters are close to each other. The Davies-Bouldin index computes the average of the highest similarity per cluster. For a cluster $k$, $R_k$ represents its highest similarity:

$$R_k = \max_{k' \neq k} R_{k, k'}$$

The final CLUSTDBI metric is:

$$\mathrm{CLUSTDBI} = -\frac{1}{N_K} \sum_{k \in K} R_k,$$

where the negation is taken to indicate that larger values correspond to better cluster separation. The cell type DBI (CDBI) is calculated in the same manner, except using cell type centroids rather than cluster centroids.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object containing the data and annotations. |
| `label_key` |  | _required_ | Unused parameter. |
| `cluster_key` |  | _required_ | Key in `adata.obs` with cluster assignments. |
| `embed` |  | _required_ | Key in adata.obsm with integrated embeddings. |

## Returns

Davies-Bouldin index

---
[← Back to Home](Home)
