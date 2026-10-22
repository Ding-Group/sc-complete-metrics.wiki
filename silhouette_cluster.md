# `silhouette_cluster`

**Module:** `scib.metrics.silhouette`  
**Import:** `from scib.metrics import silhouette_cluster`

## Signature

```python
silhouette_cluster(
    adata,
    label_key,
    cluster_key,
    embed,
    metric: str = 'euclidean',
    scale=True,
) -> float
```

## Description

Cluster silhouette (CLUSTASW)

Computes the traditional average silhouette width given cluster labels.

## Metric description: Cluster average silhouette width

**Abbreviation:** CLUSTASW &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to clusters.

Cluster Average Silhouette Width (CLUSTASW) measures how well cells are clustered with respect to the clustering structure in the integrated embedding. For a cell $c \in C$ in cluster $k = f_K(c)$, the intra-cluster distance is defined as:

$$a(c) = \frac{1}{|C_k| - 1} \sum_{\substack{c' \in C_k \\ c' \neq c}} \lVert M_c - M_{c'} \rVert.$$

For any other cluster $k' \neq k$, define the average distance from $c$ to cluster $k'$ as:

$$d(c, C_{k'}) = \frac{1}{|C_{k'}|} \sum_{c' \in C_{k'}} \lVert M_c - M_{c'} \rVert.$$

Let

$$b(c) = \min_{k' \neq k} d(c, C_{k'})$$

denote the minimum average distance to any other cluster. The silhouette width of cell $c$ is then defined as:

$$s(c) = \frac{b(c) - a(c)}{\max\{a(c), b(c)\}}.$$

The CLUSTASW is defined as the average silhouette score across clusters, scaled to $[0, 1]$.

$$\mathrm{CLUSTASW}_{raw} = \frac{1}{N_K} \sum_{k \in K} \frac{1}{|C_k|} \sum_{c \in C_k} s(c), \qquad \mathrm{CLUSTASW} = \frac{\mathrm{CLUSTASW}_{raw} + 1}{2}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object |
| `label_key` |  | _required_ | Unused |
| `cluster_key` |  | _required_ | Key in `adata.obs` containing cluster assignments |
| `embed` |  | _required_ | Key in `adata.obsm` containing integrated embeddings |
| `metric` | `str` | `'euclidean'` | Distance metric for distances computation |
| `scale` |  | `True` | if True, scale between 0 and 1 |

## Returns

Cluster silhouette score

---
[← Back to Home](Home)
