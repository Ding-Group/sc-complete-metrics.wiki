# `pcr_comparison`

**Module:** `scib.metrics.pcr`  
**Import:** `from scib.metrics import pcr_comparison`

## Signature

```python
pcr_comparison(
    adata_pre,
    adata_post,
    covariate,
    embed=None,
    n_comps: int = 50,
    linreg_method: str = 'numpy',
    recompute_pca: bool = False,
    scale: bool = True,
    verbose: bool = False,
    n_threads: int = 1,
) -> float
```

## Description

Principal component regression score (PCR)

Compare the explained variance before and after integration using `~scib.metrics.pc_regression`.
Return either the difference of variance contribution before and after integration
or a score between 0 and 1 (`scaled=True`) with 0 if the variance contribution hasn't
changed. The larger the score, the more different the variance contributions are before
and after integration.

## Metric description: Principal component regression

**Abbreviation:** PCR &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to batch labels.
- `n_comps`: Number of principal components retained for regression. Default: $\min(50, D)$, where $D$ is the dimension of the integrated cell embedding.

Principal component regression (PCR) measures the extent to which an integrated embedding is associated with batch effects. PCR compares the variance contribution of batch information in an unintegrated PCA embedding with that in the integrated embedding.

Let $X \in \mathbb{N}^{N_C \times N_G}$ be the count matrix. Let $P$ be a $N_C \times \text{n\_comps}$ PCA embedding obtained from $X$ (after normalization and log1p transformation in this study), and $Q$ be a $N_C \times \text{n\_comps}$ PCA embedding derived from $M$. The variance contribution of batches $B$ in $X$ is given by

$$\mathrm{Var}(X \mid B) = \sum_{i=1}^{\text{n\_comps}} \mathrm{Var}(X \mid P_i) \cdot R^2(P_i \mid B),$$

where $\mathrm{Var}(X \mid P_i)$ is the variance in $X$ explained by the $i$-th principal component, obtained from singular value decomposition (SVD), and $R^2(P_i \mid B)$ is the proportion of variance in the $i$-th principal component explained by batch labels, determined by linear regression.

Analogously, the variance contribution of batches $B$ in $M$ is given by

$$\mathrm{Var}(M \mid B) = \sum_{i=1}^{\text{n\_comps}} \mathrm{Var}(M \mid Q_i) \cdot R^2(Q_i \mid B).$$

The PCR is evaluated as the relative reduction of variance explained by batch information after data integration. The final PCR metric is defined as

$$\mathrm{PCR} = \max\left(0,\; \frac{\mathrm{Var}(X \mid B) - \mathrm{Var}(M \mid B)}{\mathrm{Var}(X \mid B)}\right).$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata_pre` |  | _required_ | anndata object before integration |
| `adata_post` |  | _required_ | anndata object after integration |
| `covariate` |  | _required_ | Key for `adata_post.obs` column to regress against |
| `embed` |  | `None` | Embedding to use for principal component analysis. If None, use the full expression matrix (`adata_post.X`), otherwise use the embedding provided in `adata_post.obsm[embed]`. |
| `n_comps` | `int` | `50` | Number of principal components to compute |
| `linreg_method` | `str` | `'numpy'` | Method for linear regression, either 'sklearn' or 'numpy' |
| `recompute_pca` | `bool` | `False` | Whether to recompute PCA with default settings |
| `scale` | `bool` | `True` | If True, scale score between 0 and 1 (default) |
| `verbose` | `bool` | `False` |  |
| `n_threads` | `int` | `1` |  |

## Returns

 Difference of variance contribution of PCR (scaled between 0 and 1 by default)

## Notes and examples

The function can be computed on full corrected feature spaces and latent embeddings for both integrated and
unintegrated `anndata.Anndata` objects.
No preprocessing is needed, as the function will perform PCA directly on the feature or embedding space.

### Examples

```python
# full feature output
scib.me.pcr_comparison(adata_unintegrated, adata, covariate="batch")

# embedding output
scib.me.pcr_comparison(adata_unintegrated, adata, covariate="batch", embed="X_emb")
```

---
[← Back to Home](Home)
