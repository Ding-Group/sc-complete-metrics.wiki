# `modularity`

**Module:** `scib.metrics.modularity`  
**Import:** `from scib.metrics import modularity`

## Signature

```python
modularity(
    adata,
    label_key,
    cluster_key,
) -> float
```

## Description

Modularity (MODULARITY)

Compute the modularity of a clustering assignment.

## Metric description: Modularity

**Abbreviation:** MODULARITY &nbsp;·&nbsp; **Range:** [−0.5, 1]

**Inputs**

- `k`: Number of nearest-neighbors in the k-nearest neighbor graph.
- Assignments of cells to clusters.

Modularity measures the strength of connections in a directed k-nearest neighbor graph between nodes corresponding to cells in the same cluster versus cells in different clusters. Let $W$ be the adjacency matrix representing the k-nearest neighbor graph, where $W_{c_i, c_j} = 1$ if cells $c_i$ and $c_j$ are connected. Let $k_c^{out}$ be the number of edges starting at cell $c$ and $k_c^{in}$ be the number of edges pointing to cell $c$. Let $m = N_C \cdot k$ be the total number of edges in the graph. Then, the MODULARITY is calculated as

$$\mathrm{MODULARITY} = \frac{1}{m} \sum_{c_i \in C} \sum_{c_j \in C} \left[W_{c_i, c_j} - \frac{k^{out}_{c_i} \cdot k^{in}_{c_j}}{m}\right] \mathbb{1}[f_K(c_i) = f_K(c_j)].$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object with a neighbors graph and cluster labels |
| `label_key` |  | _required_ | (unused) included for signature consistency |
| `cluster_key` |  | _required_ | Column in adata.obs containing cluster labels |

## Returns

Modularity score

---
[← Back to Home](Home)
