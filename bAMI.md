# `bAMI`

**Module:** `scib.metrics.bAMI`  
**Import:** `from scib.metrics import bAMI`

## Signature

```python
bAMI(
    adata,
    label_key,
    cluster_key,
) -> float
```

## Description

Balanced Adjusted Mutual Information (BAMI)

Computes the balanced adjusted mutual information between clustering 
assignments and true labels from Maan et al., 2024 "Characterizing
the impacts of dataset imbalance on single-cell data integration".

doi:10.1038/s41587-023-02097-9.

This function wraps around `balanced_clustering.balanced_adjusted_mutual_info()`
with the interface expected by `scib.metrics.cluster_optimal_resolution`.

## Metric description: Balanced AMI

**Abbreviation:** BAMI &nbsp;·&nbsp; **Range:** Same as the corresponding unbalanced version

**Inputs**

- Assignments of cells to clusters.
- Assignments of cells to ground-truth cell-type labels.

The balanced metrics BARI, BAMI, and BVM are modifications of the ARI, AMI, and VM to account for cell-type imbalance. The balanced metrics give equal weight to each cell-type label by normalizing the contingency table $A$ such that every column has the same sum. Using the marginal $a_{\cdot j} = \sum_{i \in K} a_{ij}$, the column-wise scaling factor is computed as $S_j = N_C / a_{\cdot j}$. The contingency table is then scaled, $\hat{A} = \{\hat{a}_{ij}\}$, where $\hat{a}_{ij} = S_j \cdot a_{ij}$. This scaled contingency table $\hat{A}$ is then used for the calculation of the ARI, AMI, and VM.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object containing the data and annotations. |
| `label_key` |  | _required_ | Key in adata.obs for true cell type labels. |
| `cluster_key` |  | _required_ | Key in adata.obs for cluster assignments. |

## Returns

Balanced adjusted mutual information score. Returns NaN if there is only one cluster.

---
[← Back to Home](Home)
