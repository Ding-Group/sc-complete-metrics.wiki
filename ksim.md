# `ksim`

**Module:** `scib.metrics.ksim`  
**Import:** `from scib.metrics import ksim`

## Signature

```python
ksim(
    adata,
    label_key,
    embed,
    beta: float = 0.9,
    k: int = 25,
    metric: str = 'euclidean',
) -> float
```

## Description

kSIM (KSIM)

Similarity of k-nearest neighbors from Li et al. 2020
"Deep learning enables accurate clustering with batch effect removal 
in single-cell RNA-seq analysis"

doi:10.1038/s41467-020-15851-3

## Metric description: kSIM

**Abbreviation:** KSIM &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to ground-truth cell-type labels.
- `k`: the size of each cell's neighborhood. Default: 25.
- $\beta$: the threshold for accepting a cell. Default: 0.9.

The kSIM metric measures whether a cell's neighbors have the same cell type label. For each cell $c$, let $n_c^k = |\{s \in S_c^k : f_T(s) = f_T(c)\}|$ denote the number of cells in the k-nearest neighbors of $c$ with the same cell type label. Then, the kSIM is given by,

$$\mathrm{kSIM} = \frac{1}{N_C} \sum_{c \in C} \mathbb{1}\left[\frac{n_c^k}{k} \geq \beta\right].$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object |
| `label_key` |  | _required_ | Column in `adata.obs` with cell type information |
| `embed` |  | _required_ | Key in `adata.obsm` with the integrated embedding |
| `beta` | `float` | `0.9` | Cutoff for acceptance |
| `k` | `int` | `25` | Number of nearest neighbors |
| `metric` | `str` | `'euclidean'` | Distance metric for nearest neighbor computation |

## Returns

kSIM metric score

---
[← Back to Home](Home)
