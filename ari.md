# `ari`

**Module:** `scib.metrics.ari`  
**Import:** `from scib.metrics import ari`

## Signature

```python
ari(
    adata,
    label_key,
    cluster_key,
    implementation=None,
) -> float
```

## Description

Adjusted Rand Index (ARI)

The adjusted rand index is a chance-adjusted rand index, which evaluates the pair-wise accuracy of clustering vs.
ground truth label assignments.
The score ranges between 0 and 1 with larger values indicating better conservation of the data-driven cell identity
discovery after integration compared to annotated labels.

## Metric description: Adjusted Rand index

**Abbreviation:** ARI &nbsp;·&nbsp; **Range:** [−1, 1]

**Inputs**

- Assignments of cells to clusters.
- Assignments of cells to ground-truth cell-type labels.

The adjusted Rand index (ARI) measures the similarity between a clustering and annotated cell-type labels based on pairwise cell assignments, while correcting for agreement expected by chance. It extends the Rand index (RI), which quantifies the proportion of cell pairs that are consistently assigned to the same or to different clusters in both the clustering and the ground-truth labels.

Given two cells $c_1$ and $c_2$, a pair is considered a true positive (TP) if both cells belong to the same cluster and have the same cell-type label. A pair is considered a false positive (FP) if the cells are assigned to the same cluster but have different cell-type labels, and a false negative (FN) if the cells belong to different clusters but share the same cell-type label. True negatives (TN) correspond to pairs that are assigned to different clusters and have different cell-type labels. The total number of unordered cell pairs is $\binom{N_C}{2}$.

The Rand index is defined as

$$\mathrm{RI} = \frac{TP + TN}{TP + FP + FN + TN} = \frac{TP + TN}{\binom{N_C}{2}}.$$

However, the RI does not correct for agreement expected under random labeling, which may lead to inflated similarity scores. A closed-form expression for ARI can be derived by expressing the pair counts using the contingency table. Using the contingency table $A = \{a_{ij}\}$ between clusters and cell-type labels, define the marginals

$$a_{i\cdot} = \sum_{j \in T} a_{ij}, \qquad a_{\cdot j} = \sum_{i \in K} a_{ij}.$$

The number of cell pairs that are assigned to the same cluster and share the same cell-type label (true positives) is

$$TP = \sum_{i \in K} \sum_{j \in T} \binom{a_{ij}}{2}.$$

Given the contingency table, the total number of pairs from the same cluster is $\sum_{i \in K} \binom{a_{i\cdot}}{2}$, and the total number of pairs of the same cell type is $\sum_{j \in T} \binom{a_{\cdot j}}{2}$. Under a marginal-preserving random model, the expected number of pairs that are together in both the clustering and cell-type partitions is

$$\mathrm{ExpTP} = \frac{\sum_{i \in K} \binom{a_{i\cdot}}{2} \; \sum_{j \in T} \binom{a_{\cdot j}}{2}}{\binom{N_C}{2}}.$$

The upper bound for the number of true positives is

$$\mathrm{MaxTP} = \frac{1}{2}\left[\sum_{i \in K} \binom{a_{i\cdot}}{2} + \sum_{j \in T} \binom{a_{\cdot j}}{2}\right].$$

The adjusted Rand index is then given by

$$\mathrm{ARI} = \frac{TP - \mathrm{ExpTP}}{\mathrm{MaxTP} - \mathrm{ExpTP}}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | anndata object with cluster assignments in `adata.obs[cluster_key]` |
| `label_key` |  | _required_ | string of column in adata.obs containing labels |
| `cluster_key` |  | _required_ | string of column in adata.obs containing cluster assignments |
| `implementation` |  | `None` | if set to 'sklearn', uses sklearn's implementation, otherwise native implementation is taken |

## Returns

ARI score

## Notes and examples

This function can be applied to all integration output types.
The `adata` must contain cluster assignments that are based off the knn graph given or derived from the integration
method output.
For this metric you need to include all steps that are needed for clustering.
See `preprocessing` for more information on preprocessing.

### Examples

```python
# feature output
scib.pp.reduce_data(
    adata, n_top_genes=2000, batch_key="batch", pca=True, neighbors=True
)
scib.me.cluster_optimal_resolution(adata, cluster_key="cluster", label_key="celltype")
scib.me.ari(adata, cluster_key="cluster", label_key="celltype")

# embedding output
sc.pp.neighbors(adata, use_rep="X_emb")
scib.me.cluster_optimal_resolution(adata, cluster_key="cluster", label_key="celltype")
scib.me.ari(adata, cluster_key="cluster", label_key="celltype")

# knn output
scib.me.cluster_optimal_resolution(adata, cluster_key="cluster", label_key="celltype")
scib.me.ari(adata, cluster_key="cluster", label_key="celltype")
```

---
[← Back to Home](Home)
