# `graph_connectivity`

**Module:** `scib.metrics.graph_connectivity`  
**Import:** `from scib.metrics import graph_connectivity`

## Signature

```python
graph_connectivity(
    adata,
    label_key,
    embed: str = None,
    obsp_key: str = 'connectivities',
    k: int = 15,
    metric: str = 'euclidean',
) -> float
```

## Description

Graph Connectivity (GC)

Quantify the connectivity of the subgraph per cell type label.
The final score is the average for all cell type labels :math:`C`, according to the equation:

.. math::

    GC = \frac {1} {|C|} \sum_{c \in C} \frac {|{LCC(subgraph_c)}|} {|c|}

where :math:`|LCC(subgraph_c)|` stands for all cells in the largest connected component and :math:`|c|` stands for all cells of
cell type :math:`c`.

## Metric description: Graph connectivity

**Abbreviation:** GC &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignment of cells to ground-truth cell-type labels.

Graph connectivity (GC) measures how well cells of the same biological label are connected in a nearest-neighbors graph. Graph connectivity is both a bioconservation metric and a batch correction metric. Stronger connectivity indicates that batch effects separating cells of the same type have been resolved.

For each cell type $t \in T$, define the subset of cells

$$V_t = \{\, i \in V : g_T(i) = t \,\},$$

where $V$ is the set of all cells viewed as graph vertices, and $g_T : V \to T$ maps each cell to its cell-type label.

Let $G = (V, E)$ be the neighborhood graph, and define $G_t = G[V_t]$ as the induced subgraph restricted to cells with label $t$. Let $\mathrm{LCC}(G_t)$ denote the largest connected component of $G_t$ measured by the number of vertices. The per-label connectivity score is defined as

$$gc_t = \frac{|\mathrm{LCC}(G_t)|}{|V_t|}.$$

Graph connectivity (GC) is defined as the average over all labels

$$\mathrm{GC} = \frac{1}{|T|} \sum_{t \in T} gc_t = \frac{1}{|T|} \sum_{t \in T} \frac{|\mathrm{LCC}(G_t)|}{|V_t|}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | integrated adata with computed neighborhood graph |
| `label_key` |  | _required_ | name in adata.obs containing the cell identity labels |
| `embed` | `str` | `None` | Key in adata.obsm with the integrated embedding |
| `obsp_key` | `str` | `'connectivities'` |  |
| `k` | `int` | `15` |  |
| `metric` | `str` | `'euclidean'` |  |

## Returns

Graph connectivity score

## Notes and examples

This function can be applied to all integration output types.
The integrated object (`adata`) needs to have a kNN graph based on the integration output.
See `preprocessing` for more information on preprocessing.

### Examples

```python
# feature output
scib.pp.reduce_data(
    adata, n_top_genes=2000, batch_key="batch", pca=True, neighbors=True
)
scib.me.graph_connectivity(adata, label_key="celltype")

# embedding output
sc.pp.neighbors(adata, use_rep="X_emb")
scib.me.graph_connectivity(adata, label_key="celltype")

# knn output
scib.me.graph_connectivity(adata, label_key="celltype")
```

---
[← Back to Home](Home)
