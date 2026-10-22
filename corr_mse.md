# `corr_mse`

**Module:** `scib.metrics.corr_mse`  
**Import:** `from scib.metrics import corr_mse`

## Signature

```python
corr_mse(
    adata_pre,
    adata_post,
    batch_key,
    embed_post,
    embed_pre='X_pca',
) -> float
```

## Description

Corr-MSE (CORRMSE)

From Yi et al., 2025 "Benchmarking deep learning methods for
biologically conserved single-cell integration"

doi:10.1186/s13059-025-03869-z

## Metric description: Corr-MSE

**Abbreviation:** CORRMSE &nbsp;·&nbsp; **Range:** [−3, 1]

**Inputs**

- Assignments of cells to batch labels.

The Corr-MSE assesses whether correlations between cells found in the unintegrated data are also present in the integrated data. Given the integrated embedding $M$, let $M_b$ denote the integrated embeddings for cells in batch $b$. Let $P$ be an unintegrated embedding, obtained using PCA, and let $P_b$ denote the unintegrated embeddings for cells in batch $b$. Let $N_b$ be the number of cells in batch $b$. Let $\mathrm{CORR}(M_b), \mathrm{CORR}(P_b) \in [-1, 1]^{N_b \times N_b}$ be the matrices of pairwise Pearson correlations between all cell embeddings in $M_b$ and $P_b$, respectively. Then, the final CORRMSE is calculated as

$$\mathrm{CORRMSE} = 1 - \frac{1}{N_B} \sum_{b \in B} \mathrm{MSE}\left(\mathrm{CORR}(M_b), \mathrm{CORR}(P_b)\right),$$

where MSE is the mean-squared error.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata_pre` |  | _required_ | Pre-integration AnnData. |
| `adata_post` |  | _required_ | Post-integration AnnData. |
| `batch_key` |  | _required_ | Key in both AnnData .obs with batch information |
| `embed_post` |  | _required_ | Post-integration embedding key in adata_post.obsm. |
| `embed_pre` |  | `'X_pca'` | Pre-integration embedding key in adata_pre.obsm. |

## Returns

Corr-MSE

---
[← Back to Home](Home)
