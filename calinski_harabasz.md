# `calinski_harabasz`

**Module:** `scib.metrics.calinski_harabasz`  
**Import:** `from scib.metrics import calinski_harabasz`

## Signature

```python
calinski_harabasz(
    adata,
    label_key,
    cluster_key,
    embed,
) -> float
```

## Description

Calinski-Harabasz index (CLUSTCH and CCH)

Compute the Calinski-Harabasz index for cluster evaluation.
A higher Calinski-Harabasz score relates to a model with better defined clusters.

## Metric description: Calinski-Harabasz index

**Abbreviation:** CCH and CLUSTCH &nbsp;·&nbsp; **Range:** [0, ∞)

**Inputs**

- Assignments of cells to ground-truth cell-type labels (CCH).
- Assignments of cells to clusters (CLUSTCH).

The Calinski-Harabasz index measures clustering quality. The index consists of two components, the within-group sum of squares (WGSS) and the between-group sum of squares (BGSS).

The WGSS is similar to compactness:

$$\mathrm{WGSS} = \sum_{k \in K} \sum_{c \in C_k} \lVert M_c - \mu_k \rVert^2,$$

where $\mu_k$ is the centroid of cluster $k$.

The BGSS is similar to separation:

$$\mathrm{BGSS} = \sum_{k \in K} |C_k| \cdot \lVert \mu_k - \mu \rVert^2,$$

where $\mu_k$ is the centroid of cluster $k$ and $\mu$ is the centroid of all embeddings.

The final CLUSTCH metric is calculated as

$$\mathrm{CLUSTCH} = \frac{\mathrm{BGSS} / (N_K - 1)}{\mathrm{WGSS} / (N_C - N_K)}.$$

The cell type Calinski-Harabasz (CCH) uses cell type centroids rather than cluster centroids.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object |
| `label_key` |  | _required_ | Unused, kept for consistency with clustering function |
| `cluster_key` |  | _required_ | Column in adata.obs with cluster labels |
| `embed` |  | _required_ | Key in adata.obsm containing the embedding |

## Returns

Calinski-Harabasz index

---
[← Back to Home](Home)
