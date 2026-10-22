# `pstdb`

**Module:** `scib.metrics.pstdb`  
**Import:** `from scib.metrics import pstdb`

## Signature

```python
pstdb(
    adata,
    batch_key,
    label_key,
    embed,
    k: int = 50,
    metric: str = 'euclidean',
) -> float
```

## Description

Proportion of nearest neighbors of the same cell type but a different batch (PSTDB)

From He et al. 2020 "CSS: cluster similarity spectrum integration of 
single-cell genomics data"

## Metric description: Proportion of same type, different batch

**Abbreviation:** PSTDB &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to batch labels.
- Assignments of cells to ground-truth cell-type labels.
- `k`: The number of nearest neighbors to consider. Default: 50.

This metric measures, for each cell, the proportion of its nearest neighbors that are of the same cell type and from a different batch. For a good integration, the proportion of neighbors that are of the same cell type but belong to a different batch is expected to be high. The PSTDB is computed as:

$$\mathrm{PSTDB} = \frac{1}{N_C} \sum_{c \in C} \frac{\left|\left(S_c^k \cap C_{f_T(c)}\right) \setminus C_{f_B(c)}\right|}{k},$$

where $C_{f_T(c)}$ refers to the set of cells of the same cell type as $c$ and $C_{f_B(c)}$ refers to the set of cells of the same batch as $c$.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object |
| `batch_key` |  | _required_ | Column in `adata.obs` with batch information |
| `label_key` |  | _required_ | Column in `adata.obs` with cell type information |
| `embed` |  | _required_ | Key in `adata.obsm` with integrated embedding |
| `k` | `int` | `50` | Number of nearest neighbors |
| `metric` | `str` | `'euclidean'` | Distance metric for nearest neighbor computation |

## Returns

The proportion of nearest neighbors of the same cell type but a different batch

---
[← Back to Home](Home)
