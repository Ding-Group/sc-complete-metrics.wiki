# `kl_divergence`

**Module:** `scib.metrics.kl_divergence`  
**Import:** `from scib.metrics import kl_divergence`

## Signature

```python
kl_divergence(
    adata,
    batch_key,
    embed,
    k: int = None,
    metric: str = 'euclidean',
)
```

## Description

Nearest neighbor KL divergence (KLDIV)

Compute average KL divergence between local and global batch distribution
in nearest neighborhoods.

## Metric description: KL divergence

**Abbreviation:** KLDIV &nbsp;·&nbsp; **Range:** [0, ∞)

**Inputs**

- Assignments of cells to batch labels.
- `k`: the size of each cell's neighborhood. Default: $50 \cdot N_B$.

The KL divergence measures the divergence between the global distribution of batch labels and the local distribution of batch labels. For batch $b$, let $q_b$ be the empirical probability of $b$ in the dataset,

$$q_b = \frac{|C_b|}{N_C}.$$

For cell $c$ and batch $b$, let $p_{b,c}$ be the empirical probability of $b$ in $c$'s k-nearest neighbors,

$$p_{b,c} = \frac{|C_b \cap S_c^k|}{|S_c^k|}.$$

Then, the KLDIV is calculated as

$$\mathrm{KLDIV} = \frac{1}{N_C} \sum_{c \in C} \sum_{b \in B} p_{b,c} \log \frac{p_{b,c}}{q_b}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object |
| `batch_key` |  | _required_ | Column in `adata.obs` with batch annotations. |
| `embed` |  | _required_ | Key in `adata.obsm` with integrated embeddings. |
| `k` | `int` | `None` | Number of neighbors for local distribution. Default to 5 x # of batches |
| `metric` | `str` | `'euclidean'` | Distance metric for nearest neighbor computation |

## Returns

Neighborhood KL divergence score

---
[← Back to Home](Home)
