# `ami`

**Module:** `scib.metrics.ami`  
**Import:** `from scib.metrics import ami`

## Signature

```python
ami(
    adata,
    label_key,
    cluster_key,
    average_method='arithmetic',
) -> float
```

## Description

Adjusted Mutual Information (AMI)

Computes the adjusted mutual information between clustering assignments and true labels.

## Metric description: Adjusted mutual information

**Abbreviation:** AMI &nbsp;·&nbsp; **Range:** (−∞, 1]

**Inputs**

- Assignments of cells to clusters.
- Assignments of cells to ground-truth cell-type labels.
- `avg`: Averaging method used to combine $H(U)$ and $H(V)$. Default: arithmetic average.

The adjusted mutual information (AMI) also measures the amount of shared information between predicted cluster assignments and ground truth cell-type labels. Using the same definitions of $U$, $V$, and $MI$ as in NMI, the AMI is given by:

$$\mathrm{AMI} = \frac{MI(U, V) - E[MI(U, V)]}{\mathrm{avg}(H(U), H(V)) - E[MI(U, V)]},$$

where $E[MI(U, V)]$ is the expected mutual information for a clustering with the same number of clusters and the same number of cells in each cluster.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object containing the data and annotations. |
| `label_key` |  | _required_ | Key in `adata.obs` for groundtruth cell type labels. |
| `cluster_key` |  | _required_ | Key in `adata.obs` for cluster assignments. |
| `average_method` |  | `'arithmetic'` | String specifying the averaging method to use. Must be one of 'arithmetic' (default), 'min', 'geometric', or 'max'. |

## Returns

Adjusted mutual information score.

---
[← Back to Home](Home)
