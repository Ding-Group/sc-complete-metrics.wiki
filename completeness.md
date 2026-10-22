# `completeness`

**Module:** `scib.metrics.completeness`  
**Import:** `from scib.metrics import completeness`

## Signature

```python
completeness(
    adata,
    label_key,
    cluster_key,
) -> float
```

## Description

Completeness (COMPLETE)

Calculates the completeness score.

## Metric description: Completeness

**Abbreviation:** COMP &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to clusters.
- Assignments of cells to ground-truth cell-type labels.

Completeness measures the extent to which all cells belonging to a single cell type are assigned to the same cluster. Completeness is the symmetric counterpart of homogeneity. Using the same terminology, the conditional entropy is given by,

$$H(U \mid V) = -\sum_j p(t_j) \sum_i p(k_i \mid t_j) \log p(k_i \mid t_j)$$

where

$$p(t_j) = \frac{\sum_i a_{ij}}{N_C} = \frac{|C_{t_j}|}{N_C}, \qquad p(k_i \mid t_j) = \frac{a_{ij}}{\sum_{i'} a_{i'j}} = \frac{|C_{k_i} \cap C_{t_j}|}{|C_{t_j}|}.$$

The conditional entropy is normalized by the entropy of the cluster labels $H(U)$. The final completeness value is

$$\mathrm{COMP} = 1 - \frac{H(U \mid V)}{H(U)},$$

where higher values indicate better bioconservation.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object |
| `label_key` |  | _required_ | Column in `adata.obs` with cell type information |
| `cluster_key` |  | _required_ | Column in `adata.obs` corresponding to a clustering |

## Returns

Completeness score

---
[← Back to Home](Home)
