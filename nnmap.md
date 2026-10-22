# `nnmap`

**Module:** `scib.metrics.nnmap`  
**Import:** `from scib.metrics import nnmap`

## Signature

```python
nnmap(
    adata,
    label_key,
    embed,
    k: float = 0.01,
    metric: str = 'euclidean',
    similarity: typing.Callable = _identity,
    n_jobs: int = 1,
) -> float
```

## Description

Nearest-neighbor mean average precision (NNMAP)

Computes the nearest-neighbor mean average precision from Cao et al. 2020
"Searching large-scale scRNA-seq databases via unbiased cell embedding with Cell BLAST"

doi:10.1038/s41467-020-17281-7

## Metric description: Nearest neighbor mean average precision

**Abbreviation:** NNMAP &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to ground-truth cell-type labels.
- `k`: the size of each cell's neighborhood. Default: $0.01 \cdot N_C$.

The nearest neighbor mean average precision measures whether a cell's neighbors have the same cell type label. For a cell $c$, we order the cells in its k-nearest neighbors, $S_c^k = \{s_1, \ldots, s_k\}$, in order of increasing distance from $c$, such that $s_1$ is the closest neighbor. The average precision of its neighbors is given by

$$\mathrm{AP}_c = \begin{cases} \dfrac{\sum_{i=1}^{k} \mathbb{1}[f_t(c) = f_t(s_i)] \cdot \dfrac{\sum_{i'=1}^{i} \mathbb{1}[f_t(c) = f_t(s_{i'})]}{k}}{\sum_{i=1}^{k} \mathbb{1}[f_t(c) = f_t(s_i)]} & \text{if } \sum_{i=1}^{k} \mathbb{1}[f_t(c) = f_t(s_i)] > 0 \\[2ex] 0 & \text{otherwise} \end{cases}$$

The final metric value is the average AP across all cells, given by

$$\mathrm{NNMAP} = \frac{1}{N_C} \sum_{c \in C} \mathrm{AP}_c.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object |
| `label_key` |  | _required_ | Key in `adata.obs` containing cell type labels |
| `embed` |  | _required_ | Key in `adata.obsm` containing integrated embeddings |
| `k` | `float` | `0.01` | Number of nearest neighbors to use. If k is a float, it represents a fraction of the total number of cells |
| `metric` | `str` | `'euclidean'` | Distance metric for nearest neighbor computation |
| `similarity` | `typing.Callable` | `_identity` | Similarity metric, default is the identity |
| `n_jobs` | `int` | `1` | Number of parallel jobs |

## Returns

THe nearest-neighbor mean average precision score

---
[← Back to Home](Home)
