# `nmi`

**Module:** `scib.metrics.nmi`  
**Import:** `from scib.metrics import nmi`

## Signature

```python
nmi(
    adata,
    cluster_key,
    label_key,
    implementation='arithmetic',
    nmi_dir=None,
) -> float
```

## Description

Normalized mutual information (NMI)

The normalized mutual information is a version of the mutual information corrected by the entropy of clustering and
ground truth labels (e.g. cell type).
The score ranges between 0 and 1, with 0 representing no sharing and 1 representing perfect sharing of information
between clustering and annotated cell labels.

## Metric description: Normalized mutual information

**Abbreviation:** NMI &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to clusters.
- Assignments of cells to ground-truth cell-type labels.

The normalized mutual information (NMI) measures the amount of shared information between the predicted cluster assignments $U$ and the ground truth cell-type labels $V$. We first calculate the contingency table $A$ given $U$ and $V$. Then, let $U$ and $V$ denote the cluster assignment and ground truth cell-type label, respectively, of a randomly selected cell. The empirical joint and marginal distributions of $U$ and $V$ are defined as:

$$p(k_i, t_j) = \frac{a_{ij}}{N_C}, \qquad p(k_i) = \sum_j p(k_i, t_j), \qquad p(t_j) = \sum_i p(k_i, t_j).$$

The mutual information between $U$ and $V$ is defined as

$$MI(U, V) = \sum_i \sum_j p(k_i, t_j) \log \frac{p(k_i, t_j)}{p(k_i)\, p(t_j)}.$$

Using the arithmetic normalization, the normalized mutual information is given by

$$\mathrm{NMI} = \frac{2\, MI(U, V)}{H(U) + H(V)},$$

where $H(U) = -\sum_i p(k_i) \log p(k_i)$ and $H(V) = -\sum_j p(t_j) \log p(t_j)$ are the entropies of the clustering and the ground truth cell-type labels, respectively.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | anndata object with cluster assignments in `adata.obs[cluster_key]` |
| `cluster_key` |  | _required_ | string of column in adata.obs containing cluster assignments |
| `label_key` |  | _required_ | string of column in adata.obs containing labels |
| `implementation` |  | `'arithmetic'` | NMI implementation. `'max'`: scikit method with `average_method='max'`; `'min'`: scikit method with `average_method='min'`; `'geometric'`: scikit method with `average_method='geometric'`; `'arithmetic'`: scikit method with `average_method='arithmetic'`; `'Lancichinetti'`: implementation by A. Lancichinetti 2009 et al. https://sites.google.com/site/andrealancichinetti/mutual; `'ONMI'`: implementation by Aaron F. McDaid et al. https://github.com/aaronmcdaid/Overlapping-NMI |
| `nmi_dir` |  | `None` | directory of compiled C code if 'Lancichinetti' or 'ONMI' are specified as `method`. These packages need to be compiled as specified in the corresponding READMEs. |

## Returns

Normalized mutual information NMI value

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
scib.me.nmi(adata, cluster_key="cluster", label_key="celltype")

# embedding output
sc.pp.neighbors(adata, use_rep="X_emb")
scib.me.cluster_optimal_resolution(adata, cluster_key="cluster", label_key="celltype")
scib.me.nmi(adata, cluster_key="cluster", label_key="celltype")

# knn output
scib.me.cluster_optimal_resolution(adata, cluster_key="cluster", label_key="celltype")
scib.me.nmi(adata, cluster_key="cluster", label_key="celltype")
```

---
[← Back to Home](Home)
