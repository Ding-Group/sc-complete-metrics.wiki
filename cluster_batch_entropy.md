# `cluster_batch_entropy`

**Module:** `scib.metrics.cluster_batch_entropy`  
**Import:** `from scib.metrics import cluster_batch_entropy`

## Signature

```python
cluster_batch_entropy(
    adata,
    label_key,
    cluster_key,
) -> float
```

## Description

Cluster batch entropy (CRE)

From Barkas et al. 2019 "Joint analysis of heterogeneous single-cell 
RNA-seq dataset collections"

doi:10.1038/s41592-019-0466-z

## Metric description: Cluster relative entropy

**Abbreviation:** CRE &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to batch labels.
- Assignments of cells to clusters.

The cluster relative entropy measures the difference between each cluster's distribution of batch labels and the global distribution of batch labels. The global distribution $P$ is given by $p(b) = |C_b| / N_C$. The distribution of batch labels in cluster $k$ is given by $p_k(b) = |C_b \cap C_k| / |C_k|$. The CRE metric is calculated as

$$\mathrm{CRE} = 1 - \frac{\sum_{k \in K} |C_k| \cdot KL(P_k, P)}{\log(N_B) \cdot N_C},$$

where KL is the KL divergence given by

$$KL(P_k, P) = \sum_{b \in B} p_k(b) \log \frac{p_k(b)}{p(b)}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object with obs annotations for clustering and batch |
| `label_key` |  | _required_ | Key in `adata.obs` indicating batch labels |
| `cluster_key` |  | _required_ | Key in `adata.obs` indicating clustering labels |

## Returns

Cluster batch entropy score

---
[← Back to Home](Home)
