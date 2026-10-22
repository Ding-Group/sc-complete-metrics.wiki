# `alignment`

**Module:** `scib.metrics.alignment`  
**Import:** `from scib.metrics import alignment`

## Signature

```python
alignment(
    adata_int,
    batch_key: str,
    embed: str,
    n_neighbors: int = None,
    metric: str = 'euclidean',
    seed: int = 0,
) -> float
```

## Description

Alignment score (ALIGN)

Computes the alignment score from Butler et al. 2018 "Integrating single-cell
transcriptomic data across different conditions, technologies, and species".

doi:10.1038/nbt.4096

## Metric description: Alignment

**Abbreviation:** ALIGN &nbsp;·&nbsp; **Range:** [0, 2]

**Inputs**

- Assignments of cells to batch labels.
- `k`: the size of each cell's neighborhood. Default: 1% of the number of cells in the downsampled data.

The alignment score assesses whether a cell's nearest neighbors contain the expected number of cells from the same batch. First, ALIGN downsamples the cells so that each batch has the same number of cells, equal to the size of the smallest batch. Let $\hat{C}$ be the set of cells remaining after downsampling and $\hat{S}_c^k$ be cell $c$'s k-nearest neighbors in $\hat{C}$. Then, it calculates the average number of neighbors belonging to a cell's same batch,

$$\bar{x} = \frac{1}{|\hat{C}|} \sum_{c \in \hat{C}} \frac{|\{c' \in \hat{S}_c^k : f_B(c') = f_B(c)\}|}{k}.$$

The final ALIGN metric is:

$$\mathrm{ALIGN} = 1 - \frac{\bar{x} - \frac{k}{N_B}}{k - \frac{k}{N_B}}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata_int` |  | _required_ | AnnData with integrated embedding |
| `batch_key` | `str` | _required_ | Column in adata.obs with batch information |
| `embed` | `str` | _required_ | Key in adata.obsm with integrated embedding |
| `n_neighbors` | `int` | `None` | Number of nearest neighbors to use. Defaults to 1% of the number of cells. |
| `metric` | `str` | `'euclidean'` | Distance metric for nearest neighbor computation |
| `seed` | `int` | `0` | Seed for random downsampling. |

## Returns

The alignment score

---
[← Back to Home](Home)
