# `homogeneity`

**Module:** `scib.metrics.homogeneity`  
**Import:** `from scib.metrics import homogeneity`

## Signature

```python
homogeneity(
    adata,
    label_key,
    cluster_key,
) -> float
```

## Description

Homogeneity score (HOMO)

Computes the homogeneity score.

## Metric description: Homogeneity

**Abbreviation:** HOMO &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to clusters.
- Assignments of cells to ground-truth cell-type labels.

Homogeneity measures the extent to which a cluster consists of cells from a single ground truth cell type. Homogeneity is calculated based on the conditional entropy of the cell type labels given the cluster labels. Using the same definitions of $U$, $V$, and the contingency table $A$ as in NMI, the conditional entropy is given by,

$$H(V \mid U) = -\sum_i p(k_i) \sum_j p(t_j \mid k_i) \log p(t_j \mid k_i)$$

where

$$p(k_i) = \frac{\sum_j a_{ij}}{N_C} = \frac{|C_{k_i}|}{N_C}, \qquad p(t_j \mid k_i) = \frac{a_{ij}}{\sum_{j'} a_{ij'}} = \frac{|C_{k_i} \cap C_{t_j}|}{|C_{k_i}|}.$$

To normalize the conditional entropy, it is divided by the entropy of the cell type labels. The final homogeneity value is

$$\mathrm{HOMO} = 1 - \frac{H(V \mid U)}{H(V)},$$

where higher values indicate better bioconservation.

In the special case where there is only one cell type and $H(V) = 0$, we set $\mathrm{HOMO} = 1$.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | Integrated AnnData object |
| `label_key` |  | _required_ | Key in `adata.obs` with groundtruth labels |
| `cluster_key` |  | _required_ | Key in `adata.obs` with cluster assignments |

## Returns

Homogeneity score

---
[← Back to Home](Home)
