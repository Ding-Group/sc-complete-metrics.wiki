# `clisi_graph`

**Module:** `scib.metrics.lisi`  
**Import:** `from scib.metrics import clisi_graph`

## Signature

```python
clisi_graph(
    adata,
    label_key,
    type_,
    use_rep: str = 'X_emb',
    batch_key: str = None,
    k0: int = 90,
    metric: str = 'euclidean',
    subsample: int = None,
    scale: bool = True,
    n_cores: int = 1,
    verbose: bool = False,
    return_all: bool = False,
) -> float
```

## Description

Cell-type LISI (cLISI) score

Local Inverse Simpson’s Index metrics adapted from `Korsunsky et al. 2019`_ to run on all full
feature, embedding and kNN integration outputs via shortest path-based distance computation on single-cell kNN
graphs.
By default, this function returns a value scaled between 0 and 1 instead of the original LISI range of 0 to the
number of labels.

.. _Korsunsky et al. 2019: https://doi.org/10.1038/s41592-019-0619-0

## Metric description: Cell type LISI

**Abbreviation:** CLISI &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to ground-truth cell-type labels.
- $k_0$: Number of nearest neighbors used to compute LISI scores. Default: 90.
- `perplexity`: Target perplexity used to determine the cell-specific bandwidth in the neighborhood cell-type probability distribution. By default, $\text{perplexity} = k_0 / 3$.

The cell-type Local Inverse Simpson's Index (CLISI) quantifies the degree of cell-type purity in local neighborhoods of a single-cell KNN graph.

For each cell, local neighborhoods are constructed on a KNN graph with 15 nearest neighbors. Shortest-path distances are then computed on this graph, and for each cell, the $k_0$ closest neighbors according to the shortest-path distance are selected to form its local neighborhood. Using shortest-path distances allows CLISI to be applied to integration methods that output an integrated graph rather than an explicit embedding. Then, CLISI calculates the local cell-type probability mass function within the neighborhood of each cell.

Let $d_{ij}$ denote the shortest-path distance between cell $i$ and its neighbor $j$ within this graph-based neighborhood. Rather than treating all neighbors equally, distances are transformed into continuous neighbor weights using a Gaussian kernel, so that closer neighbors contribute more strongly to the local cell-type distribution. Let $\mathcal{N}_{k_0}(i)$ denote the $k_0$ nearest neighbors of cell $i$ under the shortest-path distance. Neighborhood probabilities are defined as

$$p_{ij} = \frac{\exp(-\beta_i d_{ij})}{\sum_{k \in \mathcal{N}_{k_0}(i)} \exp(-\beta_i d_{ik})},$$

where $\beta_i$ is a cell-specific bandwidth parameter controlling the rate at which neighbor influence decays with distance.

The bandwidth $\beta_i$ is selected via a binary search procedure such that the Shannon entropy of the resulting neighbor distribution

$$H(P_i) = -\sum_{j \in \mathcal{N}_{k_0}(i)} p_{ij} \log p_{ij}$$

matches a target perplexity.

The probability mass assigned to cell type $t$ within the neighborhood of cell $i$ is

$$p_t(i) = \sum_{j \in \mathcal{N}_{k_0}(i)} p_{ij}\, \mathbb{1}[f_T(j) = t].$$

The per-cell cLISI score for cell $i$ is computed using the inverse Simpson index,

$$\mathrm{LISI}_i = \frac{1}{\sum_t p_t(i)^2}.$$

For each cell $i$, a cell-type LISI score $\mathrm{LISI}_i$ is computed using the cell-type labels, resulting in per-cell scores $\mathrm{LISI}_1, \ldots, \mathrm{LISI}_{N_C}$. The overall raw CLISI score is obtained as the median across all cells,

$$\mathrm{CLISI}_{raw} = \mathrm{median}(\mathrm{LISI}_1, \ldots, \mathrm{LISI}_{N_C}).$$

Lower raw CLISI values indicate better preservation of cell-type structure, with $\mathrm{CLISI}_{raw} = 1$ corresponding to perfectly pure local neighborhoods and $\mathrm{CLISI}_{raw} = N_T$ corresponding to maximally mixed neighborhoods. The score is scaled to the range $[0, 1]$ as

$$\mathrm{CLISI} = \frac{N_T - \mathrm{CLISI}_{raw}}{N_T - 1}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | adata object to calculate on |
| `label_key` |  | _required_ | label column name in `adata.obs` |
| `type_` |  | _required_ |  |
| `use_rep` | `str` | `'X_emb'` | embedding slot in `.obsm`, only used for embedding input |
| `batch_key` | `str` | `None` | deprecated, not used |
| `k0` | `int` | `90` | number of nearest neighbors to compute lisi score Please note that the initial neighborhood size that is used to compute shortest paths is 15. |
| `metric` | `str` | `'euclidean'` | Distance metric for nearest neighbor graph computation |
| `subsample` | `int` | `None` | Percentage of observations (integer between 0 and 100) to which lisi scoring should be subsampled |
| `scale` | `bool` | `True` | scale output values between 0 and 1 (True/False) |
| `n_cores` | `int` | `1` | number of cores (i.e. CPUs or CPU cores to use for multiprocessing)] |
| `verbose` | `bool` | `False` |  |
| `return_all` | `bool` | `False` | Whether to return all unscaled scores per cell |

## Returns

Median of cLISI scores per cell type labels

## Notes and examples

This function can be applied to all integration output types and recomputes the kNN graph for feature and embedding
output with specific parameters.
Thus, no preprocessing is required, but the correct output type must be specified in `type_`.

### Examples

```python
# feature output or unintegrated object
scib.me.clisi_graph(adata, label_key="celltype", type="full")

# embeding output
scib.me.clisi_graph(adata, label_key="celltype", type="embed", use_rep="X_emb")

# knn output
scib.me.clisi_graph(adata, label_key="celltype", type="knn")
```

---
[← Back to Home](Home)
