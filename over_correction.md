# `over_correction`

**Module:** `scib.metrics.over_correction`  
**Import:** `from scib.metrics import over_correction`

## Signature

```python
over_correction(
    adata,
    label_key,
    embed,
    n_neighbors: int = 50,
    metric: str = 'euclidean',
) -> float
```

## Description

Over-correction score (OCS)

Computes the over-correction score from Xiong et al. 2022
"Online single-cell data integration through projecting heterogeneous 
datasets into a common cell-embedding space"

doi:10.1038/s41467-022-33758-z

## Metric description: Over-correction score

**Abbreviation:** OCS &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to ground-truth cell-type labels.
- `k`: the size of each cell's neighborhood. Default: 50.

The over-correction score (OCS) assesses whether an integration has over-corrected for batch effects, leading to cells with neighboring cells of a different cell type. The OCS is calculated as

$$\mathrm{OCS} = 1 - \frac{1}{N_C \cdot k} \sum_{c \in C} \sum_{c' \in S_c^k} \mathbb{1}[f_T(c) \neq f_T(c')].$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object |
| `label_key` |  | _required_ | Key in adata.obs with cell type labels |
| `embed` |  | _required_ | Key in adata.obsm with integrated embedding. |
| `n_neighbors` | `int` | `50` | Number of nearest neighbors. Default: 50. |
| `metric` | `str` | `'euclidean'` | Distance metric for nearest neighbor computation |

## Returns

Over-correction score

---
[← Back to Home](Home)
